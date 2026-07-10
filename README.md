# ✋ Rock Paper Scissors Classifier

An AI-powered hand gesture recognition web application built using **Google Teachable Machine** and **TensorFlow.js**. The application classifies **Rock**, **Paper**, and **Scissors** gestures in real time using a webcam directly in the browser without requiring any backend server.

---

## ✨ Features

- ✋ Real-time hand gesture recognition
- 📷 Live webcam integration
- 🤖 AI-powered image classification
- ⚡ Browser-based inference using TensorFlow.js
- 🎮 Recognizes Rock, Paper, and Scissors gestures
- 🌐 Simple and responsive user interface

---

## 🖼️ Demo

> **Live Demo:** *(Add your deployed website link here)*

---

## 📸 Screenshots

### Home Page

<img src="screenshots/home.png" width="900"/>

### Live Prediction

<img src="screenshots/prediction.png" width="900"/>

---

## 🧠 How It Works

1. The webcam captures live video frames.
2. TensorFlow.js loads the trained Teachable Machine model.
3. Each frame is analyzed in real time.
4. The AI predicts whether the gesture is **Rock**, **Paper**, or **Scissors**.
5. The predicted class and confidence score are displayed instantly.

---

## 🛠️ Tech Stack

### Machine Learning
- Google Teachable Machine
- TensorFlow.js

### Frontend
- HTML5
- CSS3
- JavaScript

### Deployment
- Browser-based Application
- Webcam API

---

## 📂 Project Structure

```text
Rock-Paper-Scissors-Classifier
│
├── model
│   ├── model.json
│   ├── metadata.json
│   └── weights.bin
│
├── images
│
├── screenshots
│   ├── UI.png
│
├── index.html
├── style.css
├── script.js
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/rock-paper-scissors-classifier.git
```

Move into the project directory.

```bash
cd rock-paper-scissors-classifier
```

Open the project using **Live Server** in VS Code or any local web server.

---

## 📊 Model Information

The image classification model was trained using **Google Teachable Machine** on custom images of the following classes:

- ✊ Rock
- ✋ Paper
- ✌️ Scissors

The trained model is exported and deployed using **TensorFlow.js**, enabling inference directly in the browser without requiring a backend server.

---

## 🚀 Future Enhancements

- 🎮 Automatic game scoring
- 👥 Multiplayer mode
- 📱 Mobile device support
- 📊 Prediction confidence visualization
- 🔊 Voice feedback
- 🎨 Improved UI/UX

---

## 👨‍💻 Author

**Hriday Siddharth**

Computer Science Undergraduate

📧 hridaysiddharth08@gmail.com

💼 LinkedIn: https://www.linkedin.com/in/hriday-siddharth/

---

## ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub.
