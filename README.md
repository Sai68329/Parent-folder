Project Name : Competitive Intelligence Tracker

🔗 Live Demo: https://frontend-eta-snowy-37.vercel.app/

📌 What This Project Does (Simple Explanation)
The Competitive Intelligence Tracker is a web application that helps businesses automatically monitor competitor websites and detect meaningful changes.
Instead of manually checking competitor pricing pages, feature updates, or announcements, this system:
Tracks competitor URLs
Detects changes over time
Uses AI to summarize updates
Calculates an "Impact Score"
Suggests recommended actions based on change severity
It converts raw website content into clear, structured business insights.

💡 Why This Is Useful
For business teams, founders, product managers, and marketers:
Monitor competitor pricing updates
Detect new features early
Track messaging and positioning changes
Understand whether a change is minor or strategic
Reduce manual research time
The tool acts like an automated competitive intelligence assistant.

⚙️ How It Works (Technical Overview)
This is a full-stack application built with:
Frontend: React + TailwindCSS
Backend: Node.js + Express
Database: MongoDB
LLM Integration: OpenRouter (Llama 3 8B Instruct)

System Flow:
User adds a competitor with specific URLs (pricing/docs/etc.)
Backend scrapes and stores page content
A hash comparison detects changes from previous versions

If changes exist:
AI generates a structured summary
An impact score is calculated
History is stored and viewable per competitor
A status page verifies:
Backend health
Database connection
LLM connection

🔎 Key Features

✅ Add and manage competitors
✅ Manual “Check Now” scanning
✅ Change history tracking
✅ AI-generated summaries
✅ Impact score calculation
✅ Smart action recommendations
✅ Backend / Database / LLM health monitoring
✅ Production deployment on Render

🧠 LLM Integration
The project integrates OpenRouter using:
meta-llama/llama-3-8b-instruct

The AI model is used to:
Extract structured business insights
Summarize changes clearly
Improve readability for non-technical users
Environment variables are securely managed and not exposed in the repository.

🚀 Deployment
Backend deployed on Render
Frontend deployed on Vercel
Environment variables configured securely
Live production-ready system

🎯 Target Use Case
This system is designed for:
Startup founders
Product managers
Competitive strategy teams
Market research analysts
It demonstrates real-world integration of:
Web scraping
Change detection
AI summarization
RESTful API architecture
Production deployment

🏆 Project Highlights
Clean REST API structure
Secure environment variable handling
LLM health-check endpoint
Impact-based recommendation logic

Production-ready full-stack architecture
