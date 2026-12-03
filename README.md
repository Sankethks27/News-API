# 📰 News API — Python News Search

A simple command-line application built with **Python** that lets you search for news articles by topic. It uses [NewsAPI](https://newsapi.org/) to retrieve matching articles, sort them by publication date, and display their titles and source links directly in the terminal.

## ✨ Features

- 🔎 **Topic-based search:** Enter a keyword or topic of interest.
- 🕒 **Newest-first results:** Requests articles sorted by publication date.
- 📰 **Article listing:** Displays numbered article titles with links to the original stories.
- 💻 **Command-line interface:** Runs in your terminal without a web interface.

## 🛠️ Tech Stack

- **Language:** Python
- **HTTP client:** [`requests`](https://requests.readthedocs.io/)
- **News provider:** [NewsAPI](https://newsapi.org/)
- **Data format:** JSON

## 📁 Project Structure

```text
News-API/
├── main.py      # Fetches and displays news articles
└── README.md    # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- Python 3 installed on your machine
- Internet connection
- A NewsAPI key from [newsapi.org](https://newsapi.org/register)

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/News-API.git
cd News-API
```

### 2. Install the dependency

```bash
python -m pip install requests
```

### 3. Add your API key

Open `main.py` and replace the placeholder string:

```python
api = "Enter Your API Key"
```

with your own NewsAPI key:

```python
api = "YOUR_NEWSAPI_KEY"
```

> **Security note:** Do not commit your real API key to a public repository. The current script uses a hardcoded placeholder; loading the key from an environment variable is a recommended future improvement.

### 4. Run the application

```bash
python main.py
```

Depending on your system, you may need to run `python3 main.py` instead.

## 💡 Example Usage

**Input:**

```text
What type of news are you interested in today?
Artificial Intelligence
```

**Output format** (illustrative; actual articles vary):

```text
1 Example article about artificial intelligence https://example.com/article-1

****************************************

2 Another example article about AI https://example.com/article-2

****************************************
```

The script also prints the NewsAPI request URL before listing articles. Because that URL contains the API key, avoid sharing terminal output or logs publicly.

## ⚙️ How It Works

1. The program prompts for a news topic.
2. It sends a GET request to NewsAPI's [`/v2/everything`](https://newsapi.org/docs/endpoints/everything) endpoint with the entered search query and `sortBy=publishedAt`.
3. It decodes the JSON response and reads the `articles` collection.
4. It prints each article's title and URL, with a separator between results.

## 🔮 Potential Improvements

- Store the API key in an environment variable.
- Handle network errors, invalid API keys, and empty results gracefully.
- URL-encode user search queries using the `params` argument in `requests.get()`.
- Add options to filter news by language, date, or source.
- Add a simple graphical or web interface.

## 📚 References

- [NewsAPI Documentation](https://newsapi.org/docs)
- [NewsAPI Everything Endpoint](https://newsapi.org/docs/endpoints/everything)
- [Python Requests Documentation](https://requests.readthedocs.io/)

## 👨‍💻 Author

**[Sankethks27](https://github.com/Sankethks27)**

---

If you find this project useful, consider giving the repository a ⭐.

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
