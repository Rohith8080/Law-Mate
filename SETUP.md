# Setup and Run Instructions for Law-Mate AI Chatbot

## Prerequisites Setup Complete ✅
- Python virtual environment created
- All dependencies installed

## Before Running - Complete These Steps:

### 1. Get Google API Key
1. Visit https://makersuite.google.com/app/apikey
2. Create a new API key for Google Generative AI
3. Copy the API key

### 2. Update Configuration
1. Open `config.py`
2. Replace `"your-google-api-key-here"` with your actual Google API key

### 3. Add Law Image (Optional)
1. Find a legal-themed image (scales of justice, gavel, etc.)
2. Save it as `law.png` in the `images/` directory
3. If you skip this, the app will show a broken image icon but still work

## How to Run:

### Method 1: Using Terminal Command
```powershell
cd "e:\project\Law-Mate-main\Law-Mate-main"
E:/project/Law-Mate-main/Law-Mate-main/.venv/Scripts/python.exe -m streamlit run app.py
```

### Method 2: Direct Python Execution
```powershell
cd "e:\project\Law-Mate-main\Law-Mate-main"
E:/project/Law-Mate-main/Law-Mate-main/.venv/Scripts/streamlit.exe run app.py
```

## After Starting:
- The app will open in your default web browser
- Usually at http://localhost:8501
- You can interact with the Legal AI chatbot
- Select your language from the sidebar
- Ask legal questions related to Indian Penal Code

## Features:
- Multi-language support (English, Hindi, Bengali, etc.)
- Legal document analysis
- Conversation memory
- Online mode using Google Gemini AI
- RAG (Retrieval Augmented Generation) for accurate responses

## Git Setup (Optional):
If you want to push changes to your GitHub repository:

```powershell
# Initialize git repository (if not already done)
git init

# Add remote origin
git remote add origin https://github.com/Rohith8080/Law-Mate.git

# Add all files
git add .

# Commit changes
git commit -m "Updated Law-Mate with fixes and improvements"

# Push to GitHub
git push origin main
```

## Note:
- The app requires an internet connection for the Google Generative AI API
- Offline mode is mentioned but not fully implemented yet
- Make sure your API key has sufficient credits
- All dependencies are installed and configured
