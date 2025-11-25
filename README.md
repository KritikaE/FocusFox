# FocusFox
🦊 FocusFox — Adaptive Study Plan Agent

Study Smart. Adapt Faster.

📘 Overview

FocusFox is an adaptive study-planning agent that creates personalized schedules, tracks progress, detects weak areas, adjusts next-day plans, and explains changes using Gemini. It works like a supportive study coach, helping students stay consistent and organized.

🎯 Key Features

Personalized Plan: Allocates daily study time based on exam dates, difficulty, and availability.

Adaptive Updates: Rebuilds tomorrow’s plan using today’s progress and risk levels.

Memory: Stores completion logs to make smarter decisions.

Risk Detection: Flags subjects needing extra focus.

LLM Explanations: Uses Gemini to rewrite instructions and adaptation reasons in friendly language.

Observability: Tracks completion rates, subject risk, and adaptation logs.

🏗️ Architecture
Inputs → Initial Plan → Progress → Risk Scoring → Adapted Plan → LLM Explanation

🚀 Notebook Demo

The Kaggle notebook shows:

Initial plan generation

Progress simulation

Risk scoring

Adaptation

LLM explanations (skipped without API key)

Metrics + summary

Notebook Link:
https://www.kaggle.com/code/kritikae/focusfox

🔐 API Handling

Gemini key is loaded through Kaggle Secrets only.
No keys are stored in the notebook or repo.
If no key is found, LLM cells are skipped safely.

🔮 Future Work

Per-topic planning

Quiz-based mastery

Calendar sync

RL-based adaptation

Chatbot UI
