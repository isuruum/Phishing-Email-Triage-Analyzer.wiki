# Frequently Asked Questions

Common questions about the Phishing Email Triage Analyzer.

## General Questions

### What is the Phishing Email Triage Analyzer?

A Python Flask application that analyzes email files for phishing indicators, malicious URLs, suspicious attachments, and compromised host IPs. It uses VirusTotal API for reputation checking.

### Who should use this?

Anyone, personal use only!!!!

### Is it open source?

Yes! The project is available on GitHub under the Apache-2.0 license. Contributions welcome!

### What's the current version?

v8.2 (Security Hardening Release) - August 31, 2026

---

## Installation & Setup

### How do I get started?

See [Installation](Installation) for detailed steps.

### What are the system requirements?

- Python 3.8+
- pip (Python package manager)
- 2 GB RAM (minimum)
- 500 MB disk space
- Internet connection (for VT API)

### Do I need all the API keys?

**VirusTotal:** Required for core functionality

**Gemini:** Optional, only needed for AI-powered analysis

### Can I run this on Windows?

Yes! Windows, macOS, and Linux are all supported. See [Installation](Installation) for platform-specific instructions.

### How do I update to v8.2?

```bash
git pull origin main
pip install -r requirements.txt --upgrade
python app.py
```

---

## API Keys & Configuration

### How do I get a VirusTotal API key?

1. Visit [VirusTotal](https://www.virustotal.com/gui/home/upload)
2. Sign up (or sign in)
3. Go to Settings → API
4. Copy your free API key
5. Add to `.env`: `VIRUSTOTAL_API_KEY=your-key`

Free tier: 4 requests/minute, unlimited daily.

### How do I get a Gemini API key?

1. Visit [Google AI Studio](https://ai.google.dev/)
2. Click "Get API Key"
3. Create new API key
4. Add to `.env`: `GEMINI_API_KEY=your-key`

Free tier: 60 requests/minute.

### What's the difference between free and paid VT API keys?

| Feature | Free | Paid |
|---------|------|------|
| Requests/Minute | 4 | 500+ |
| Daily Limit | Unlimited | Unlimited |
| File Size | Unlimited | Unlimited |
| Support | Community | Priority |
| Cost | Free | Variable |

### Where do I store API keys?

**Always use `.env` file:**
```env
VIRUSTOTAL_API_KEY=your-key
GEMINI_API_KEY=your-key
```

**Never:**
- Hardcode in Python files
- Commit to git
- Share publicly
- Display in logs

---

## Using the Application

### What email formats are supported?

- **.eml** - MIME email format (most common)
- **.msg** - Outlook/Microsoft format

**Not supported:**
- .pst (Outlook data file)
- .ost (Outlook offline storage)
- .html
- Plain text (converted to .eml first)

### How do I upload an email?

1. Go to home page (`http://localhost:5000`)
2. Click "Choose File"
3. Select .eml or .msg file
4. Click "Analyze"
5. Wait for analysis to complete
6. Click email in table to view results

### Can I upload multiple emails at once?

Yes!, you can clear all from the window, or you can remove one by one as you wish!!!

### What file size limit is enforced?

Maximum: 50 MB per file

This prevents memory exhaustion and ensures reasonable analysis times.

### How long does analysis take?

Typically: **10-30 seconds**

Depends on:
- Number of URLs in email (checked against VT)
- Number of IPs in headers
- Number of attachments
- Internet connection speed
- VT API response time

### Where are email files stored?

**Nowhere!** Files are:
- Loaded into memory only
- Never written to disk
- Analyzed in-memory
- Discarded after analysis
- Privacy-friendly design

### Can I access emails after analysis?

Yes, basic metadata is stored in database:
- Subject line
- Sender/Receiver
- Analysis results
- URLs, IPs, attachments summary

But the actual email file is not stored.

---

## Analysis Features

### What does each status mean?

- 🟢 **CLEAN_NO_IOCS** - No threats detected
- 🟡 **CLEAN_WITH_IOCS** - IOCs found but not malicious
- 🔴 **MALICIOUS** - Threats detected
- ⚫ **ANALYZING_VT** - Analysis in progress
- ⚠️ **FAILED** - Analysis error

### How are threat scores calculated?

Analysis checks:
1. **URLs** - Reputation check against VT
2. **Attachments** - SHA256 hash lookup
3. **Received IPs** - Reputation check against VT
4. **Email Headers** - SPF/DKIM/DMARC validation

Email marked MALICIOUS if any threat found.

### What information is extracted?

- From/To addresses
- Subject line
- Date sent
- All URLs in body
- All file attachments
- All received IPs
- Email headers (SPF, DKIM, DMARC)

### Is Gemini AI analysis accurate?

Yes, but with caveats:
- Uses advanced LLM model
- Provides risk assessment
- Helpful for complex emails
- Not a replacement for human review
- Should verify critical findings

---

## Security & Privacy

### Is my data secure?

Security features (v8.2+):
- ✅ XSS prevention (bleach sanitization)
- ✅ XXE prevention (defusedxml)
- ✅ Input validation (IP ranges)
- ✅ File size limits
- ✅ Error sanitization
- ✅ Thread-safe operations

### What is sent to external services?

**VirusTotal:**
- URLs (for reputation check)
- IP addresses (for reputation)
- File hashes (SHA256 only, not full file)

**Google Gemini (if enabled):**
- Email analysis request
- No actual email content sent
- Only threat indicators

**NOT sent anywhere:**
- Full email content
- Actual attachments
- Personal information
- Database records

### Is this compliant with regulations?

Considerations:
- **GDPR** - No personal data collected/stored beyond necessity
- **HIPAA** - Not covered (no healthcare data handling)
- **PCI DSS** - Not covered (no payment cards)
- **SOC 2** - Possible with proper deployment

Personal use only!!!!

### Can I run this offline?

Without VirusTotal API: No
- Core functionality requires VT API
- Uses live threat intelligence
- Cannot work fully offline

### Who has access to my analyses?

By default: Only your local machine
- Database stored locally
- No cloud sync
- No external storage
- No user accounts needed

---

## Troubleshooting

### Analysis failed - what went wrong?

Check [Troubleshooting](Troubleshooting#analysis-errors) guide for solutions:
- Invalid email format
- API key issues
- Network connectivity
- Rate limiting

### API key not working?

Common issues:
- Wrong key pasted
- Spaces in `.env` value
- `.env` not in right location
- App not restarted after change
- API quota exceeded
- API key revoked

See [Troubleshooting](Troubleshooting#api-key-issues) for detailed solutions.

### Port 5000 already in use?

```bash
# Change port in app.py (last line):
app.run(port=8080)
```

Or kill existing process using port 5000.

### Where are the logs?

Logs appear in terminal during execution. To save to file:

```bash
python app.py > app.log 2>&1 &
```

### How do I report a bug?

1. Check existing issues on GitHub
2. Provide error message
3. List steps to reproduce
4. Include system info (Python version, OS)
5. Create GitHub issue with details

---

## Performance & Scaling

### How many emails can I analyze?

Limited by:
- Available disk space (database)
- RAM for concurrent analysis
- VT API rate limits

Typical capacity: 1000s per day (free VT API)

### Can I analyze in batch?

Yes! Upload multiple files:
1. Hold Ctrl/Cmd and click files Or Shift+Click for range
2. Drag and drop to area
3. Click Analyze
4. Monitor in Table View

### How do I optimize performance?

1. Reduce concurrent workers (if high CPU)
2. Increase system RAM
3. Use faster internet connection
4. Upgrade to VT premium API
5. Archive old analyses

See [Configuration](Configuration#performance-tuning) for tuning guide.

---

## Contributing & Support

### How can I contribute?

1. Fork repository
2. Create feature branch
3. Make changes
4. Submit pull request
5. Follow [Contributing](Contributing) guidelines

### Where do I get support?

1. **[Quick Start](Quick-Start)** - 5-minute setup
2. **[User Guide](User-Guide)** - Feature documentation
3. **[Troubleshooting](Troubleshooting)** - Common issues
4. **[GitHub Issues](https://github.com/isuruum/Phishing-Email-Triage-Analyzer/issues)** - Report bugs
5. **[GitHub Discussions](https://github.com/isuruum/Phishing-Email-Triage-Analyzer/discussions)** - Ask questions

### What's the release schedule?

Currently: Release as needed when features/fixes ready

Future: Quarterly releases planned

### Is there a roadmap?

Currently unavailable

---

## License & Legal

### What license is this project under?

Apache-2.0 license

See [LICENSE](../LICENSE) file for full terms.

### Can I use this commercially?

Not recommended, personal use only!

### Are there any warranties?

No. Provided AS-IS without warranty.

See Apache-2.0 license for full legal terms.

### Can I fork this project?

Yes! You're welcome to:
- Fork on GitHub
- Modify code
- Create your own version
- Share modifications

Just follow Apache-2.0 license terms.

---

## Version History

**v8.2** (Aug 31, 2026)
- Security hardening release
- 8 security vulnerabilities fixed
- bleach + defusedxml integration

**v8.1** (Previous)
- Previous version

See [Release Notes](../RELEASE_NOTES.md) for full history.

---

## Quick Links

- **[Installation](Installation)** - Setup guide
- **[Quick Start](Quick-Start)** - 5-minute tutorial
- **[User Guide](User-Guide)** - Feature documentation
- **[API Reference](API-Reference)** - REST API
- **[Security](Security)** - Security practices
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Configuration](Configuration)** - Settings
- **[Contributing](Contributing)** - Development guide

---

## Still Have Questions?

1. Search existing GitHub issues
2. Check Troubleshooting guide
3. Ask on GitHub Discussions
4. Create GitHub issue if bug found

We're here to help!

---

*Last Updated: September 01, 2026*
