# Multi-Agent Travel Concierge

An AI-powered multi-agent travel planning platform built with LangGraph, Flask, Express, PostgreSQL, and React.

## Features

- **Master Orchestrator**: Coordinates specialized travel agents across 4 phases.
- **Transport Agents**: Flight and train search with fallback support.
- **Stay & Info Agents**: Hotel recommendations, weather forecasts, and local travel news.
- **Experience Agents**: Restaurant and sightseeing discovery.
- **Itinerary Agent**: Synthesizes a complete day-by-day travel dossier.
- **Guest Mode & Auth**: Supports both OTP-based account auth and instant Guest Mode.

## Tech Stack

- **Frontend**: React + Vite (`frontend/`)
- **Auth & Gateway**: Express.js (`express-auth/`)
- **AI Backend**: Python + Flask + LangGraph (`server.py`, `agents/`, `travel_mcp/`)
- **Database**: PostgreSQL (`docker-compose.yml`)
