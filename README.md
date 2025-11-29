# 🌟 EmotionSense – AI Emotion Detection & Mental Wellness Companion

<div align="center">

![EmotionSense Badge](https://img.shields.io/badge/EmotionSense-AI%20Emotion%20Assistant-purple?style=for-the-badge&logo=brain&logoColor=white)

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-Visit%20App-success?style=for-the-badge)](https://emotionsense.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-Repo-black?style=for-the-badge&logo=github)](https://github.com/ishaq019/EmotionSense)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-Framework-green?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com)

**An AI-powered real-time emotion detection system that blends computer vision, deep learning, and intelligent conversational support to enhance mental wellness.**

</div>

---

## ✨ Core Features

### 🎭 Real-Time Emotion Recognition
- 📹 Live webcam-based detection  
- 🧠 Deep learning model for high accuracy  
- 😊 Detects *happy, sad, stressed, neutral, anxious, angry, depressed*  
- 📊 Smooth UI with confidence visualizations  

---

### 🤖 AI Chat Support (Groq + Llama)
- ⚡ Ultra-fast inference using **Groq API**  
- 💬 Emotion-aware conversation  
- 🎯 Personalized mental wellness assistance  
- 🔄 Continues chatting even when detection stops  

---

### 📈 Insights & Analytics
- 📊 Emotion frequency tracking  
- 🕒 Timeline-based mood analysis  
- 📁 Personalized emotion reports  
- 📈 Week/month trend visualizations  

---

### 🔐 Secure User System
- 🔑 Email verification  
- 🔒 Password reset and hashing  
- 👤 User dashboard with preferences  
- 🛡️ Robust privacy protection  

---

## 🛠️ Technology Stack

<div align="center">

### **Backend**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python)
![Flask](https://img.shields.io/badge/Flask-000?style=flat&logo=flask)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=flat&logo=opencv)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql)

### **Frontend**
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs)

</div>

---

## 📋 Requirements
- Python 3.8+  
- Webcam  
- Stable internet connection  

---

## 🔧 Local Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/ishaq019/EmotionSense.git
cd EmotionSense


### 2. **Create Virtual Environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. **Install Dependencies**
```bash
pip install -r requirements.txt
```

### 4. **Environment Variables**
Create a `.env` file:
```env
SECRET_KEY=your-secret-key-here
GROQ_API_KEY=your-groq-api-key
OPENAI_API_KEY=your-openai-api-key
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password
```

### 5. **Run Application**
```bash
python app.py
```

Visit `http://localhost:5000` 🌐

---

## 🌐 Deployment

### **Deploy to Render** (Recommended)

1. **Fork this repository**
2. **Connect to Render**: [dashboard.render.com](https://dashboard.render.com)
3. **Create Web Service** from your GitHub repository
4. **Configure**:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn --bind 0.0.0.0:$PORT app:app`
5. **Set Environment Variables** (API keys, etc.)
6. **Deploy** 🚀

📖 **Detailed Guide**: See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)

---

## 📁 Project Structure

```
EmotiCare/
├── 📄 app.py                    # Main Flask application
├── 📄 wsgi.py                   # WSGI entry point
├── 📄 requirements.txt          # Dependencies
├── 📄 Procfile                  # Deployment config
├── 📂 backend/                  # Backend logic
│   ├── 📂 models/              # ML & database models
│   ├── 📂 routes/              # API routes
│   └── 📂 utils/               # Utilities
├── 📂 frontend/                 # Frontend
│   ├── 📂 static/              # CSS, JS, assets
│   └── 📄 *.html               # Templates
├── 📂 models/                   # Pre-trained ML models
└── 📄 README.md                # This file
```

---

## 🎯 Key Features Showcase

### **🎭 Emotion Detection Interface**
- Large, responsive camera view
- Real-time emotion analysis
- Single-line emotion display
- Professional UI with purple glow effects

### **💬 AI Chat Integration**
- Context-aware responses based on emotions
- Support for multiple AI providers (Groq, OpenAI)
- Continuous conversation flow
- Emotional support and suggestions

### **📊 Analytics Dashboard**
- Emotion tracking over time
- Visual charts and graphs
- Progress monitoring
- Personalized insights

---

## 🤝 Contributing

1. **Fork** the repository
2. **Create** feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to branch (`git push origin feature/AmazingFeature`)
5. **Open** Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Developer

<div align="center">

**ishaq019**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ishaq019)

</div>

---

## 🙏 Acknowledgments

- **TensorFlow** team for ML frameworks
- **OpenCV** community for computer vision tools
- **Groq** for advanced AI capabilities
- **Render** for reliable cloud hosting
- **Open Source** community for inspiration

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

**Made with ❤️ by [ishaq019](https://github.com/ishaq019)**

</div>
