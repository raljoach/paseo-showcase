# Paseo — an agentic trip planner

**Live demo: https://paseo-web.onrender.com**

Say what trip you want in plain English and Paseo builds you a short, ranked, real trip — flight, stay, things to do, and local transport — with a working link and a plain reason for every pick. Like or reject an option and it gets closer to your taste next time.

## Try it

1. Open the live demo and sign up with your email.
2. Paseo runs on your own AI key: the welcome screen walks you through getting a free Gemini key from Google AI Studio (about two minutes, exact steps and links provided) and checks it before saving. A SerpApi key (free tier) unlocks live flight search.
3. Ask for a trip the way you'd say it: "Four nights in Medellín in January, quiet neighborhood, under $60 a night, near a gym."

**Please note:** Paseo is hosted on a free tier, so the service sleeps when idle. If the first screen seems stuck, give it up to a minute and refresh — it's waking up, not broken.

## What it does

- Takes a plain-English trip request and plans across flights, stays, activities, and ground transport in one pass
- Returns a short ranked list, never a wall of options — every pick carries its reason
- Searches real inventory: flights through Google Flights (via SerpApi), walking times through Google Routes
- Learns from you: likes and rejections are stored as memories and retrieved on the next trip, so the ranking reflects your taste, not an average traveler's
- Multi-user by design: every account keeps its own keys (stored encrypted), trips, and taste profile

## How it works

A FastAPI backend runs the agent: it interprets the request, calls the search tools for each leg of the trip, assembles candidates, and ranks them against your stored preferences. Taste memory lives in Postgres with pgvector similarity retrieval. The front end is a React/TypeScript single-page app; auth and data are on Supabase; the whole thing deploys to Render from one repo.

## Stack

Python · FastAPI · React · TypeScript · Supabase (Postgres + pgvector) · SQLAlchemy/Alembic · Gemini · SerpApi · Google Routes · Render

## Why I built it

I travel the way Paseo plans for: moving between cities, comparing the same flights and rentals on five sites before every move, losing hours to it. Paseo is the planner I wanted — one that remembers what I actually like. It's also where my current agent work lives: tool orchestration, preference memory, ranking with reasons, and the eval thinking that goes with them.

## Status

Personal project, in active development, built and run by me end to end. The source repo is private while it's under development — I'm glad to walk through the code and the design decisions in conversation.

— Ralph Joachim, staff software engineer (20+ years: Lockheed Martin, Microsoft, DocuSign, Accord). GitHub: github.com/raljoach · LinkedIn: linkedin.com/in/raljoach
