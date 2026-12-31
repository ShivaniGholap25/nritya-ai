# 🩰 Nritya.ai: Bharatanatyam Exam Assistant

An AI-powered question-answering assistant for Bharatanatyam exam preparation. Ask a theory question, and get a point-wise, exam-style answer taken from your textbook.

## 📌 What It Does

Bharatanatyam students often have to search a long theory book for the answer to one question. Nritya.ai does that search for you. You ask a question, it finds the most relevant parts of the textbook PDF, and it writes a short answer in exam-style points.

## ⚙️ How It Works

1. The textbook PDF (`books/theory.pdf`) is split into small pieces of text.
2. An embedding model turns each piece into numbers, and **FAISS** stores them in a searchable index.
3. When you ask a question, FAISS finds the pieces closest in **meaning** to it, not just the ones with the same words.
4. A small text-generation model writes the answer using only those pieces, so the answer comes from the textbook.

## ✨ Features

- Three ways to use it: web interface, Streamlit app and command-line
- FastAPI backend
- Answers in short, bullet-point, exam-style format
- Works **offline** after a one-time model download
- Answers come from your own textbook PDF

## 🛠️ Tech Stack

Python • FastAPI • FAISS • Hugging Face • Streamlit • HTML / CSS / JavaScript

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- Internet connection (only for the first setup)
- About 500 MB of free disk space for the models

### Step 1: Clone the project and install dependencies

```bash
git clone https://github.com/ShivaniGholap25/nritya-ai.git
cd nritya-ai
pip install -r requirements.txt
```

### Step 2: Download the models (first time only)

This needs an internet connection. After this step, everything works offline.

```bash
python download_models.py
```

This downloads:
- Embedding model (~80 MB)
- Text generation model (~250 MB)

**Total download:** about 330 MB, one time only.

### Step 3: Create the knowledge base (if not already done)

If you haven't created the FAISS index yet:

```bash
python app.py
```

This reads `books/theory.pdf` and creates the searchable index.

## 🎯 Running the Application

### Option 1: Web interface (recommended) 🌐

```bash
python api.py
```

Then open `http://localhost:8000` in your browser. The web page is responsive and works on mobile screens.

### Option 2: Streamlit interface 📊

```bash
streamlit run frontend.py
```

The browser opens automatically.

### Option 3: Command line 💻

```bash
python ask.py
```

Type your question in the terminal. Type `exit` to quit.

## 📝 Example Questions

- "What is Bharatanatyam?"
- "Explain the types of adavus"
- "What are the hand gestures used in Bharatanatyam?"
- "Describe the history of Bharatanatyam"

## 💡 Usage Tips

1. Ask specific questions for better answers.
2. Use exam-style questions, such as "What are the types of adavus?"
3. Answers are written as bullet points for easy revision.
4. The assistant searches your PDF only, so the book you add decides what it can answer.

## 📁 Project Structure

```
nritya-ai/
├── api.py                 # FastAPI web server
├── frontend.py            # Streamlit interface
├── ask.py                 # Command-line interface
├── app.py                 # PDF processing and FAISS index creation
├── download_models.py     # Downloads models (run once)
├── static/                # Web frontend files
│   ├── index.html
│   ├── style.css
│   └── script.js
├── faiss_index/           # Vector database (created by app.py)
├── books/
│   └── theory.pdf         # The textbook PDF
└── requirements.txt       # Python dependencies
```

## 🌐 Offline Mode

After the first setup, the app works without internet:

- Models are saved on your computer
- The web interface files are self-contained

See `OFFLINE_SETUP.md` for details.

## 🔧 Troubleshooting

**"Model not found" error**
Run `python download_models.py` first (needs internet).

**"FAISS index not found" error**
Run `python app.py` to create the index from the PDF.

**Port 8000 is already in use**
Open `api.py` and change the port number:

```python
uvicorn.run(app, host="0.0.0.0", port=8000)
```

to another port, for example `port=8001`.

**Models download even when offline**
Check that `python download_models.py` finished successfully and that the models are saved in `~/.cache/huggingface/`.

## 🛠️ Development

To change the project:

- Edit `api.py` for backend changes
- Edit the files in `static/` for the web interface
- Edit `frontend.py` for the Streamlit interface
- Edit `app.py` to change how the PDF is processed

## 📄 License

This project is for educational purposes.

---

**Need help?** See `OFFLINE_SETUP.md` for offline setup or `QUICK_START.md` for a quick reference.
