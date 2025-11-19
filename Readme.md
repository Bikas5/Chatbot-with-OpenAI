AI Chatbot using OpenAI API (Python)

This project is a simple command-line chatbot built using the OpenAI Python SDK.
It takes user input from the terminal and returns AI-generated responses using the gpt-4o-mini model.

🚀 Features

Uses the official OpenAI Python Client

Continuous chat loop

Lightweight, simple, and easy to modify

Command-line based chatbot

📌 Prerequisites

Before running this project, ensure you have:

Python 3.8+

pip (Python package manager)

A valid OpenAI API Key
Create one here → https://platform.openai.com/api-keys

Internet connection

📦 Dependencies

Install required dependencies:

pip install openai


OR for the latest stable SDK:

pip install openai==1.59.0

📁 Project Structure
├── aibot.py
├── README.md

🔧 Setup Instructions
1️⃣ Clone the Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Set Your OpenAI API Key
Option 1: Environment Variable (Recommended)

Linux/macOS:

export OPENAI_API_KEY="your_api_key"


Windows PowerShell:

setx OPENAI_API_KEY "your_api_key"

Option 2: Hardcode in Code (Not Recommended)

Replace:

client = OpenAI(api_key="API Key")

▶️ Running the Chatbot

Run the script:

python aibot.py


Sample output:

You: Hello
Chatbot: Hi! How can I assist you today?
