# 🔍 Research Summarizer Extension

An AI-powered Chrome Extension that summarizes selected web content and allows note-taking using **Google Gemini API** and a **Spring Boot** backend.

## 🧠 What It Does

- ✨ Select any text on a webpage
- 🧠 Click "Summarize" to get instant AI-generated insights
- 📝 Save personal notes that **persist across tabs and sessions**
- 🔒 Secure API handling through Spring Boot backend
- 🧪 Built to help with faster research, reading, and understanding content online

---

## 🛠️ Tech Stack

- **Frontend**: Chrome Extension (HTML, CSS, JavaScript)
- **Backend**: Spring Boot (Java)
- **AI Integration**: Google Gemini API
- **Browser APIs**: `chrome.scripting`, `chrome.storage`, `chrome.sidePanel`
- **Storage**: Chrome Storage API for local persistence

---

## 📁 Project Structure

```
research-summarizer-extension/
├── backend/
│   └── research-assistant/          # Spring Boot application
│       ├── src/
│       │   ├── main/
│       │   │   ├── java/
│       │   │   └── resources/
│       │   └── test/
│       ├── pom.xml
│       └── target/
└── extension/                       # Chrome Extension files
    ├── sidepanel.html
    ├── sidepanel.js
    ├── sidepanel.css
    ├── content.js
    ├── background.js
    ├── manifest.json
    ├── icons/
    └── ...
```

---

## 🚀 Setup Instructions

### Prerequisites
- **Java 11+** and **Maven 3.6+**
- **Google Chrome** browser
- **Gemini API key** from [Google AI Studio](https://makersuite.google.com/app/apikey)

### 1️⃣ Backend Setup

1. **Get your Gemini API Key**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Copy the key for configuration

2. **Configure Spring Boot Application**
   ```bash
   cd backend/research-assistant
   ```

3. **Set up API Configuration**
   
   Add to `src/main/resources/application.properties`:
   ```properties
   # Gemini API Configuration
   gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
   gemini.api.key=YOUR_API_KEY_HERE
   
   # Server Configuration
   server.port=8080
   
   # CORS Configuration (for Chrome Extension)
   spring.web.cors.allowed-origins=chrome-extension://*
   ```

   **💡 Tip**: Use environment variables for production:
   ```properties
   gemini.api.key=${GEMINI_API_KEY:your-default-key}
   ```

4. **Start the Spring Boot Backend**
   ```bash
   ./mvnw spring-boot:run
   ```
   
   Backend will be available at: `http://localhost:8080`

### 2️⃣ Extension Setup

1. **Configure Extension for Local Backend**
   
   Open `extension/manifest.json` and ensure it includes:
   ```json
   {
     "host_permissions": [
       "http://localhost:8080/*"
     ],
     "permissions": [
       "storage",
       "sidePanel",
       "scripting"
     ]
   }
   ```

### 3️⃣ Load Extension in Chrome

1. **Open Chrome Extensions**
   - Navigate to `chrome://extensions/`
   - Enable **Developer Mode** (toggle in top-right corner)

2. **Load the Extension**
   - Click **"Load unpacked"**
   - Select the `extension/` folder from this project
   - Extension should appear in your extensions list

3. **Pin Extension** (Optional)
   - Click the puzzle piece icon (🧩) in Chrome toolbar
   - Pin "Research Summarizer" for easy access

✅ **You're all set!** The extension is now ready to use.

---

## 📖 How to Use

1. **Ensure Backend is Running**
   ```bash
   cd backend/research-assistant
   ./mvnw spring-boot:run
   ```

2. **Browse Any Webpage** in Chrome

3. **Select Text** you want to summarize

4. **Open Extension** 
   - Click extension icon or use side panel
   - Click **"Summarize"** button

5. **View AI Summary** in the extension panel

6. **Save Notes** 
   - Add personal notes in the text area
   - Notes automatically persist across tabs and browser sessions

---

## 🔌 API Endpoints

The Spring Boot backend provides:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/research/process` | Process and summarize text using Gemini AI |
| `GET` | `/api/health` | Health check endpoint |

**Request Format:**
```json
{
  "text": "Selected text content to summarize",
  "context": "optional context"
}
```

**Response Format:**
```json
{
  "summary": "AI-generated summary",
  "timestamp": "2024-01-01T12:00:00Z"
}
```

---

## 🧪 Features

- 🔍 **Smart Summarization**: AI-powered content analysis using Google Gemini
- 📝 **Persistent Notes**: Local storage that survives browser restarts
- 💾 **Cross-Tab Sync**: Notes accessible across different browser tabs
- 🧼 **Clean UI**: Minimal, responsive side panel interface
- ⚡ **Fast Processing**: Optimized API calls through Spring Boot backend
- 🔒 **Secure**: API keys handled server-side, notes stored locally

---

## 💻 Development

### Backend Development
```bash
cd backend/research-assistant
./mvnw spring-boot:run
# Backend auto-reloads on file changes
```

### Extension Development
1. Make changes in `extension/` folder
2. Go to `chrome://extensions/`
3. Click refresh icon (🔄) on extension card
4. Test changes immediately

### Environment Variables
Create `.env` file in backend directory:
```env
GEMINI_API_KEY=your_actual_api_key_here
SERVER_PORT=8080
```

---


## 🤝 Contributing

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature-amazing-feature`
3. **Commit** your changes: `git commit -m 'Add amazing feature'`
4. **Push** to branch: `git push origin feature-amazing-feature`
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙋‍♂️ Author

**Made with ❤️ by [Priyanshu Vishwakarma](https://github.com/priyyannshhu)**

---

## ⭐ Support

Found this helpful? 
- ⭐ **Star the repository**
- 🐛 **Report issues** on GitHub
- 💡 **Share feedback** and feature requests
- 🔄 **Share** with fellow developers

---

**Happy Researching! 🔍✨**
