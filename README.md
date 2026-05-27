# NexusAI - AI Chat with Spotify Integration

## Overview
NexusAI is a Gemini-like AI chat application with integrated Spotify music search capabilities. Users can have intelligent conversations with an AI assistant powered by Google's Gemini model and search for music, albums, artists, and podcasts from Spotify.

## Features
- AI Chat powered by Gemini (via Replit AI Integrations - no API key required)
- Spotify search for tracks, albums, artists, and podcasts
- User authentication via Replit Auth
- Dark/light theme support
- Streaming AI responses

## Architecture
- **Frontend**: React with TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend**: Express.js with TypeScript
- **Database**: PostgreSQL (Neon-backed via Replit)
- **AI**: Google Gemini via Replit AI Integrations
- **Auth**: Replit Auth (OpenID Connect)

## Project Structure
```
client/src/
  components/      # UI components
  pages/           # Page components (chat, spotify, landing)
  hooks/           # Custom hooks (use-auth, use-toast)
  lib/             # Utility functions

server/
  routes.ts        # API routes
  storage.ts       # Database operations
  spotify.ts       # Spotify API client
  db.ts            # Database connection
  replit_integrations/
    auth/          # Replit Auth integration
    chat/          # Gemini chat integration
    image/         # Gemini image generation

shared/
  schema.ts        # Database schema and types
  routes.ts        # API contract definitions
  models/          # Data models
```

## Required Environment Variables
### Automatically Set
- `DATABASE_URL` - PostgreSQL connection string
- `SESSION_SECRET` - Session encryption key
- `AI_INTEGRATIONS_GEMINI_API_KEY` - Gemini API key (via Replit)
- `AI_INTEGRATIONS_GEMINI_BASE_URL` - Gemini API URL (via Replit)

### Required from User
- `SPOTIFY_CLIENT_ID` - Spotify Developer App Client ID
- `SPOTIFY_CLIENT_SECRET` - Spotify Developer App Client Secret

To get Spotify credentials:
1. Go to https://developer.spotify.com/dashboard
2. Create a new app
3. Copy the Client ID and Client Secret

## Recent Changes
- Initial implementation of AI chat and Spotify search (Jan 2026)

## User Preferences
- Dark theme preferred
- Gemini-like clean UI aesthetic
