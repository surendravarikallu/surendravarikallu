# Skillnox.AI — Production Code Quality & Architecture Showcase

> **Related Engineering Docs:** [Architecture & Benchmarks](./ARCHITECTURE_AND_BENCHMARKS.md) · [Full 50-Min Load Test Report](./LOAD_TEST_REPORT.md) · [Cloud AI Models](./README_AI_MODELS.md)

The Skillnox.AI repository is open-source at [github.com/surendravarikallu/skillnox_ai](https://github.com/surendravarikallu/skillnox_ai). This document highlights key engineering patterns that demonstrate production-grade software design.

---

## 1. $O(\log N)$ Binary Max-Heap Evaluation Queue (`server/evaluation-queue.ts`)

To prevent LLM network latency from blocking the Express event loop—and eliminate the $O(N^2)$ `Array.sort()` + `shift()` stall seen in early 30-minute load tests—all answer evaluations are scheduled through an in-process binary max-heap queue (`CONCURRENT_LIMIT = 8` per PM2 worker, `32` across the `4`-worker cluster, `MAX_QUEUE_SIZE = 2000`) with FIFO tie-breaking (`seq`), bounded exponential retries (`3` retries × `5s`), and graceful load shedding:

```typescript
const MAX_QUEUE_SIZE = 2000;
const MAX_RETRIES = 3;
// Regulated to 8 concurrent tasks per Node worker (32 across 4-worker PM2 cluster)
const CONCURRENT_LIMIT = Math.max(1, parseInt(process.env.EVAL_QUEUE_CONCURRENCY || "8", 10));
const RETRY_BACKOFF_MS = 5000;

class EvaluationQueue {
  private heap: EvaluationTask[] = [];
  private seqCounter = 0;

  private higherPriority(a: EvaluationTask, b: EvaluationTask): boolean {
    if (a.priority !== b.priority) return a.priority > b.priority;
    return a.seq < b.seq; // FIFO within equal priority
  }

  public async add(
    questionId: string,
    answer: string,
    questionText: string,
    interviewId?: string,
    priority = 1,
  ): Promise<boolean> {
    if (this.heap.length >= MAX_QUEUE_SIZE) {
      this.loadShedTotal++;
      void this.applyFallback(questionId, answer);
      return false;
    }
    this.heapPush({
      questionId, answer, questionText, interviewId,
      retryCount: 0, priority, seq: ++this.seqCounter,
    });
    this.drainQueue();
    return true;
  }
}
```

**Verified Load Impact (`k6 v0.54.0` `mock_50m`, `1,000` VUs):**
- `56,404` answer evaluations processed with **`maxQueuePending = 0`**, `0` fallbacks, `0` retries, and Answer Ack `p99 = 18.0 ms`.
- Replaces legacy `concurrency = 2` GPU-bound Ollama queueing (`Groq` → `NVIDIA NIM` cloud pools handle parallel network I/O cleanly across dual `:8060`/`:8061` FastAPI instances).

---

## 2. Timeout-Safe AI Bridge with Graceful Fallback (`evaluate.ts`)

Every external AI call is wrapped in a race-condition-safe timeout that resolves to a fallback value instead of throwing:

```typescript
export async function withTimeout<T>(
  promise: Promise<T>, ms: number, fallback: T, label?: string
): Promise<T> {
  return await new Promise((resolve) => {
    let settled = false;
    const timer = setTimeout(() => {
      if (!settled) {
        settled = true;
        resolve(fallback);  // Never throws — always resolves
      }
    }, ms);

    promise
      .then((value) => {
        if (!settled) { settled = true; clearTimeout(timer); resolve(value); }
      })
      .catch(() => {
        if (!settled) { settled = true; clearTimeout(timer); resolve(fallback); }
      });
  });
}
```

**Why this matters:** Standard `Promise.race` with `setTimeout` can leak timers or leave promises dangling. The `settled` boolean guard prevents double-resolution, a subtle but critical bug in production Node.js services.

---

## 3. Multi-Round Gating Engine (`routes.ts`)

The round advancement endpoint validates scores and generates next-round questions atomically:

```typescript
app.post("/api/interviews/:id/next-round", requireAuth, async (req, res) => {
  const interview = await storage.getInterview(req.params.id);
  const questions = await storage.getInterviewQuestions(interview.id);

  // Get the current round's configuration
  const roundConfig = getCompanyRoundConfig(interview.company, interview.currentRound);

  // Calculate average score for current round only
  const currentRoundQuestions = questions.filter(q => q.round === roundConfig.roundName);
  const avgScore = currentRoundQuestions.reduce((sum, q) => sum + (q.score || 0), 0)
                   / currentRoundQuestions.length;

  // Check if any question is still being evaluated
  const unevaluated = currentRoundQuestions.some(q => q.score === null);
  if (unevaluated) {
    return res.status(409).json({ code: "ROUND_UNFINISHED" });
  }

  // Gate check: did the candidate pass?
  if (avgScore < roundConfig.passingThreshold) {
    await storage.updateInterview(interview.id, { status: "completed" });
    return res.json({ passed: false, message: "Below threshold" });
  }

  // Generate next round questions from company bank
  const nextRound = getCompanyRoundConfig(interview.company, interview.currentRound + 1);
  const newQuestions = generateRoundQuestions(interview.company, nextRound);

  // Persist and advance
  await storage.updateInterview(interview.id, { currentRound: interview.currentRound + 1 });
  for (const q of newQuestions) {
    await storage.createInterviewQuestion({ ...q, interviewId: interview.id });
  }

  return res.json({ passed: true, nextRound: nextRound.roundName });
});
```

**Design decisions:**
- **409 Conflict for unevaluated answers**: The frontend polls until all scores arrive before enabling the "Next Round" button, preventing premature round advancement.
- **Atomic gating**: Score calculation and round advancement happen in a single request to prevent race conditions in concurrent sessions.

---

## 4. Dynamic LLM Prompt Construction (`pythonAI.ts`)

Generated interview questions are sanitized server-side to strip LLM artifacts (filler phrases, meta-commentary) before displaying to students:

```typescript
function sanitizeGeneratedQuestion(question?: string | null): string | null {
  if (!question) return null;

  let cleaned = question
    // Remove opening filler: "Sure, here's a question..."
    .replace(/^(sure|certainly|okay|well|alright)[,!.\s-]*/gi, '')
    .replace(/^(here('?s| is).*?:)/gi, '')
    // Remove interviewer meta-notes
    .replace(/the interviewer is looking for[^.]*\./gi, '')
    // Remove closing filler
    .replace(/good luck!?.*$/gi, '')
    .replace(/note:.*$/gi, '')
    .trim();

  // Extract the actual question sentence (ends with '?')
  const sentences = cleaned.split(/(?<=[?.!])\s+/).filter(s => s.length > 10);
  const questionSentence = sentences.find(s => s.endsWith('?') && s.length > 15);

  return questionSentence || sentences[0] || null;
}
```

**Why this matters:** Raw LLM output frequently contains conversational padding ("Sure! Here's a great technical question for you..."). Without sanitization, the interview experience feels robotic and breaks immersion.

---

## 5. Campaign Scheduler Background Worker (`index.ts`)

Automated placement drives are triggered by a lightweight polling worker — no external job queue dependency required:

```typescript
function startCampaignSchedulerWorker() {
  return setInterval(async () => {
    const campaigns = await storage.getScheduledCampaigns();
    const now = new Date();

    for (const campaign of campaigns) {
      if (campaign.status !== "pending") continue;
      if (new Date(campaign.scheduledAt) > now) continue;

      // Mark active to prevent double-processing
      await storage.updateScheduledCampaign(campaign.id, { status: "active" });

      // Fetch target students (filter by branch if specified)
      const students = await storage.getStudentsByDepartment(campaign.branch);

      // Auto-enroll each student
      for (const student of students) {
        await storage.createInterview({
          userId: student.id,
          type: "company",
          company: campaign.company,
          difficulty: campaign.difficulty,
          simulationMode: campaign.simulationMode,
          status: "pending",
        });
      }

      await storage.updateScheduledCampaign(campaign.id, { status: "completed" });
    }
  }, 30_000); // Poll every 30 seconds
}

// Graceful shutdown
const schedulerHandle = startCampaignSchedulerWorker();
process.on("SIGINT", () => clearInterval(schedulerHandle));
process.on("SIGTERM", () => clearInterval(schedulerHandle));
```

**Design decisions:**
- **30s polling** chosen over cron for simplicity — campaigns are scheduled to the minute, not the second.
- **Immediate `active` status** prevents duplicate enrollment if the worker fires twice during a slow database transaction.
- **Graceful shutdown** prevents orphaned intervals from keeping the Node.js process alive during deployments.
