# English Learning App with AI Feedback

A React web application that helps A2–B1 English students practise answering questions in English. The student writes an answer, and the app sends it to Google's Gemini AI through a REST API call. The AI checks whether the answer means the right thing, ignoring small grammar mistakes, and returns simple, encouraging feedback: a short explanation in Swedish and a corrected example answer in English.

## What it does

- Presents English practice questions for A2–B1 learners
- Sends the student's answer to the Gemini 2.5 Flash model via REST API (`fetch`, POST, JSON)
- The AI acts as an English teacher: it judges meaning, not perfect grammar
- Feedback format: Correct yes/no, explanation in Swedish, correction in English
- Handles API errors gracefully with user-friendly messages

## Tech stack

- React 19 with React Router
- Vite
- JavaScript (JSX), CSS
- Google Gemini API (`generativelanguage.googleapis.com`, model `gemini-2.5-flash`)
- Lucide React icons

## Project structure

src/
  components/   reusable UI components
  pages/        routed pages
  data/         questions and course data
  services/     geminiService.js – AI integration
  App.jsx       application entry

## How to run

1. Clone the repository
2. Install dependencies: `npm install`
3. Create a `.env` file with your Gemini API key: VITE_GEMINI_API_KEY=your_key_here
4. Start the dev server: `npm run dev`

## About

Built by Lova Juhlin as a personal project combining web development with AI integration. The goal was to give language students instant, kind feedback on meaning, the way a teacher would, instead of marking every small mistake wrong.
