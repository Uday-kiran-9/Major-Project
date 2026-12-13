# 🤖 Agent Riya 9.0 – AI Voice Assistant

**Agent Riya 9.0** is a Python-based AI Voice Assistant designed to make everyday computer interactions easier through voice commands. It features a modern graphical user interface, speech recognition, voice responses, web navigation, information retrieval, and a built-in To-Do Task Management System.

The application listens to user commands, processes them, and responds through both text and voice.

## ✨ Features

- 🎙️ **Voice Recognition:** Recognizes spoken commands using SpeechRecognition.
- 🔊 **Text-to-Speech:** Responds to users with natural voice output using pyttsx3.
- 🖥️ **Graphical User Interface:** Modern dark-themed interface built using Tkinter.
- 🌐 **Web Navigation:** Opens YouTube, Google, and Gmail through voice commands.
- 📚 **Information Retrieval:** Fetches short explanations and definitions using Wikipedia.
- 📝 **Task Management:** Add, remove, complete, and clear tasks using voice commands.
- 💾 **Task Persistence:** Automatically saves tasks in a JSON file.
- 🧮 **Application Control:** Opens the Windows Calculator.
- 👋 **Exit Command:** Safely closes the application when the user says "exit", "quit", or "bye".
- 🔵 **Listening Indicator:** Displays an animated indicator when voice listening is active.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Tkinter | Graphical User Interface |
| SpeechRecognition | Speech-to-text conversion |
| PyAudio | Microphone input |
| pyttsx3 | Text-to-speech conversion |
| Wikipedia API | Information retrieval |
| Pillow (PIL) | GUI graphics and background design |
| JSON | Task data storage |
| Threading | Background voice processing |

## 📂 Project Structure

```text
Agent-Riya-9.0/
│
├── agent_riya_9_0.py    # Main application
├── tasks.json           # Automatically generated task storage
├── README.md            # Project documentation
└── requirements.txt     # Python dependencies (optional)
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Agent-Riya-9.0.git
```

### 2. Navigate to the Project Directory

```bash
cd Agent-Riya-9.0
```

### 3. Install Required Dependencies

```bash
pip install SpeechRecognition pyttsx3 wikipedia pillow
```

### 4. Install PyAudio

PyAudio is required to access the microphone.

```bash
pip install pipwin
pipwin install pyaudio
```

If `pipwin` does not work with your Python environment, install a compatible PyAudio package for your Python version and operating system.

### 5. Run the Application

```bash
python agent_riya_9_0.py
```

**Note:** This project is designed for Windows. Ensure that your microphone is connected and accessible.

## 🎤 Available Voice Commands

Here are some example commands you can use with Agent Riya 9.0.

| Voice Command | Action |
|---|---|
| `Open YouTube` | Opens YouTube |
| `Open Google` | Opens Google |
| `Open Gmail` | Opens Gmail |
| `Open Calculator` | Opens Windows Calculator |
| `Add task buy groceries` | Adds a new task |
| `Remove task 1` | Removes the first task |
| `Complete task 1` | Marks the first task as completed |
| `Clear all tasks` | Deletes all saved tasks |
| `What is Python?` | Retrieves a short Wikipedia explanation |
| `Explain Artificial Intelligence` | Explains the requested topic |
| `Define Machine Learning` | Retrieves a definition |
| `Exit` | Closes the application |

## 🖥️ User Interface

The application provides:

- A dark-themed graphical interface.
- A conversation panel displaying user commands and assistant responses.
- An animated microphone listening indicator.
- A dedicated To-Do Task Management panel.
- A gradient background and organized layout.

## 💾 Data Storage

Agent Riya 9.0 uses a JSON file (`tasks.json`) to store task information.

Each task contains:
- Task description
- Completion status

Tasks are automatically saved when added, removed, completed, or cleared. They remain available when the application is restarted, provided the JSON file is retained.

## 🔮 Future Enhancements

Potential improvements for future versions include:

- AI-powered conversational responses.
- Weather updates and news retrieval.
- Email and messaging integration.
- Reminder notifications.
- More advanced computer automation.
- Multilingual voice recognition.
- Improved error handling and voice interaction.

## 👨‍💻 Developer

**Developed as a Python-based AI Voice Assistant project.**

## 📜 License

This project is open-source and available for learning and educational purposes. You may modify and enhance it with appropriate attribution.
