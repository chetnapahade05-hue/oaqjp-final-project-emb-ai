# AI-Based Emotion Detection Application

An NLP-powered web application that analyses text and identifies the emotions expressed in it using IBM Watson NLP.

## Project Overview

This project was developed as part of the IBM Skills Network AI Engineering final project.

The application accepts a text statement, sends it to the IBM Watson NLP Emotion Detection service, and returns emotion scores for five categories:

- Anger
- Disgust
- Fear
- Joy
- Sadness

It also identifies the dominant emotion based on the highest emotion score.
## Application Screenshots

### 1. Application Homepage
<img width="906" height="651" alt="image" src="https://github.com/user-attachments/assets/6f071cce-01d4-4846-b088-52a41303b927" />


### 2. Emotion Detection – Joy
<img width="906" height="651" alt="image" src="https://github.com/user-attachments/assets/a567f4e0-d808-4d2d-a73f-53eeeb7b4b93" />


### 4. Error Handling
<img width="369" height="280" alt="image" src="https://github.com/user-attachments/assets/4dbb6fa7-2f82-4881-97e8-34deedf42aa9" />


### 5. Code Quality – Pylint
<img width="393" height="47" alt="image" src="https://github.com/user-attachments/assets/bc3859f5-36aa-44e0-8a3a-fa71c99bec53" />


## Features

- Text-based emotion detection
- Integration with the IBM Watson NLP EmotionPredict service
- Structured JSON response processing
- Identification of the dominant emotion
- Flask-based web application
- Input validation and error handling
- Unit testing using Python `unittest`
- Code quality analysis using Pylint

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| IBM Watson NLP | Emotion detection |
| Flask | Backend web framework |
| HTML and Bootstrap | User interface |
| JavaScript | Frontend interaction |
| Requests | API communication |
| unittest | Automated testing |
| Pylint | Static code analysis |
| Git and GitHub | Version control |

## Project Structure

```text
oaqjp-final-project-emb-ai/
│
├── final_project/
│   ├── EmotionDetection/
│   │   ├── __init__.py
│   │   └── emotion_detection.py
│   │
│   ├── server.py
│   └── test_emotion_detection.py
│
├── templates/
│   └── index.html
│
├── static/
│   └── mywebscript.js
│
└── README.md
```

## How to Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/chetnapahade05-hue/oaqjp-final-project-emb-ai.git
```

### 2. Open the project directory

```bash
cd oaqjp-final-project-emb-ai/final_project
```

### 3. Install dependencies

```bash
python -m pip install flask requests
```

### 4. Start the Flask application

```bash
python server.py
```

### 5. Open the application

Visit:

```text
http://127.0.0.1:5000
```

Enter a statement and click **Run Sentiment Analysis** to view the emotion detection results.

**Note:** The application currently uses the IBM Skills Network-hosted Watson NLP endpoint. Its availability outside the course lab environment is not guaranteed. The local Flask application requires access to that endpoint to perform live emotion detection.

## Running Unit Tests

From the `final_project` directory:

```bash
python -m unittest test_emotion_detection.py -v
```

The test suite checks the dominant emotion for five example statements covering joy, anger, disgust, sadness, and fear.

## Code Quality

The Flask server was analysed using Pylint.

```bash
python -m pylint server.py
```

The completed server code achieved a **10/10 Pylint score**.

## Learning Outcomes

Through this project, I gained practical experience in:

- Integrating an NLP service through an API
- Processing JSON responses in Python
- Building a modular Python application
- Developing a Flask-based web interface
- Handling invalid input and API responses
- Writing and executing unit tests
- Applying static code analysis
- Managing source code using Git and GitHub

## Future Improvements

- Deploy the application to a cloud platform.
- Add support for more languages.
- Improve API exception handling and response validation.
- Add additional automated tests.
- Explore alternative NLP models and compare their predictions.

## Author

**Chetna Pahade**

GitHub: [chetnapahade05-hue](https://github.com/chetnapahade05-hue)
