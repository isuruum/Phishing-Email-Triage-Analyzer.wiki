# Installation Guide

Complete step-by-step instructions to install and set up the Phishing Email Triage Analyzer.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Windows Installation](#windows-installation)
3. [macOS Installation](#macos-installation)
4. [Linux Installation](#linux-installation)
5. [Configuration](#configuration)
6. [Verification](#verification)

---

## Prerequisites

Before installing, ensure you have:

- **Python 3.8+** - [Download](https://www.python.org/downloads/)
- **Git** - [Download](https://git-scm.com/downloads)
- **pip** - Usually included with Python
- **API Keys:**
  - VirusTotal API Key - [Get one free](https://www.virustotal.com/gui/home/upload)
  - Google Gemini API Key (optional) - [Get one free](https://ai.google.dev/)

### Check Prerequisites
```bash
python --version     # Should be 3.8+
pip --version        # Should be available
git --version        # Should be available
```

---

## Windows Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/isuruum/Phishing-Email-Triage-Analyzer.git
cd Phishing-Email-Triage-Analyzer
```

### Step 2: Create Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate.bat
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Create Environment File
```bash
# Create .env file in the project root
copy .env.example .env
# Or create manually and add:
SECRET_KEY=your-secret-key-here
VIRUSTOTAL_API_KEY=your-virustotal-key
GEMINI_API_KEY=your-gemini-key
```

### Step 5: Run the Application
```bash
python app.py
```

The application will be available at `http://localhost:5000`

---

## macOS Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/isuruum/Phishing-Email-Triage-Analyzer.git
cd Phishing-Email-Triage-Analyzer
```

### Step 2: Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Create Environment File
```bash
# Create .env file in the project root
cp .env.example .env
# Edit with your favorite editor and add API keys
nano .env
```

### Step 5: Run the Application
```bash
python app.py
```

The application will be available at `http://localhost:5000`

---

## Linux Installation

### Step 1: Install Python (if needed)
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install python3 python3-pip python3-venv

# Fedora
sudo dnf install python3 python3-pip

# Arch
sudo pacman -S python python-pip
```

### Step 2: Clone the Repository
```bash
git clone https://github.com/isuruum/Phishing-Email-Triage-Analyzer.git
cd Phishing-Email-Triage-Analyzer
```

### Step 3: Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 4: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 5: Create Environment File
```bash
cp .env.example .env
# Edit and add your API keys
nano .env  # or use vim/emacs
```

### Step 6: Run the Application
```bash
python app.py
```

The application will be available at `http://localhost:5000`

---

## Configuration

### Create .env File

Create a `.env` file in the project root directory:

```env
# Flask Configuration
SECRET_KEY=your-super-secret-key-change-this

# VirusTotal API Configuration (required)
VIRUSTOTAL_API_KEY=your-virustotal-api-key

# Google Gemini API Configuration (optional)
GEMINI_API_KEY=your-google-gemini-api-key

# Flask Debug Mode (false for production)
FLASK_DEBUG=false
```

### Generate Secret Key

For security, generate a strong SECRET_KEY:

```python
# Python
import secrets
print(secrets.token_urlsafe(32))
```

Or in bash:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

### API Keys

#### VirusTotal API Key
1. Go to [VirusTotal](https://www.virustotal.com/gui/home/upload)
2. Sign up for a free account
3. Navigate to API section
4. Copy your API key
5. Add to `.env`: `VIRUSTOTAL_API_KEY=your-key`

#### Google Gemini API Key (Optional)
1. Go to [Google AI Studio](https://ai.google.dev/)
2. Click "Get API Key"
3. Copy your API key
4. Add to `.env`: `GEMINI_API_KEY=your-key`

---

## Verification

### Test the Installation

1. **Start the Application**
   ```bash
   python app.py
   ```

2. **Open in Browser**
   ```
   http://localhost:5000
   ```

3. **Upload a Test Email**
   - Download a sample .eml or .msg file
   - Upload via the web interface
   - Verify analysis completes

4. **Check Database**
   ```bash
   # The database will be created automatically
   ls -la database.db  # Should exist
   ```

### Verify Dependencies

```bash
# Check all imports work
python -c "import flask; import requests; import bleach; print('All dependencies OK')"
```

---

## Troubleshooting Installation

### Python Version Issues
```bash
# Check version
python --version

# If wrong version, use python3
python3 --version
python3 -m venv venv
```

### Permission Denied on Linux/macOS
```bash
# Make scripts executable
chmod +x venv/bin/activate
chmod +x app.py
```

### Port Already in Use
By default, the app runs on port 5000. To change:
```python
# In app.py, modify the last line:
app.run(host='0.0.0.0', port=8080, debug=False)
```

### Missing Dependencies
```bash
# Reinstall all dependencies
pip install -r requirements.txt --upgrade
```

### Virtual Environment Issues
```bash
# Delete and recreate venv
rm -rf venv  # or rmdir venv on Windows
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate.bat on Windows
pip install -r requirements.txt
```

---

## Docker Installation (Alternative)

If you prefer Docker:

```bash
# Build image
docker build -t phishing-analyzer .

# Run container
docker run -p 5000:5000 -e VIRUSTOTAL_API_KEY=your-key phishing-analyzer
```

---

## Uninstallation

To remove the application:

```bash
# Windows
rmdir /s venv
del database.db
del .env

# Linux/macOS
rm -rf venv
rm database.db
rm .env
```

---

## Next Steps

1. Read the **[Quick Start](Quick-Start)** guide
2. Review **[Configuration](Configuration)** options
3. Check the **[User Guide](User-Guide)** for feature details
4. See **[Security Guide](Security)** for best practices

---

*Last Updated: August 31, 2026*
