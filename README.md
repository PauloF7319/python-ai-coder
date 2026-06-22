# Python AI Coder

An AI-powered Python programming assistant built with Streamlit and Groq API.

## Application Preview
![Python AI Coder Screenshot](images/python-ai-coder-demo.png)

## Overview

Python AI Coder is a web-based assistant designed to help beginner and intermediate developers learn Python programming.

The application uses Large Language Models (LLMs) through the Groq API to provide:

- Python code examples
- Concept explanations
- Programming guidance
- Best practice recommendations
- Links to official documentation

The project was originally developed as part of the Data Science Academy Python Fundamentals Programme and was subsequently enhanced as a personal portfolio project.

---

## Features

- Interactive chat interface
- Python-focused AI assistant
- Conversation history management
- Secure API key input
- Python code generation
- Detailed explanations
- Documentation references
- Responsive Streamlit interface

---

## Technologies Used

- Python
- Streamlit
- Groq API
- OpenAI GPT OSS 20B
- Git
- GitHub
- Virtual Environments (venv)

---

## Project Structure

```text
python-ai-coder/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/PauloF7319/python-ai-coder.git
cd python-ai-coder
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment:

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## Example Questions

- How do I create a Hello World program in Python?
- How does a for loop work in Python?
- What is a lambda function?
- How can I use the map() function?
- What is the difference between a list and a tuple?

---

## Future Enhancements

- Chat export functionality
- Multiple model selection
- Conversation reset button
- Deployment to Streamlit Community Cloud
- Enhanced user interface
- Usage analytics dashboard

---

## Disclaimer

AI-generated responses may contain inaccuracies. Always validate code and technical recommendations before using them in production environments.

---

## Author

**Paulo Faria**

Software Development | Data Engineering | Analytics | AI Applications

GitHub: https://github.com/PauloF7319