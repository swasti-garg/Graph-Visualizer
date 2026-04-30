# Graph Algorithm Visualizer 

An interactive web-based platform to **build, analyze, and visualize graph algorithms in real-time**, with support for both manual input and AI-assisted graph extraction from C++ code.

---

## Overview

This project enables users to:

- Construct graphs manually using an interactive UI  
- Upload C++ code to automatically extract graph structure  
- Run core graph algorithms  
- Visualize algorithm execution step-by-step  

It combines **systems programming (C++)**, **backend integration (Node.js)**, and **frontend visualization** into a unified application.

---
## Live Demo

https://graph-visualizer-4iod.onrender.com

## Key Features

- 🎯 **Interactive Graph Builder**
  - Add nodes and edges dynamically  
  - Supports directed and weighted graphs  

- ⚡ **Algorithm Visualization**
  - Step-by-step execution of algorithms  
  - Real-time updates on nodes and edges  
  - Visual feedback for traversal and shortest paths  

- 📂 **Code-to-Graph Conversion (AI Powered)**
  - Upload `.cpp` files  
  - Extract graph structure using Gemini API  
  - Automatically detects:
    - Directed vs Undirected  
    - Weighted vs Unweighted  

- 🔗 **C++ Engine Integration**
  - High-performance execution using compiled C++ backend  
  - Node.js communicates via child processes  

- 🌐 **Cross-Device Access**
  - Works on mobile, tablet, and desktop  

---

## Tech Stack

**Frontend**
- HTML, CSS, JavaScript  
- Vis.js (graph visualization)

**Backend**
- Node.js (Express)  
- Multer (file upload handling)  
- Child Process API (C++ execution)

**Core Logic**
- C++ (Graph algorithms engine)

**API Integration**
- Gemini API (LLM-based graph extraction)

---

## Architecture

```
Frontend (UI)
   ↓
Node.js Server (API Layer)
   ↓
C++ Engine (Algorithm Execution)
   ↓
Response → Visualization
```

---

## How It Works

1. User creates graph manually OR uploads a `.cpp` file  
2. If uploaded:
   - Gemini API extracts graph structure  
3. Data is sent to backend  
4. Backend:
   - Converts graph into required input format  
   - Sends it to C++ engine  
5. C++ returns step-by-step output  
6. Frontend animates the execution  

---

## Local Setup

### 1. Clone repository
```
git clone <your-repo-url>
cd cp-project
```

### 2. Install dependencies
```
npm install
```

### 3. Compile C++ engine
```
g++ backend/main.cpp -o backend/engine
```

### 4. Add environment variable

Create a `.env` file:
```
GEMINI_API_KEY=your_api_key_here
```

### 5. Run server
```
node server.js
```

### 6. Open in browser
```
http://localhost:3001
```
---

## Deployment

The application is deployed using **Render**, enabling:

- Backend hosting with Node.js  
- Execution of compiled C++ binaries  
- Secure environment variable handling  
- Access from any device  

---

## Future Improvements

- Add more algorithms (MST, Floyd-Warshall, etc.)  
- Improve animation smoothness  
- Add database support for saving graphs  
- Add authentication system  
- Export graphs as images  

---

## Key Learnings

- Integration of **C++ with Node.js backend**  
- Handling **child processes and inter-process communication**  
- Using **LLMs (Gemini API)** for structured data extraction  
- Building and deploying a **full-stack application**  

---

## Author

**Swasti**  
B.Tech CSE (2nd Year)

---

## Contribution

Feel free to fork this repository and contribute!