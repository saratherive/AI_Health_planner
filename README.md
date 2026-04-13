🏋️‍♂️ AI Health & Fitness Planner

An intelligent AI-powered health and fitness planning system that generates personalized diet and workout plans based on your profile — and even lets you ask questions about your plan!

🚀 Features
🧠 AI-Powered Recommendations (Gemini LLM)
🥗 Personalized Dietary Plans
💪 Customized Fitness Routines
❓ Interactive Q&A Assistant
⚡ Built with LangGraph multi-agent workflow
🎯 Tailored plans based on:
Age, Height, Weight
Activity Level
Dietary Preferences
Fitness Goals
🏗️ Architecture

This project uses a multi-agent system powered by LangGraph:

User Input
   ↓
[ Dietary Agent ] → Generates meal plan
   ↓
[ Fitness Agent ] → Generates workout plan
   ↓
        Output
   ↓
[ Q&A Agent ] → Answers user queries


🛠️ Tech Stack
Frontend: Streamlit
LLM: Google Gemini (via langchain-google-genai)
Orchestration: LangGraph
Backend Logic: Python
Frameworks:
LangChain
Streamlit
