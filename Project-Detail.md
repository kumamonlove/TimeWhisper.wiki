# ChatGPT Time Management Web App Wiki

## 1. Overview

This project aims to develop a ChatGPT-based time management web application that allows users to interact with a chatbot to log their time usage, analyze it, and receive personalized time management suggestions.

### 1.1 Front-end
#### 1.1.1 React
The front-end of the application is developed using React. React is a JavaScript library for building user interfaces. It is used to create the main pages including login, registration, chat interface, and analysis dashboard.
- Routing: Implemented using `react-router-dom`
- HTTP requests: Managed with `axios`
- Component structure: Pages (Login, Register, Chat, Analysis), Components (ChatBox, MessageList, ChartView, NavBar)

### 1.2 Back-end
#### 1.2.1 Node.js + Express
Node.js provides a JavaScript runtime for building the backend server. Express is a minimal and flexible Node.js web application framework.
- Handles API routes: `/api/register`, `/api/login`, `/api/chat`, `/api/analyze`
- Integrates with OpenAI API and MySQL
- Implements JWT-based authentication
- Uses middlewares for `cors`, `express.json()`, and custom authentication

### 1.3 Database
#### 1.3.1 MySQL (via PlanetScale)
MySQL is used as the primary database to store user information, chat history, and analysis results.
- PlanetScale is used for managed, scalable hosting
- Tables:
  - `Users` for authentication
  - `Conversations` for session management
  - `Messages` for storing all interactions
  - `Analysis` (optional) for saving generated summaries

### 1.4 Chatbot
#### 1.4.1 GPT-4o-mini
GPT-4o-mini will be integrated using the OpenAI API to power the chatbot. Users can input their daily logs, ask for planning advice, and get feedback.
- Use OpenAI Chat Completions endpoint
- Use `openai` NPM SDK
- Use role-based message structuring with `system`, `user`, `assistant`
- Prompt Engineering: Write system prompts to guide GPT to behave like a time management assistant
  - Example: "You are a time management assistant helping users review and plan their daily activities. Based on the logs provided, summarize their current time allocation and suggest improvements."
- Optionally use JSON output formatting

[[OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)](https://platform.openai.com/docs/guides/prompt-engineering)

### 1.5 Data Visualization
#### 1.5.1 ECharts
ECharts, a powerful charting and visualization library, is used to display time usage statistics such as time allocation charts and progress trends.
- Integrated using `echarts-for-react`
- Graph types:
  - Pie charts for activity distribution
  - Bar charts for daily usage comparisons
  - Line charts for time-based trends
  - Optional: radar charts or calendar heatmaps

---

## 2. Detailed Steps

### 2.1 Build Environment

#### 2.1.1 Install Node.js
Download from [https://nodejs.org/](https://nodejs.org/). Verify installation:
```bash
node -v
npm -v
```

#### 2.1.2 Install VSCode
Download from [https://code.visualstudio.com/](https://code.visualstudio.com/). Install recommended extensions:
- ESLint
- Prettier
- Path IntelliSense
- React snippets

### 2.2 Initialize Front-end

#### 2.2.1 Create React App
(https://create-react-app.dev/docs/documentation-intro)
```bash
npx create-react-app time-manager-app
cd time-manager-app
npm start
```

#### 2.2.2 Install Front-end Libraries
```bash
npm install axios react-router-dom echarts-for-react
```
- `axios`: HTTP requests to backend
- `react-router-dom`: Page routing
- `echarts-for-react`: Embeds ECharts

#### 2.2.3 Project Structure
```
time-manager-app/
├── src/
│   ├── pages/
│   │   ├── Login.js
│   │   ├── Register.js
│   │   ├── Chat.js
│   │   └── Analysis.js
│   ├── components/
│   │   ├── ChatBox.js
│   │   ├── MessageList.js
│   │   ├── ChartView.js
│   │   └── NavBar.js
```

### 2.3 Initialize Back-end

#### 2.3.1 Create Backend Project
```bash
mkdir time-manager-server
cd time-manager-server
npm init -y
```

#### 2.3.2 Install Back-end Libraries
```bash
npm install express cors dotenv mysql2 openai bcrypt jsonwebtoken
```

#### 2.3.3 Entry File `index.js`
```js
const express = require("express");
const cors = require("cors");
const dotenv = require("dotenv");
dotenv.config();

const app = express();
app.use(cors());
app.use(express.json());

app.get("/ping", (req, res) => res.send("pong"));

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

### 2.4 Configure MySQL with PlanetScale

#### 2.4.1 Set Up Database
- Go to [https://app.planetscale.com/](https://app.planetscale.com/)
- Create new database
- Copy credentials for connection

#### 2.4.2 Create Tables
```sql
CREATE TABLE Users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255),
  email VARCHAR(255) UNIQUE,
  password_hash VARCHAR(255),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Conversations (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  title VARCHAR(255),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Messages (
  id INT AUTO_INCREMENT PRIMARY KEY,
  conversation_id INT,
  user_id INT,
  role ENUM('user', 'assistant'),
  content TEXT,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 2.5 Connect OpenAI API

#### 2.5.1 Install SDK
```bash
npm install openai
```

#### 2.5.2 Use GPT in Backend
```js
const { OpenAIApi, Configuration } = require("openai");
const openai = new OpenAIApi(new Configuration({ apiKey: process.env.OPENAI_API_KEY }));

const response = await openai.createChatCompletion({
  model: "gpt-4o",
  messages: [...],
  temperature: 0.7
});
```

### 2.6 Authentication with JWT

#### 2.6.1 Register
- Hash password with `bcrypt`
- Insert into `Users`

#### 2.6.2 Login
- Verify password
- Return JWT with `jsonwebtoken`

#### 2.6.3 Middleware
```js
const authenticateToken = (req, res, next) => {
  const token = req.headers["authorization"]?.split(" ")[1];
  if (!token) return res.sendStatus(401);
  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) return res.sendStatus(403);
    req.user = user;
    next();
  });
};
```

### 2.7 Chat Module
- Route: `POST /api/chat`
- Fetch recent messages from DB
- Construct `messages` array
- Call GPT
- Save user and assistant messages to DB

### 2.8 Analysis Module
- Route: `POST /api/analyze`
- Fetch recent messages (user role)
- Send prompt + messages to GPT
- Return advice and optional time distribution
- Save analysis to `Analysis` table (optional)

### 2.9 Visualize with ECharts
```jsx
import ReactECharts from 'echarts-for-react';
const option = {
  title: { text: 'Time Allocation' },
  tooltip: {},
  legend: { data: ['Hours'] },
  series: [
    {
      name: 'Hours',
      type: 'pie',
      radius: '50%',
      data: [
        { value: 40, name: 'Work' },
        { value: 20, name: 'Study' },
        { value: 10, name: 'Leisure' }
      ]
    }
  ]
};
<ReactECharts option={option} />
```

### 2.10 Deployment

#### 2.10.1 Front-end with Vercel
- Push to GitHub
- Connect Vercel to repo
- Set `REACT_APP_API_URL`
- Auto deploy on commit

#### 2.10.2 Back-end with Render
- Push to GitHub
- Create new Web Service
- Set environment variables:
  - `OPENAI_API_KEY`
  - `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`
  - `JWT_SECRET`
- Build: `npm install`
- Start: `node index.js`

#### 2.10.3 Database with PlanetScale
- Use the generated SSL connection string
- Configure schema
- Use CLI or dashboard to manage