# ORBEE - AI Bookmark Assistant

## Project Overview

ORBEE is a floating AI-powered bookmark management application featuring:
- **Floating Draggable Orb** - Glass-morphism UI with smooth animations
- **Multi-AI Support** - ChatGPT (GPT-5) and Grok via OpenRouter
- **Bookmark Manager** - Add, organize, and manage bookmarks with AI-generated tags
- **YouTube PiP** - Floating picture-in-picture video player
- **Real-time AI Responses** - Stream AI responses from multiple models
- **Dark Mode** - Full theme support with localStorage persistence

## Tech Stack

**Frontend:**
- React 19 with Vite
- TypeScript
- Tailwind CSS + Shadcn/ui components
- Framer Motion for animations
- TanStack Query for server state management
- Wouter for routing

**Backend:**
- Express.js
- PostgreSQL (Neon)
- Drizzle ORM with Zod validation
- OpenAI SDK for GPT-5
- OpenRouter SDK for Grok

## Setup & Environment

### Required Secrets (Set in Replit Secrets Panel)

1. **OPENAI_API_KEY** - Get from https://platform.openai.com/api-keys
   - Select "Workspace secret" or add as project secret
   - Used for GPT-5 model access
   - Backend-side (server-side) usage

2. **OPENROUTER_API_KEY** - Get from https://openrouter.ai/keys
   - Free signup available (no credit card required, $1-10 free credits)
   - Used for Grok and other multi-model support
   - Backend-side (server-side) usage

### How to Configure Secrets

1. In Replit sidebar, click the **Lock icon** (Secrets)
2. Click "New Secret"
3. Add `OPENAI_API_KEY` and `OPENROUTER_API_KEY` with your actual keys
4. **Important**: Click "..." next to each secret → "Make Account Secret" (optional but recommended for deployments)
5. Restart the Repl (Stop → Run) to ensure env vars load

### Database Setup

- PostgreSQL database created automatically via Replit
- Drizzle ORM handles migrations
- Run `npm run db:push` to sync schema to database

## File Structure

```
client/src/
  ├── components/
  │   ├── FloatingOrb.tsx          # Main floating orb UI
  │   ├── AIResponsePanel.tsx      # AI chat interface
  │   ├── BookmarkManager.tsx      # Bookmark CRUD
  │   ├── YouTubePiP.tsx           # Video player
  │   ├── ThemeProvider.tsx        # Dark mode theme
  │   └── ui/                      # Shadcn components
  ├── pages/
  │   ├── Home.tsx                 # Main page
  │   └── not-found.tsx            # 404
  ├── lib/
  │   ├── queryClient.ts           # TanStack Query setup
  │   └── utils.ts                 # Utilities
  └── App.tsx                      # Root component

server/
  ├── routes.ts                    # API endpoints
  ├── storage.ts                   # Database layer (Drizzle)
  ├── ai.ts                        # AI model integrations
  └── app.ts                       # Express setup

shared/
  └── schema.ts                    # Data schemas & types
```

## API Endpoints

### Bookmarks
- `GET /api/bookmarks` - List all bookmarks
- `POST /api/bookmarks` - Create bookmark
- `DELETE /api/bookmarks/:id` - Delete bookmark

### AI Chat
- `GET /api/ai/conversations` - List all conversations
- `POST /api/ai/chat` - Send message to AI
  - Body: `{ message: string, model: "gpt-5" | "grok" }`
  - Returns: `{ id, model, userMessage, aiResponse, createdAt }`

## Running Locally

```bash
# Install dependencies
npm install

# Start dev server (Express + Vite)
npm run dev

# Push database schema
npm run db:push

# Type check
npm run type-check

# Build for production
npm run build
```

## Troubleshooting

### AI Responses Not Working (401/Auth Errors)

1. **Verify secrets are set:**
   ```bash
   # In Replit console, check if vars are loaded:
   echo $OPENAI_API_KEY
   echo $OPENROUTER_API_KEY
   ```

2. **Check backend logs:**
   - Open Replit output pane
   - Look for "OpenAI API Error" or "Grok API Error"
   - Full error message will help diagnose

3. **Restart workflow:**
   - Stop the "Start application" workflow
   - Wait 2 seconds
   - Run it again (forces env reload)

4. **Regenerate API keys:**
   - OpenAI: https://platform.openai.com/api-keys
   - OpenRouter: https://openrouter.ai/keys
   - Copy fresh key, update secret, restart

### Database Not Syncing

- Run: `npm run db:push --force`
- Check DATABASE_URL is set in secrets
- Verify Neon connection via Replit dashboard

### Frontend Showing Blank/Not Loading

- Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
- Check browser console (F12) for errors
- Verify Vite server is running in output pane

## Design System

The application follows the ORBEE Design Guidelines:

- **Color Scheme**: Light/dark mode with semantic colors
- **Typography**: Inter (body), Space Grotesk (display)
- **Spacing**: 2px, 4px, 6px, 8px, 12px, 16px scale
- **Components**: All from Shadcn/ui for consistency
- **Animations**: Framer Motion with subtle ease-in-out
- **Glass Morphism**: Backdrop blur effects on floating elements

See `design_guidelines.md` for detailed design specifications.

## Features Roadmap

### Phase 1 (Complete)
- ✅ Floating orb UI with draggable interface
- ✅ AI response panel with multi-model support
- ✅ Bookmark manager with CRUD
- ✅ YouTube PiP player
- ✅ Dark mode toggle
- ✅ Real-time AI chat

### Phase 2 (Future)
- 🔲 Supabase integration for cross-device sync
- 🔲 Collaborative bookmark sharing
- 🔲 Browser extension for tab capture
- 🔲 Advanced AI prompt templates
- 🔲 Voice-to-text for hands-free queries

## Contributing

When adding features:
1. Follow existing component patterns
2. Add `data-testid` attributes to interactive elements
3. Ensure dark mode compatibility
4. Test with both AI models
5. Update this README

## License

Private project - ORBEE Headquarters
