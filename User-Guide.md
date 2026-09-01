# User Guide

Complete guide to using the Phishing Email Triage Analyzer.

## Table of Contents
1. [Dashboard Overview](#dashboard-overview)
2. [Uploading Emails](#uploading-emails)
3. [Understanding Results](#understanding-results)
4. [Email Details](#email-details)
5. [Analysis Features](#analysis-features)
6. [Exporting Data](#exporting-data)

---

## Dashboard Overview

### Home Page (`/`)
The main upload interface where you can submit emails for analysis.

**Features:**
- Single or multiple file upload
- Supported formats: `.eml`, `.msg`
- Real-time progress indication
- Quick access to recent analyses

### Table View (`/table_view`)
List of all submitted emails with quick statistics.

**Columns:**
- **ID** - Unique identifier
- **Filename** - Original email filename
- **Subject** - Email subject line
- **Sender** - From address
- **Receiver** - To address
- **Status** - Analysis status
- **Threats** - Number of malicious flags detected
- **Date** - Submission timestamp

**Actions:**
- Click row to view details
- Delete button to remove record
- Sort by columns
- Filter by status

### Analysis Dashboard (`/analyze`)
Statistics and trends from analyzed emails.

**Visualizations:**
- Calendar view (customizable)
- Top malicious IPs
- Threat statistics
- Historical trends

---

## Uploading Emails

### Single Email Upload

1. **Select File**
   - Click "Choose File" button
   - Select .eml or .msg file
   - File size limit: 50 MB

2. **Submit**
   - Click "Analyze" button
   - Wait for confirmation message
   - Status: "Analysis started"

3. **View Results**
   - Redirected to table view
   - Click email to see details

### Batch Upload (Multiple Files)

1. **Select Multiple Files**
   - Hold Ctrl/Cmd and click multiple files
   - Or Shift+click to select range

2. **Submit All**
   - Click "Analyze"
   - All files queued for analysis

3. **Monitor Progress**
   - Check table view for status
   - Each email analyzed independently

### Supported Formats

| Format | Extension | Support |
|--------|-----------|---------|
| EML (MIME) | .eml | ✅ Full |
| Outlook MSG | .msg | ✅ Full |

**Size Limits:**
- Maximum: 50 MB per file
- Recommended: < 10 MB for best performance

---

## Understanding Results

### Threat Indicators

**Status Codes:**
- 🟢 **CLEAN_NO_IOCS** - No threats detected
- 🟡 **CLEAN_WITH_IOCS** - IOCs found but not malicious
- 🔴 **MALICIOUS** - Threats detected
- ⚫ **ANALYZING_VT** - Analysis in progress
- ⚠️ **FAILED** - Analysis error

### Threat Scores

**URL Flags:** Number of malicious URLs detected
- 0 = Clean
- 1+ = Malicious URLs found

**File Flags:** Number of malicious attachments
- 0 = Clean
- 1+ = Malicious files found

**IP Flags:** Number of malicious IPs in headers
- 0 = Clean
- 1+ = Malicious IPs found

---

## Email Details

### Viewing Full Details

1. **Click Email in Table**
   - Opens detail view
   - Full email metadata
   - All extracted IOCs

2. **Email Header Information**
   - Subject, From, To
   - Date and time
   - Authentication headers (SPF, DKIM, DMARC)

### Extracted Information

#### URLs
- All URLs found in email body
- VirusTotal reputation score
- Click "View Report" for full analysis

#### Attachments
- Filename and size
- SHA256 hash
- VirusTotal results
- Detection count across vendors

#### Received IPs
- All IPs from "Received" headers
- Geolocation information
- Reputation scores
- Historical data

### Email Body Rendering

**View Options:**
- Click "View Email Body" to see HTML rendering
- Sanitized for security (XSS protection)
- Click links open in new tab
- Images may be blocked for security

---

## Analysis Features

### Email Header Analysis

**Extracted Headers:**
- Received-SPF
- Authentication-Results
- DKIM-Signature
- DMARC-Filter
- X-DMARC-Policy
- ARC-Authentication-Results
- Return-Path
- MIME-Version

**What They Mean:**
- **SPF Pass** - Sender authentication verified
- **DKIM Pass** - Email signature verified
- **DMARC Pass** - Alignment check passed
- Failures may indicate spoofing

### URL Analysis

**Extraction:**
- Auto-extracted from HTML links
- Plain-text URL detection
- Link deduplication

**VirusTotal Integration:**
- Malicious flag count
- First submission date
- Category classification
- Reputation scoring

### IP Address Analysis

**Extraction:**
- Parsed from "Received" headers
- Validated IPv4 format
- Duplicate removal

**Reputation Check:**
- VirusTotal IP reputation
- Geolocation data
- ISP information
- Threat classification

### Attachment Analysis

**File Processing:**
- SHA256 hash calculation
- Filename extraction
- Size detection
- No file extraction (RAM-based)

**VirusTotal Scanning:**
- Hash lookup
- Malware detection
- Vendor agreement
- Classification

---

## AI-Powered Analysis (Optional)

If Gemini API is configured, get AI-powered threat assessment:

1. **Enable in Configuration**
   - Add `GEMINI_API_KEY` to `.env`
   - Restart application

2. **View AI Analysis**
   - Additional "AI Assessment" section
   - Threat summary
   - Risk level
   - Recommended actions

---

## Exporting Data

### Export Email Details
- Click "Export" button on detail page
- JSON format with all data
- Includes metadata and analysis results

### Database Export
```bash
# Direct database access
sqlite3 database.db "SELECT * FROM analysis_sessions;" > emails.csv
```

### API Export
See [API Reference](API-Reference) for programmatic export options.

---

## Tips & Tricks

### Performance
- Upload small batches (< 10 files) for best performance
- Run during off-peak hours for large batches
- Check server resources if analysis slows

### Accuracy
- Ensure API keys have sufficient quota
- Check network connectivity during analysis
- Verify email files are valid before upload

### Organization
- Use consistent naming conventions
- Tag high-risk emails for follow-up
- Regularly archive old analyses

---

## Accessibility

### Screen Readers
- All buttons have ARIA labels
- Table headers properly marked
- Color not sole indicator of status

### High Contrast
- Settings menu for theme selection
- Text scaling supported
- Sufficient color contrast

---

## Next Steps

1. **[Configuration Guide](Configuration)** - Advanced settings
2. **[Troubleshooting](Troubleshooting)** - Common issues
3. **[Security Guide](Security)** - Best practices

---

*Last Updated: September 01, 2026*
