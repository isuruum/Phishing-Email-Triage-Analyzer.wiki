# Quick Start

Get the Phishing Email Triage Analyzer running in 5 minutes!

## ⚡ 5-Minute Setup

### 1. Clone & Enter Directory (1 min)
```bash
git clone https://github.com/isuruum/Phishing-Email-Triage-Analyzer.git
cd Phishing-Email-Triage-Analyzer
```

### 2. Create Virtual Environment (1 min)
```bash
# Windows
python -m venv venv && venv\Scripts\activate.bat

# macOS/Linux
python3 -m venv venv && source venv/bin/activate
```

### 3. Install Dependencies (2 min)
```bash
pip install -r requirements.txt
```

### 4. Configure API Keys (1 min)
Create `.env` file:
```env
SECRET_KEY=your-secret-key-123456
VIRUSTOTAL_API_KEY=your-virustotal-key
GEMINI_API_KEY=your-gemini-key
FLASK_DEBUG=false
```

### 5. Run the Application
```bash
python app.py
```

✅ **Done!** Access at `http://localhost:5000`

---

## 🎯 First Steps

### Upload Your First Email

1. **Go to Home Page**
   - Navigate to `http://localhost:5000`

2. **Upload Email File**
   - Click "Choose File"
   - Select `.eml` or `.msg` file
   - Click "Analyze"

3. **View Results**
   - Wait for analysis to complete
   - Click on email in table to view details
   - Check URLs, IPs, and attachments

### Explore the Dashboard

1. **Table View** - `http://localhost:5000/table_view`
   - All submitted emails
   - Status and threat scores
   - Quick actions

2. **Analysis Dashboard** - `http://localhost:5000/analyze`
   - Threat statistics
   - Top malicious IPs
   - Historical analysis

---

## 📁 Project Structure

```
Phishing-Email-Triage-Analyzer/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── database.db           # SQLite database (created automatically)
├── .env                  # Environment variables (create this)
├── static/               # JavaScript/CSS files
│   ├── table_view.js
│   ├── detail_refresh.js
│   └── ...
├── templates/            # HTML templates
│   ├── index.html
│   ├── detail.html
│   └── ...
└── README.md            # Project readme
```

---

## 🔑 API Keys Setup

### VirusTotal (Required)

1. Visit [VirusTotal](https://www.virustotal.com/gui/home/upload)
2. Click "Sign in" → "Create account" (if needed)
3. Go to Settings → API (top right)
4. Copy your API key
5. Add to `.env`: `VIRUSTOTAL_API_KEY=paste-key-here`

**Free Tier Limits:**
- 4 requests per minute
- Unlimited requests per day
- Good for testing

### Google Gemini API (Optional)

1. Visit [Google AI Studio](https://ai.google.dev/)
2. Click "Get API Key"
3. Create new API key
4. Add to `.env`: `GEMINI_API_KEY=paste-key-here`

**Free Tier:**
- 60 requests per minute
- 1 Million tokens per day

---

## 📝 Test with Sample Email

### Create Test Email

Save as `test.eml`:
```
From: sender@example.com
To: recipient@example.com
Subject: Test Email
Date: Wed, 31 Aug 2026 10:00:00 +0000
MIME-Version: 1.0
Content-Type: text/plain

This is a test email.
Check this link: https://example.com
```

### Upload & Analyze
1. Go to `http://localhost:5000`
2. Upload `test.eml`
3. Wait for analysis
4. Click email to view results

---

## 🚫 Troubleshooting

### "Module not found" Error
```bash
# Make sure virtual environment is activated
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate.bat  # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

### "Address already in use" Error
```bash
# The port 5000 is in use. Options:
# 1. Kill the process using port 5000
# 2. Or run on different port by editing app.py (last line)
app.run(host='0.0.0.0', port=8080)
```

### API Key Errors
```
- Verify API key is correct in .env
- Check .env is in project root directory
- Make sure no spaces in key value
- Restart application after changing .env
```

### Database Errors
```bash
# Delete and recreate database
rm database.db
python app.py  # Recreates database on startup
```

---

## 📚 Next Steps

1. **[Full Installation Guide](Installation)** - Detailed platform-specific setup
2. **[User Guide](User-Guide)** - Feature walkthrough
3. **[Configuration Guide](Configuration)** - Advanced settings
4. **[API Reference](API-Reference)** - REST API endpoints
5. **[Security Guide](Security)** - Security best practices

---

## 💡 Tips

- **Keep API keys secure** - Never commit `.env` to git
- **Start simple** - Test with basic emails first
- **Check logs** - Terminal shows analysis progress
- **Use web interface** - Easiest way to get started
- **Read documentation** - Check [User Guide](User-Guide) for features

---

## ❓ Common Questions

**Q: Do I need both API keys?**  
A: VirusTotal is required. Gemini is optional (adds AI analysis).

**Q: How long does analysis take?**  
A: Usually 10-30 seconds depending on URL/IP count.

**Q: Where is the database?**  
A: `database.db` in project root (created automatically).

**Q: Can I upload multiple emails?**  
A: Yes! Use the file input to select multiple files.

For more, see [FAQ](FAQ) page.

---

*Last Updated: August 31, 2026*
