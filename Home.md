# Phishing Email Triage Analyzer Wiki

Welcome to the Phishing Email Triage Analyzer Wiki! This documentation covers everything you need to know about installing, configuring, and using the application.

## 📚 Quick Navigation

### Getting Started
- **[Installation Guide](Installation)** - Step-by-step setup instructions
- **[Quick Start](Quick-Start)** - Get up and running in 5 minutes
- **[System Requirements](System-Requirements)** - Hardware and software requirements

### Usage & Features
- **[User Guide](User-Guide)** - Complete usage documentation
- **[API Reference](API-Reference)** - REST API endpoints and examples
- **[Configuration Guide](Configuration)** - Customize your deployment

### Technical
- **[Architecture Overview](Architecture)** - System design and components
- **[Security Guide](Security)** - Security best practices and vulnerability info
- **[Database Schema](Database-Schema)** - Data model documentation

### Support
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Contributing Guide](Contributing)** - How to contribute to the project

---

## 🎯 What is Phishing Email Triage Analyzer?

A Flask-based web application for analyzing email files (EML & MSG formats) to detect phishing threats using:
- **VirusTotal API** - URL, IP, and file hash reputation analysis
- **Email Header Analysis** - SPF, DKIM, DMARC validation
- **Attachment Scanning** - SHA256 hash verification
- **Content Analysis** - Malicious URL extraction
- **AI-Powered Insights** - Gemini API integration for threat assessment

---

## ✨ Key Features

✅ **Multi-Format Support** - .EML and .MSG files  
✅ **Real-time Analysis** - In-memory processing (no disk storage)  
✅ **Threat Intelligence** - VirusTotal integration  
✅ **Email Authentication** - SPF, DKIM, DMARC header validation  
✅ **URL Detection** - Extracts and analyzes URLs in email bodies  
✅ **Attachment Analysis** - SHA256 hash scanning  
✅ **IP Reputation** - Checks received IPs against threat databases  
✅ **Web Dashboard** - Intuitive interface for viewing results  
✅ **API Access** - REST API for programmatic access  
✅ **Security Hardened** - XSS protection, XXE prevention, input validation  

---

## 🔒 Security Features (v8.2+)

This release includes critical security hardening:
- **XSS Prevention** - Bleach-based HTML sanitization
- **XXE Protection** - defusedxml integration for safe XML parsing
- **Input Validation** - File size limits and IP address validation
- **Thread Safety** - Race condition prevention
- **Error Handling** - Sanitized error messages

See [Security Guide](Security) for details.

---

## 📊 Current Version

**Version:** 8.2 (Security Hardening Release)  
**Last Updated:** August 31, 2026  
**Status:** Stable

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Set Environment Variables
```bash
cp .env.example .env
# Edit .env with your API keys
```

### 3. Run the Application
```bash
python app.py
```

### 4. Access the Web Interface
```
http://localhost:5000
```

---

## 📖 Documentation Structure

| Page | Purpose |
|------|---------|
| **Installation** | Complete setup guide for all platforms |
| **Quick Start** | 5-minute tutorial to get started |
| **User Guide** | Detailed feature walkthrough |
| **Configuration** | Environment variables and settings |
| **API Reference** | REST endpoint documentation |
| **Architecture** | System design and data flow |
| **Security** | Security considerations and audit info |
| **Database Schema** | Data model and relationships |
| **Troubleshooting** | Solutions to common problems |
| **FAQ** | Frequently asked questions |
| **Contributing** | Development guidelines |

---

## 💻 System Requirements

- **Python:** 3.8 or higher
- **OS:** Windows, macOS, or Linux
- **RAM:** 4GB minimum (8GB recommended)
- **Storage:** 500MB for application + database space
- **APIs:** VirusTotal API key, Gemini API key (optional)

See [System Requirements](System-Requirements) for details.

---

## 🔗 External Resources

- **[VirusTotal API Docs](https://developers.virustotal.com/)**
- **[Google Gemini API](https://ai.google.dev/)**
- **[Flask Documentation](https://flask.palletsprojects.com/)**
- **[SQLite Documentation](https://www.sqlite.org/docs.html)**
- **[OWASP Security Guidelines](https://owasp.org/)**

---

## 📝 License

This project is licensed under the terms in the LICENSE file.

---

## 🤝 Support

### Need Help?
1. Check the **[FAQ](FAQ)** and **[Troubleshooting](Troubleshooting)** pages
2. Search existing **[GitHub Issues](https://github.com/isuruum/Phishing-Email-Triage-Analyzer/issues)**
3. Review the **[User Guide](User-Guide)** for feature documentation

### Found a Bug?
- Report it on [GitHub Issues](https://github.com/isuruum/Phishing-Email-Triage-Analyzer/issues/new)
- For security issues, see [Security Guide](Security)

### Want to Contribute?
- See [Contributing Guide](Contributing) for guidelines
- Check open [GitHub Issues](https://github.com/isuruum/Phishing-Email-Triage-Analyzer/issues) for tasks

---

## 👨‍💻 Author

**Isuru Madurapperuma**  
Repository: [isuruum/Phishing-Email-Triage-Analyzer](https://github.com/isuruum/Phishing-Email-Triage-Analyzer)

---

*Last Updated: August 31, 2026*
