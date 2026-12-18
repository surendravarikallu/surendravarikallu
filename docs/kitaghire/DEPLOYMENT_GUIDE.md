# 🚀 Deployment Guide - CareerLink Portal (`college-portal`)

> [!NOTE]
> For current live production topology (`PORT=8080`, PostgreSQL 18 `kitaghire` multi-schema `portal,core,public`, PM2 `fork` mode, Argon2id/Bcrypt/Scrypt auth, NSS & Training modules, and ExamCell sync), see **[ARCHITECTURE_CURRENT.md](./ARCHITECTURE_CURRENT.md)**.

## 📋 Document Information

**Document Title**: Deployment Guide - CareerLink Portal  
**Version**: 2.1 (Updated Production Reference)  
**Date**: December 2026  
**Author**: Development Team  
**Institution**: KITS Akshar Institute of Technology  

> **Database Reference:** See [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) for all `23` Drizzle ORM tables (`portal,core,public` schemas on PostgreSQL 18).

---

## 📖 Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Environment Setup](#environment-setup)
4. [Database Setup](#database-setup)
5. [Application Deployment](#application-deployment)
6. [Configuration](#configuration)
7. [Security Setup](#security-setup)
8. [Monitoring and Maintenance](#monitoring-and-maintenance)
9. [Troubleshooting](#troubleshooting)
10. [Rollback Procedures](#rollback-procedures)

---

## 🎯 Overview

This guide provides step-by-step instructions for deploying the CareerLink Portal system in various environments. The deployment process includes environment setup, database configuration, application installation, and security configuration.

### Deployment Environments
- **Development**: Local development environment
- **Staging**: Pre-production testing environment
- **Production**: Live production environment

### Deployment Methods
- **Manual Deployment**: Step-by-step manual installation
- **Docker Deployment**: Containerized deployment
- **PM2 Deployment**: Process management deployment

---

## 🔧 Prerequisites

### System Requirements

#### Minimum Requirements
- **Operating System**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 20.04+)
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 10GB free space
- **CPU**: 2 cores minimum, 4 cores recommended
- **Network**: Stable internet connection

#### Software Requirements
- **Node.js**: Version `22.x` (`18.0+` minimum)
- **PostgreSQL**: Version `18` (`kitaghire` multi-schema database, `12.0+` minimum)
- **npm**: Version `8.0.0` or higher
- **Git**: Version `2.30.0` or higher

### Network Requirements
- **Ports**: `8080` (production HTTP), `9000` (development), `443` (Cloudflare Tunnel / HTTPS), `5432` (PostgreSQL 18)
- **Firewall**: Configure firewall rules for required ports
- **SSL Certificate**: For HTTPS deployment (production)

---

## 🏗️ Environment Setup

### Development Environment

#### 1. Install Node.js
```bash
# Download and install Node.js from https://nodejs.org/
# Verify installation
node --version
npm --version
```

#### 2. Install PostgreSQL
```bash
# Windows: Download from https://www.postgresql.org/download/windows/
# macOS: Using Homebrew
brew install postgresql
brew services start postgresql

# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

#### 3. Install Git
```bash
# Download from https://git-scm.com/
# Verify installation
git --version
```

### Production Environment

#### 1. Server Setup
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y curl wget gnupg2 software-properties-common

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Install PM2 globally
sudo npm install -g pm2
```

#### 2. Create Application User
```bash
# Create application user
sudo useradd -m -s /bin/bash careerlink
sudo usermod -aG sudo careerlink

# Switch to application user
sudo su - careerlink
```

---

## 🗄️ Database Setup

### 1. PostgreSQL Configuration

#### Create Database and User
```sql
-- Connect to PostgreSQL as superuser
sudo -u postgres psql

-- Create database
CREATE DATABASE college_portal;

-- Create user
CREATE USER careerlink_user WITH PASSWORD 'secure_password';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE college_portal TO careerlink_user;

-- Exit PostgreSQL
\q
```

#### Configure PostgreSQL
```bash
# Edit PostgreSQL configuration
sudo nano /etc/postgresql/12/main/postgresql.conf

# Update the following settings:
listen_addresses = '*'
port = 5432
max_connections = 100
shared_buffers = 256MB
effective_cache_size = 1GB

# Edit pg_hba.conf for authentication
sudo nano /etc/postgresql/12/main/pg_hba.conf

# Add the following line:
host    college_portal    careerlink_user    0.0.0.0/0    md5

# Restart PostgreSQL
sudo systemctl restart postgresql
```

### 2. Database Migration

#### Run Database Migrations
```bash
# Navigate to project directory
cd /path/to/TP_CELL_PORTAL

# Install dependencies
npm install

# Set environment variables
export DATABASE_URL="postgres://careerlink_user:secure_password@localhost:5432/college_portal"

# Run migrations
npm run db:migrate

# Verify database setup
npm run db:verify
```

---

## 🚀 Application Deployment

### Method 1: Manual Deployment

#### 1. Clone Repository
```bash
# Clone the repository
git clone <repository-url>
cd TP_CELL_PORTAL

# Install dependencies
npm install

# Build the application
npm run build
```

#### 2. Configure Environment
```bash
# Create environment file
cp .env.example .env

# Edit environment variables
nano .env
```

#### Environment Configuration
```env
# Database Configuration
DATABASE_URL=postgres://careerlink_user:secure_password@localhost:5432/college_portal

# Server Configuration
PORT=5000
NODE_ENV=production
HOST=0.0.0.0

# Security Configuration
SESSION_SECRET=your-super-secret-session-key-here
CSRF_TRUSTED_ORIGINS=https://your-domain.com

# CORS Configuration
CORS_ORIGINS=https://your-domain.com,https://www.your-domain.com

# Optional: HTTPS Configuration
HTTPS=true
SSL_KEY_PATH=/path/to/private-key.pem
SSL_CERT_PATH=/path/to/certificate.pem
```

#### 3. Start Application
```bash
# Development mode
npm run dev

# Production mode
npm run start

# Using PM2 (recommended)
pm2 start npm --name "careerlink-portal" -- run start
pm2 save
pm2 startup
```

### Method 2: Docker Deployment

#### 1. Create Dockerfile
```dockerfile
# Dockerfile
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Build application
RUN npm run build

# Expose port
EXPOSE 5000

# Start application
CMD ["npm", "run", "start"]
```

#### 2. Create Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgres://careerlink_user:secure_password@db:5432/college_portal
      - NODE_ENV=production
    depends_on:
      - db
    volumes:
      - ./uploads:/app/uploads
      - ./attached_assets:/app/attached_assets

  db:
    image: postgres:12
    environment:
      - POSTGRES_DB=college_portal
      - POSTGRES_USER=careerlink_user
      - POSTGRES_PASSWORD=secure_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

#### 3. Deploy with Docker
```bash
# Build and start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Method 3: PM2 Deployment

#### 1. Create PM2 Ecosystem File
```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'careerlink-portal',
    script: 'npm',
    args: 'run start',
    cwd: '/path/to/TP_CELL_PORTAL',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'production',
      PORT: 5000,
      DATABASE_URL: 'postgres://careerlink_user:secure_password@localhost:5432/college_portal'
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_file: './logs/combined.log',
    time: true
  }]
};
```

#### 2. Deploy with PM2
```bash
# Start application
pm2 start ecosystem.config.js

# Monitor application
pm2 monit

# View logs
pm2 logs careerlink-portal

# Restart application
pm2 restart careerlink-portal

# Stop application
pm2 stop careerlink-portal
```

---

## ⚙️ Configuration

### 1. Web Server Configuration (Nginx)

#### Install Nginx
```bash
# Ubuntu/Debian
sudo apt install nginx

# Start and enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

#### Configure Nginx
```nginx
# /etc/nginx/sites-available/careerlink-portal
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com www.your-domain.com;

    # SSL Configuration
    ssl_certificate /path/to/certificate.pem;
    ssl_certificate_key /path/to/private-key.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    ssl_prefer_server_ciphers off;

    # Security Headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Proxy to Node.js application
    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Static files
    location /static/ {
        alias /path/to/TP_CELL_PORTAL/dist/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # File uploads
    location /uploads/ {
        alias /path/to/TP_CELL_PORTAL/uploads/;
        expires 1d;
    }
}
```

#### Enable Site
```bash
# Create symbolic link
sudo ln -s /etc/nginx/sites-available/careerlink-portal /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

### 2. SSL Certificate Setup

#### Using Let's Encrypt (Recommended)
```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d your-domain.com -d www.your-domain.com

# Test renewal
sudo certbot renew --dry-run
```

#### Using Self-Signed Certificate (Development)
```bash
# Generate private key
openssl genrsa -out private-key.pem 2048

# Generate certificate
openssl req -new -x509 -key private-key.pem -out certificate.pem -days 365

# Set permissions
chmod 600 private-key.pem
chmod 644 certificate.pem
```

---

## 🔐 Security Setup

### 1. Firewall Configuration

#### UFW (Ubuntu)
```bash
# Enable UFW
sudo ufw enable

# Allow SSH
sudo ufw allow ssh

# Allow HTTP and HTTPS
sudo ufw allow 80
sudo ufw allow 443

# Allow PostgreSQL (if needed)
sudo ufw allow 5432

# Check status
sudo ufw status
```

#### iptables (Alternative)
```bash
# Allow HTTP and HTTPS
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Save rules
sudo iptables-save > /etc/iptables/rules.v4
```

### 2. Database Security

#### PostgreSQL Security
```sql
-- Connect to PostgreSQL
sudo -u postgres psql

-- Change default password
ALTER USER postgres PASSWORD 'new_secure_password';

-- Create application user with limited privileges
CREATE USER careerlink_user WITH PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE college_portal TO careerlink_user;
GRANT USAGE ON SCHEMA public TO careerlink_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO careerlink_user;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO careerlink_user;

-- Revoke unnecessary privileges
REVOKE ALL ON DATABASE postgres FROM careerlink_user;
REVOKE ALL ON DATABASE template0 FROM careerlink_user;
REVOKE ALL ON DATABASE template1 FROM careerlink_user;
```

### 3. Application Security

#### Environment Variables
```bash
# Set secure session secret
export SESSION_SECRET=$(openssl rand -base64 32)

# Set secure CSRF secret
export CSRF_SECRET=$(openssl rand -base64 32)

# Update .env file
echo "SESSION_SECRET=$SESSION_SECRET" >> .env
echo "CSRF_SECRET=$CSRF_SECRET" >> .env
```

#### File Permissions
```bash
# Set secure file permissions
chmod 600 .env
chmod 600 private-key.pem
chmod 644 certificate.pem
chmod 755 uploads/
chmod 755 attached_assets/
```

---

## 📊 Monitoring and Maintenance

### 1. Application Monitoring

#### PM2 Monitoring
```bash
# Monitor application
pm2 monit

# View logs
pm2 logs careerlink-portal

# Check status
pm2 status

# Restart if needed
pm2 restart careerlink-portal
```

#### System Monitoring
```bash
# Check system resources
htop
df -h
free -h

# Check application logs
tail -f /path/to/TP_CELL_PORTAL/logs/combined.log

# Check database status
sudo systemctl status postgresql
```

### 2. Database Maintenance

#### Regular Backups
```bash
# Create backup script
cat > backup.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/path/to/backups"
DATE=$(date +%Y%m%d_%H%M%S)
pg_dump -h localhost -U careerlink_user college_portal > $BACKUP_DIR/college_portal_$DATE.sql
gzip $BACKUP_DIR/college_portal_$DATE.sql
find $BACKUP_DIR -name "college_portal_*.sql.gz" -mtime +7 -delete
EOF

chmod +x backup.sh

# Schedule daily backups
crontab -e
# Add: 0 2 * * * /path/to/backup.sh
```

#### Database Optimization
```sql
-- Analyze tables for better performance
ANALYZE;

-- Vacuum database
VACUUM;

-- Check database size
SELECT pg_size_pretty(pg_database_size('college_portal'));

-- Check table sizes
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables 
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### 3. Log Management

#### Log Rotation
```bash
# Configure logrotate
sudo nano /etc/logrotate.d/careerlink-portal

# Add configuration
/path/to/TP_CELL_PORTAL/logs/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 644 careerlink careerlink
    postrotate
        pm2 reload careerlink-portal
    endscript
}
```

---

## 🔧 Troubleshooting

### Common Issues

#### 1. Application Won't Start
```bash
# Check Node.js version
node --version

# Check dependencies
npm install

# Check environment variables
cat .env

# Check logs
pm2 logs careerlink-portal
```

#### 2. Database Connection Issues
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Test database connection
psql -h localhost -U careerlink_user -d college_portal

# Check database URL
echo $DATABASE_URL
```

#### 3. Port Already in Use
```bash
# Check what's using port 5000
sudo lsof -i :5000

# Kill process if needed
sudo kill -9 <PID>

# Or change port in .env
echo "PORT=5001" >> .env
```

#### 4. Permission Issues
```bash
# Fix file permissions
sudo chown -R careerlink:careerlink /path/to/TP_CELL_PORTAL
chmod -R 755 /path/to/TP_CELL_PORTAL
chmod 600 .env
```

### Performance Issues

#### 1. Slow Database Queries
```sql
-- Check slow queries
SELECT query, mean_time, calls, total_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Check table statistics
SELECT schemaname, tablename, n_tup_ins, n_tup_upd, n_tup_del
FROM pg_stat_user_tables;
```

#### 2. High Memory Usage
```bash
# Check memory usage
pm2 monit

# Restart application
pm2 restart careerlink-portal

# Check for memory leaks
node --inspect server/index.js
```

---

## 🔄 Rollback Procedures

### 1. Application Rollback

#### Using PM2
```bash
# Stop current version
pm2 stop careerlink-portal

# Switch to previous version
git checkout previous-version-tag

# Install dependencies
npm install

# Build application
npm run build

# Start application
pm2 start careerlink-portal
```

#### Using Docker
```bash
# Stop current container
docker-compose down

# Switch to previous image
docker-compose up -d --scale app=0
docker-compose up -d
```

### 2. Database Rollback

#### Restore from Backup
```bash
# Stop application
pm2 stop careerlink-portal

# Restore database
pg_restore -h localhost -U careerlink_user -d college_portal backup_file.sql

# Start application
pm2 start careerlink-portal
```

### 3. Configuration Rollback

#### Restore Configuration
```bash
# Backup current configuration
cp .env .env.backup

# Restore previous configuration
cp .env.previous .env

# Restart application
pm2 restart careerlink-portal
```

---

## 📋 Deployment Checklist

### Pre-Deployment
- [ ] System requirements met
- [ ] Database server configured
- [ ] SSL certificates obtained
- [ ] Environment variables configured
- [ ] Security measures implemented
- [ ] Backup procedures in place

### Deployment
- [ ] Application code deployed
- [ ] Database migrations run
- [ ] Application started successfully
- [ ] Web server configured
- [ ] SSL certificates installed
- [ ] Firewall rules configured

### Post-Deployment
- [ ] Application accessible via web
- [ ] All features working correctly
- [ ] Performance monitoring active
- [ ] Backup procedures tested
- [ ] Security measures verified
- [ ] Documentation updated

---

## 📞 Support and Maintenance

### Support Contacts
- **Technical Support**: [support-email]
- **Database Issues**: [dba-email]
- **Security Issues**: [security-email]
- **Emergency Contact**: [emergency-phone]

### Maintenance Schedule
- **Daily**: Log monitoring, backup verification
- **Weekly**: Performance review, security check
- **Monthly**: Database optimization, security updates
- **Quarterly**: Full system review, capacity planning

### Emergency Procedures
1. **System Down**: Check PM2 status, restart if needed
2. **Database Issues**: Check PostgreSQL status, restore from backup
3. **Security Breach**: Isolate system, investigate, patch
4. **Performance Issues**: Scale resources, optimize queries

---

## 📚 Additional Resources

### Documentation
- [User Manual](USER_MANUAL.md)
- [API Documentation](API_DOCUMENTATION.md)
- [Troubleshooting Guide](TROUBLESHOOTING.md)
- [Security Guide](SECURITY_GUIDE.md)

### External Resources
- [Node.js Documentation](https://nodejs.org/docs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [PM2 Documentation](https://pm2.keymetrics.io/docs/)
- [Nginx Documentation](https://nginx.org/en/docs/)

---

**Document Version**: 1.0  
**Last Updated**: January 2025  
**Next Review**: [Future Date]  
**Status**: ✅ **APPROVED**

---

*This deployment guide provides comprehensive instructions for deploying the CareerLink Portal system in various environments with proper security and monitoring configurations.*
