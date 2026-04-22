# 🤖 Java AI Agent using Google ADK

## 🚀 Overview

This project demonstrates the development of an **AI-powered agent in Java** using the **Google Agent Development Kit (ADK)**.
The agent interacts with **Gemini models** and supports **function calling**, enabling it to execute predefined tools (like fetching current time).

---

## ✨ Features

* 🔹 Built using **Java 17 + Maven**
* 🔹 Integration with **Google ADK**
* 🔹 Uses **Gemini AI models**
* 🔹 Demonstrates **Function Calling**
* 🔹 CLI-based interaction
* 🔹 Modular and extensible design

---

## 🏗️ Project Structure

```
my_agent/
│── src/main/java/com/example/agent/
│   ├── HelloTimeAgent.java       # Main AI Agent
│   ├── AgentCliRunner.java       # CLI Runner
│── pom.xml                       # Maven configuration
│── env.bat                       # API Key setup (Windows)
```

---

## ⚙️ Tech Stack

* **Java 17**
* **Maven**
* **Google ADK (Agent Development Kit)**
* **Gemini API**

---

## 🔑 Setup Instructions

### 1. Clone Repository

```
git clone https://github.com/your-username/java-ai-agent-adk.git
cd java-ai-agent-adk
```

---

### 2. Set API Key

#### Windows:

Create `env.bat`:

```
set GOOGLE_API_KEY=your_api_key_here
```

Run:

```
env.bat
```

---

### 3. Run the Project

```
mvn clean compile exec:java -Dexec.mainClass="com.example.agent.AgentCliRunner"
```

---

## ▶️ Usage

```
You > What is time in Delhi?
Agent > The time is 10:30 AM
```

---

## ⚠️ Notes

* Ensure **billing is enabled** for Gemini API
* Use supported models like:

  * `gemini-2.0-flash`
* `.env` file is not supported in Windows CMD (use `env.bat`)

---

## 📌 Key Learnings

* Building AI agents using Java
* Integrating LLM APIs (Gemini)
* Function calling with tools
* Handling API errors (quota, model issues)
* Maven project setup & dependency management

---

## 🚀 Future Enhancements

* 🌐 Convert to **Spring Boot REST API**
* 🗄️ Add database integration
* 🤖 Multi-agent architecture
* 📊 Real-time APIs instead of mock data
* 🎯 Integration with frontend (React)

---

## 👩‍💻 Author

**Diksha Mandal**

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
