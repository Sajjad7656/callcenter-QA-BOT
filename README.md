# 🎯 Auto QA Bot (Pure Python)

**A professional desktop application for automated Quality Assurance analysis of call recordings using AI.**

## 📋 Overview

This standalone Python project leverages OpenAI Whisper API for accurate audio transcription and performs intelligent rule-based QA analysis. Features a modern, dark-themed GUI built with Tkinter for seamless user experience. Generate comprehensive CSV reports with a single click.

**Key Features:**
- ✨ **AI-Powered Transcription**: OpenAI Whisper API integration for high-quality audio-to-text
- 🔍 **Automated QA Analysis**: Rule-based scoring for greetings, compliance, tone, and closings
- 📊 **Sentiment Analysis**: TextBlob integration for tone detection (Positive/Neutral/Negative)
- 🤖 **AI Summarization**: Optional GPT-powered call summaries
- 💾 **CSV Reports**: Export detailed reports for record-keeping
- 🎨 **Professional UI**: Clean, dark-themed desktop interface
- 📝 **Comprehensive Logging**: Full activity tracking for debugging
- ✅ **Input Validation**: Robust error handling and user feedback

## 🗂️ Project Structure

```
auto_qa_bot_project/
├── main.py                 # Application entry point
├── gui.py                  # Tkinter GUI interface (enhanced)
├── audio_to_text.py        # Whisper transcription module
├── qa_analysis.py          # QA scoring and analysis engine
├── report_generator.py     # CSV report generation
├── config.json             # Configuration (API keys)
├── requirements.txt        # Python dependencies
├── LICENSE                 # MIT License
├── README.md              # This file
├── run_local.sh           # Unix/Linux/Mac launcher
├── run_local.bat          # Windows launcher
├── .gitignore             # Git ignore rules
├── samples/               # Sample audio files directory
└── reports/               # Generated reports (auto-created)
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))
- Internet connection (for API calls)

### Installation

1. **Clone or download this repository**

2. **Create a virtual environment** (recommended):
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate
   
   # Linux/macOS
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure API key**:
   
   Edit `config.json` and add your OpenAI API key:
   ```json
   {
     "OPENAI_API_KEY": "sk-proj-your-actual-key-here"
   }
   ```
   
   ⚠️ **Important**: Never commit your API key to version control!

5. **Run the application**:
   ```bash
   # Direct method
   python main.py
   
   # Or use convenience scripts
   # Windows:
   run_local.bat
   
   # Linux/macOS:
   ./run_local.sh
   ```

## 💡 Usage

1. **Enter Agent Name**: Type the name of the agent being evaluated
2. **Select Audio File**: Click "Browse" and choose your audio file (MP3, WAV, M4A, FLAC, OGG)
3. **Run Analysis**: Click "Run QA" to start transcription and analysis
4. **Review Results**: 
   - View the full transcript
   - Check QA score percentage
   - Review tone analysis
   - Read detected issues/remarks
   - See AI-generated summary
5. **Save Report**: Click "Save Report" to export results as CSV

## 📊 QA Scoring Criteria

The bot evaluates calls based on:
- ✅ **Greeting** (Hello, Hi, Good morning/afternoon/evening)
- ✅ **Compliance Disclaimer** ("This call is recorded")
- ✅ **Company Introduction** ("Calling from...", "On behalf of...")
- ✅ **Professional Closing** (Thank you, Have a great day)
- 📈 **Overall Tone** (Sentiment analysis)

**Score Calculation**: Each criterion is worth 25%, totaling 100%

## 🛠️ Customization

### Adding Custom QA Rules

Edit `qa_analysis.py` and modify the `basic_checks()` function:

```python
# Add new check
if 'your custom phrase' in t:
    score += 1
else:
    remarks.append('Your custom remark')
```

### Changing Supported Audio Formats

Modify `gui.py` in the `browse_file()` method:

```python
filetypes=[
    ('Audio files', '*.mp3 *.wav *.m4a *.flac *.ogg *.aac'),
    ('All files', '*.*')
]
```

### Using Alternative Transcription Service

Replace the contents of `audio_to_text.py` with your preferred service (e.g., Google Speech Recognition, AssemblyAI, etc.)

## 🐛 Troubleshooting

### Common Issues

**"config.json not found"**
- Ensure `config.json` exists in the project root
- Check file permissions

**"Invalid or missing OPENAI_API_KEY"**
- Verify your API key is correct
- Ensure there are no extra spaces
- Check your OpenAI account has credits

**"File too large" error**
- Whisper API has a 25MB file size limit
- Use audio compression tools to reduce file size
- Consider splitting longer recordings

**tkinter not found (Linux)**
```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# CentOS/RHEL
sudo yum install python3-tkinter
```

**Import errors**
```bash
# Reinstall dependencies
pip install --upgrade -r requirements.txt
```

## 📝 Logging

All operations are logged to console with timestamps. Logs include:
- File processing status
- API call results
- Error messages
- Analysis outcomes

To save logs to a file:
```bash
python main.py > app.log 2>&1
```

## 🔒 Security Best Practices

- ✅ Never commit `config.json` with real API keys
- ✅ Use environment variables for production deployments
- ✅ Regularly rotate API keys
- ✅ Keep dependencies updated: `pip install --upgrade -r requirements.txt`
- ✅ Review generated reports before sharing

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional QA rules and scoring algorithms
- Support for more languages
- Database integration for report storage
- Real-time transcription
- Batch processing capabilities
- Web-based interface

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **OpenAI Whisper** - Speech recognition
- **TextBlob** - Sentiment analysis
- **Python Tkinter** - GUI framework

## 📧 Support

For issues, questions, or suggestions:
1. Check the troubleshooting section
2. Review logs for error details
3. Ensure all dependencies are installed correctly

---

**Built with ❤️ for QA professionals and call center managers**
