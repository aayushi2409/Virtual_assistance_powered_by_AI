# 🤖 Virtual Assistant Powered by AI

### An Intelligent, Voice-Enabled Personal Assistant for Smarter Everyday Productivity

A full-stack AI-powered Android application that combines **Generative AI, voice interaction, and intelligent task management** to create a personalized virtual assistant.

The application allows users to interact through voice and text, ask natural-language questions, manage reminders, organize academic schedules, and receive AI-generated responses through an interactive assistant interface.

---

## 🚀 Key Highlights

- **Generative AI Integration:** Uses pretrained Large Language Models (LLMs) through the Groq API to generate intelligent, context-aware responses.
- **Voice-Enabled Interaction:** Supports speech recognition, wake-word detection, and text-to-speech responses.
- **AI Student Planner:** Helps students organize their academic schedules and track task completion.
- **Intelligent Syllabus Processing:** Extracts topics from syllabus images and converts them into structured study checklists.
- **Personalized Experience:** Provides authentication, profile management, and persistent chat history.
- **FastAPI Backend:** Connects the Android application with AI services through REST APIs.

## ✨ Features & Functionalities

| Feature | Description |
|---|---|
| 🎙️ Voice Commands | Interact with the assistant using voice input. |
| 💬 Text-Based Chat | Ask questions and receive AI-generated responses. |
| 👂 Wake Word Detection | Activate the assistant using Porcupine wake-word detection. |
| 🧠 AI-Powered Responses | Generate natural-language responses using pretrained LLMs through Groq API. |
| 📚 AI Student Planner | Organize academic tasks and monitor study progress. |
| 📄 Syllabus Extraction | Extract syllabus topics from images and convert them into structured checklists. |
| ⏰ Reminder Management | Create and manage reminders. |
| 🔊 Text-to-Speech | Convert AI-generated responses into speech. |
| 🔐 User Authentication | Secure user authentication using Firebase Authentication. |
| 📝 Chat History | Store and retrieve previous conversations. |
| 👤 Profile Management | Manage personalized user information. |
| 📊 Jarvis Insights | View productivity and planner-related insights. |
| 📱 Device Commands | Execute supported local device actions through Android intents. |

## 🛠️ Technology Stack

### Android Frontend
- Kotlin
- Jetpack Compose
- Android Studio
- Android SpeechRecognizer
- Android Text-to-Speech (TTS)
- Porcupine Wake Word Detection
- Kotlin Coroutines

### Backend & AI Integration
- Python
- FastAPI
- RESTful APIs
- Groq API
- Pretrained Large Language Models (LLMs)
- Gemini API (Syllabus Image Processing)

### Database & Authentication
- Firebase Firestore
- Firebase Authentication
- Firebase Storage

### Networking & Development Tools
- Ktor Client
- Git & GitHub
- Postman
- Render (Backend Deployment)

## 🏗️ System Architecture

The application follows a client-server architecture where the Android application communicates with a Python-based FastAPI backend for AI-powered functionalities.

**AI Query Processing Workflow:**

1. User provides a query through voice or text.
2. Voice input is converted into text using Android Speech Recognition.
3. The application processes the request and identifies the appropriate action.
4. Local device commands are handled through Android intents.
5. General AI queries are sent to the FastAPI backend through REST APIs.
6. The backend communicates with the Groq API and pretrained LLM.
7. The generated response is returned to the Android application.
8. The response is displayed, converted into speech using TTS when applicable, and stored in chat history.

**Syllabus Processing Workflow:**

1. User provides a syllabus image.
2. The image is processed using Gemini API.
3. The AI extracts relevant syllabus topics.
4. Extracted topics are organized into a structured checklist.
5. Students can track their study progress through the planner.

## 🧠 Generative AI Implementation

The project focuses on integrating existing AI models into a practical application rather than training a language model from scratch.

Key AI implementations include:

- Integration of pretrained LLMs through the Groq API.
- Natural-language query processing and conversational response generation.
- Context-aware AI interactions.
- Gemini-powered syllabus image understanding and topic extraction.
- Conversion of unstructured syllabus content into structured study tasks.

This demonstrates practical implementation of **LLM APIs, prompt-based AI interaction, multimodal input processing, and AI-powered application development.**

## 📸 Application Screenshots

### 🔐 Login Screen
![Login Screen](screenshots/login_screen.jpeg)

### 🤖 Main Assistant Interface
![Assistant Home](screenshots/assistant_home.jpeg)

### 📱 Navigation Menu
![Menu](screenshots/menu_app.jpeg)

### 👤 Profile Management
![Profile](screenshots/profile_screen.jpeg)

### ⚙️ Settings Panel
![Settings](screenshots/settings_screen.jpeg)

### 📚 AI Student Planner
![Planner](screenshots/planner_progress.jpeg)

### 📊 Jarvis Insights Dashboard
![Insights](screenshots/jarvis_insights.jpeg)

### 📝 Intelligence History
![History](screenshots/intelligence_history.jpeg)

## ⚙️ Installation & Setup

### Prerequisites
- Android Studio
- JDK compatible with the project Gradle configuration
- Python 3.10+
- Firebase Project
- Groq API Key
- Gemini API Key

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_FOLDER>
```

### 2. Configure the Android Application

1. Open the project in Android Studio.
2. Sync the Gradle files.
3. Configure Firebase for the Android application.
4. Add the required API configurations.
5. Build and run the application on an Android device or emulator.

### 3. Configure the FastAPI Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables, including API credentials.

Start the backend server:

```bash
uvicorn main:app --reload
```

## 🌐 Live Backend

The FastAPI backend is deployed on Render.

- **Backend URL:** https://backend-m31m.onrender.com
- **API Documentation (Swagger):** https://backend-m31m.onrender.com/docs

The Android application communicates with the deployed backend through REST APIs for AI-powered functionalities.

### 4. Launch the Application

- Run the Android application from Android Studio.
- Register or log in using Firebase Authentication.
- Start interacting with the AI assistant using voice or text.


## 🎯 Project Outcomes

Through this project, we implemented and explored:

- Integration of Generative AI and pretrained Large Language Models.
- Development of REST APIs using FastAPI and Python.
- Android application development using Kotlin and Jetpack Compose.
- Voice-based human-computer interaction.
- Integration of third-party AI APIs.
- Firebase-based authentication and cloud data storage.
- AI-powered image understanding and information extraction.
- Client-server communication and application architecture.

## 🔮 Future Enhancements

- Improved conversational memory and personalized AI responses.
- More advanced AI-driven study recommendations.
- Enhanced task scheduling and productivity analytics.
- Expanded voice-controlled device automation.
- Additional AI-powered student productivity features.

---

**Developed as an academic team project | 7th Semester**

*Building intelligent applications by combining Generative AI, voice technology, and modern Android development.*

