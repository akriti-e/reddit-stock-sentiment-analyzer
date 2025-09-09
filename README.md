<div align="center">

# 📈 Reddit Stock Sentiment Analyzer

*Harness the power of Reddit to predict market sentiment with AI-driven analysis*

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg?logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg?logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Reddit API](https://img.shields.io/badge/Reddit-API-orange.svg?logo=reddit&logoColor=white)](https://www.reddit.com/dev/api/)
[![NLTK](https://img.shields.io/badge/NLTK-Sentiment-red.svg)](https://www.nltk.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[Features](#-features) • [Quick Start](#-quick-start) • [Usage](#-usage) • [API Setup](#-reddit-api-setup) • [Contributing](#-contributing)

![Demo GIF](https://via.placeholder.com/800x400/1a1a2e/eee?text=Stock+Sentiment+Dashboard)

</div>

---

## 🚀 Features

<table>
<tr>
<td>

### 🤖 AI-Powered Analysis
- **VADER Sentiment Engine** for accurate emotion detection
- **Real-time Reddit scraping** from multiple subreddits
- **Machine Learning insights** with scikit-learn

</td>
<td>

### 📊 Beautiful Visualizations
- **Interactive charts** with matplotlib
- **Trend analysis** over time periods
- **Sentiment heatmaps** for different stocks

</td>
</tr>
<tr>
<td>

### 🌐 Dual Interface
- **Command-line tool** for quick analysis
- **Web dashboard** for comprehensive insights
- **RESTful API** for integration

</td>
<td>

### 📈 Stock Integration
- **Live market data** correlation
- **Multi-symbol support** (AAPL, TSLA, GME, etc.)
- **Historical sentiment tracking**

</td>
</tr>
</table>

---

## ⚡ Quick Start

### 🔧 Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/reddit-stock-sentiment.git
cd reddit-stock-sentiment

# Install dependencies
pip install -r requirements.txt
```

### 🔑 Reddit API Setup

1. **Create Reddit App** → [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps)
2. **Choose "script" application type**
3. **Copy credentials to `.env` file**:

```bash
# Create .env file
REDDIT_CLIENT_ID=your_client_id_here
REDDIT_CLIENT_SECRET=your_client_secret_here
REDDIT_USER_AGENT=StockSentiment/1.0
```

### 🚀 Launch

```bash
# Command Line Analysis
python stock_sentiment.py TSLA

# Web Dashboard
python src/app.py
# Open → http://localhost:5000
```

---

## 💡 Usage

### 🖥️ Command Line Interface

```bash
# Analyze a single stock
python stock_sentiment.py AAPL

# Analyze with custom parameters
python stock_sentiment.py GME --posts 100 --days 7
```

### 🌐 Web Dashboard

1. **Start the server**: `python src/app.py`
2. **Open browser**: `http://localhost:5000`
3. **Enter stock symbol**: Type any stock ticker (AAPL, TSLA, GME, etc.)
4. **View results**: Get instant sentiment analysis with beautiful charts

---

## 🏗️ Project Architecture

```
📦 reddit-stock-sentiment/
├── 🎯 stock_sentiment.py          # Main CLI application
├── 📁 src/
│   ├── 🌐 app.py                  # Flask web server
│   ├── 🤖 reddit_sentiment.py    # Reddit API & NLP engine
│   ├── 📊 stock_data.py           # Market data integration
│   ├── 📁 models/
│   │   └── 🧠 sentiment_analyzer.py  # AI sentiment model
│   ├── 📁 templates/
│   │   └── 🎨 index.html          # Modern web interface
│   └── 📁 visualization/
│       └── 📈 plotter.py          # Chart generation
├── 📄 requirements.txt            # Dependencies
├── 🔒 .env                        # API credentials
└── 📚 README.md                   # You are here!
```

---

## 🛠️ Tech Stack

<div align="center">

| Category | Technologies |
|----------|-------------|
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) |
| **AI/ML** | ![NLTK](https://img.shields.io/badge/NLTK-154f3c?style=flat) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) |
| **Data** | ![Pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-013243?style=flat&logo=numpy&logoColor=white) |
| **Visualization** | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat) |
| **API** | ![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=flat&logo=reddit&logoColor=white) ![PRAW](https://img.shields.io/badge/PRAW-orange?style=flat) |

</div>

---

## 🎨 Sample Output

```
🔍 Analyzing TSLA sentiment from Reddit...

📊 Results for TSLA:
┌─────────────────────────────────────────┐
│  Sentiment Score: 0.64 (Bullish 🚀)    │
│  Posts Analyzed: 150                    │
│  Positive: 68% 📈                       │
│  Negative: 32% 📉                       │
│  Trending Subreddits: r/stocks, r/WSB  │
└─────────────────────────────────────────┘

💡 Market Insight: Strong positive sentiment detected!
```

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **🍴 Fork the repository**
2. **🌿 Create your feature branch** (`git checkout -b feature/AmazingFeature`)
3. **💾 Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **📤 Push to the branch** (`git push origin feature/AmazingFeature`)
5. **🔀 Open a Pull Request**

### 💡 Ideas for Contributions
- [ ] Add more sentiment analysis models
- [ ] Integrate with more social platforms (Twitter, Discord)
- [ ] Create mobile-responsive design
- [ ] Add real-time WebSocket updates
- [ ] Implement user authentication
- [ ] Add historical data caching

---

## 📜 License

<div align="center">

**MIT License** - feel free to use this project for personal or commercial purposes.

[View License](LICENSE) | [Report Bug](../../issues) | [Request Feature](../../issues)

---

**⭐ Star this repo if it helped you!**

*Built with ❤️ by the community*

</div> 