# Configuration Guide

Customize the Phishing Email Triage Analyzer for your environment.

## Environment Variables (.env)

Create a `.env` file in the project root with the following settings:

### Required Settings

```env
# Flask Secret Key (change this to a random value)
SECRET_KEY=your-super-secret-key-here

# VirusTotal API Key (required)
VIRUSTOTAL_API_KEY=your-virustotal-api-key-here
```

### Optional Settings

```env
# Google Gemini API Key (optional, for AI analysis)
GEMINI_API_KEY=your-google-gemini-api-key

# Flask Configuration
FLASK_DEBUG=false  # Set to true only in development
FLASK_ENV=production

# Application Settings
MAX_FILE_SIZE=52428800  # 50 MB in bytes
MAX_WORKERS=5  # Concurrent analysis threads
```

---

## Application Settings (app.py)

### File Size Limit

**Default:** 50 MB  
**Location:** app.py, `MAX_FILE_SIZE` variable

```python
MAX_FILE_SIZE = 50 * 1024 * 1024  # Change this value
```

**Considerations:**
- Larger files = more memory usage
- Smaller limit = faster rejection of oversized files
- Recommended: 10-100 MB

### Concurrent Workers

**Default:** 5 threads  
**Location:** app.py, `ThreadPoolExecutor(max_workers=5)`

```python
# Control concurrent analysis threads
analysis_executor = ThreadPoolExecutor(max_workers=5)
```

**Considerations:**
- More workers = faster batch processing
- Too many = resource exhaustion
- Adjust based on server CPU cores
- Recommended: 2-8

### Database Settings

**Location:** app.py, `DATABASE` variable

```python
DATABASE = 'database.db'
```

**Considerations:**
- Use absolute paths for production
- Ensure proper permissions
- Regular backups recommended
- SQLite suitable for < 1GB data

### HTML Sanitization

**Allowed Tags:**
```python
ALLOWED_HTML_TAGS = [
    'p', 'br', 'div', 'span', 'a', 'strong', 'em', 'u', 
    'font', 'img', 'table', 'tr', 'td', 'th', 'tbody', 'thead', 
    'tfoot', 'li', 'ul', 'ol', 'pre', 'code'
]
```

**Allowed Attributes:**
```python
ALLOWED_HTML_ATTRIBUTES = {
    '*': ['class', 'id', 'style'],
    'a': ['href', 'title'],
    'img': ['src', 'alt', 'width', 'height'],
    'font': ['color', 'face', 'size']
}
```

**Customize for your needs:**
- Add more tags if needed
- Remove unsafe tags
- Restrict attributes
- Restart app after changes

---

## API Configuration

### VirusTotal API

**API Limits (Free Tier):**
- 4 requests/minute
- Unlimited requests/day
- No file upload quota

**API Limits (Premium):**
- 500 requests/minute
- Unlimited requests/day
- Enhanced quotas

**Rate Limiting:**
- Built-in 15-second delay between API calls
- Automatic queue management
- Respects API limits

**Configuration:**
```env
VIRUSTOTAL_API_KEY=your-key-here
```

**Verification:**
```bash
# Test your API key
curl -H "x-apikey: YOUR_KEY" \
  https://www.virustotal.com/api/v3/urls/domain_info
```

### Gemini API (Optional)

**API Limits:**
- 60 requests/minute (free)
- 1M tokens/day

**Models Supported:**
- gemini-2.5-flash (default)
- gemini-2.0-flash
- gemini-1.5-pro

**Change Model:**
```python
# In app.py
GEMINI_MODEL = "gemini-2.5-flash"
```

---

## Security Configuration

### Secret Key Generation

**Generate secure key:**
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

**Add to .env:**
```env
SECRET_KEY=your-generated-key-here
```

### Security Headers

**Configured by default:**
- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN
- Content-Security-Policy: default-src 'self'
- Strict-Transport-Security: max-age=31536000

**Customize in app.py:**
```python
def add_security_headers(response):
    # Modify headers here
    response.headers['Your-Header'] = 'Your-Value'
    return response
```

### HTTPS Configuration

**For production, enable HTTPS:**

```bash
# Using Let's Encrypt with certbot
sudo certbot certonly -d your-domain.com
```

**Update app.py:**
```python
app.run(
    host='0.0.0.0',
    port=443,
    ssl_context=('path/to/cert.pem', 'path/to/key.pem')
)
```

---

## Database Configuration

### SQLite (Default)

**No configuration needed** - Auto-creates on first run.

**Location:** `database.db` in project root

**Optimize:**
```bash
# Analyze and compact database
sqlite3 database.db "PRAGMA optimize;"
```

### Migration to PostgreSQL (Advanced)

**For high-traffic deployments:**

1. **Install PostgreSQL driver:**
   ```bash
   pip install psycopg2-binary
   ```

2. **Update connection string:**
   ```python
   import psycopg2
   # Modify get_db() function for PostgreSQL
   ```

---

## Performance Tuning

### Database Indexing

**Add indexes for faster queries:**
```sql
CREATE INDEX idx_session_status ON analysis_sessions(status);
CREATE INDEX idx_artifact_type ON email_artifacts(type);
CREATE INDEX idx_artifact_value ON email_artifacts(value);
```

### Caching

**Enable Redis caching (advanced):**
```bash
pip install flask-caching redis
```

**Configure in app.py:**
```python
from flask_caching import Cache
cache = Cache(app, config={'CACHE_TYPE': 'redis'})
```

### Memory Optimization

**Limit concurrent uploads:**
- Reduce `MAX_WORKERS`
- Implement upload queue
- Monitor memory usage

---

## Production Deployment

### Environment Setup

```env
# Production settings
FLASK_DEBUG=false
FLASK_ENV=production
SECRET_KEY=your-random-key
VIRUSTOTAL_API_KEY=your-key

# Optional
GEMINI_API_KEY=your-key
```

### Recommended Settings

```python
# In app.py for production:
app.run(
    host='0.0.0.0',           # Listen on all interfaces
    port=5000,                 # Or use reverse proxy
    debug=False,               # Never debug in production
    threaded=True              # Enable threading
)
```

### Use Production Server

**Option 1: Gunicorn**
```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

**Option 2: uWSGI**
```bash
pip install uwsgi
uwsgi --http :5000 --wsgi-file app.py --callable app --processes 4
```

### Reverse Proxy (Nginx)

```nginx
upstream app {
    server 127.0.0.1:5000;
}

server {
    listen 80;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Monitoring & Logging

### Application Logs

**Enable detailed logging:**
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

**Log file:**
```python
logging.basicConfig(filename='app.log', level=logging.INFO)
```

### Database Monitoring

**Query analysis count:**
```bash
sqlite3 database.db "SELECT COUNT(*) FROM analysis_sessions;"
```

**Database size:**
```bash
ls -lh database.db
```

---

## Backup & Recovery

### Backup Database

**Manual backup:**
```bash
cp database.db database.db.backup
```

**Automated backup (Linux):**
```bash
# Add to crontab
0 2 * * * cp /path/to/database.db /path/to/backups/database.db.$(date +%Y%m%d)
```

### Recovery

**Restore from backup:**
```bash
cp database.db.backup database.db
```

---

## Troubleshooting Configuration

### API Key Not Working
- Verify key in .env
- Check .env is in project root
- No spaces around = sign
- Restart application

### Too Many Files Error
- Increase `MAX_FILE_SIZE`
- Or implement file splitting

### Database Locked
- Restart application
- Check for concurrent access
- Use WAL mode: `PRAGMA journal_mode=WAL;`

---

## Environment Variables Reference

| Variable | Default | Purpose | Required |
|----------|---------|---------|----------|
| SECRET_KEY | (none) | Flask session key | ✅ Yes |
| VIRUSTOTAL_API_KEY | (none) | VT API authentication | ✅ Yes |
| GEMINI_API_KEY | (none) | Gemini API key | ❌ No |
| FLASK_DEBUG | false | Debug mode | ❌ No |
| FLASK_ENV | production | Environment type | ❌ No |

---

## Next Steps

1. **[User Guide](User-Guide)** - Learn to use the app
2. **[Security Guide](Security)** - Security best practices
3. **[Troubleshooting](Troubleshooting)** - Common issues

---

*Last Updated: September 01, 2026*
