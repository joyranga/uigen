# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Code Style

- Use comments sparingly. Only comment complex code.

## Commands

```bash
# Initial setup
npm install && npx prisma generate && npx prisma migrate dev

# Development (uses Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Tests
npx vitest              # run all tests
npx vitest run <file>   # run a single test file

# Database
npx prisma migrate dev  # apply migrations
npm run db:reset        # reset database (destructive)
```

The dev server requires the `node-compat.cjs` preload (already in the npm script) for Node 25+ Web Storage SSR compatibility.

## Architecture

UIGen is an AI-powered React component generator. Users describe components in chat; Claude generates code that runs live in-browser via a virtual file system — no files are written to disk.

### Core Data Flow

1. User sends a message via `ChatInterface`
2. `POST /api/chat` calls Claude with two tools: `str_replace_editor` and `file_manager`
3. Claude responds with tool calls that create/edit files in a `VirtualFileSystem`
4. The updated VFS is serialized and passed to `PreviewFrame`
5. `PreviewFrame` uses Babel (JSX transformer) to compile the code and runs it in an iframe using blob URLs + import maps

### Key Abstractions

**VirtualFileSystem** (`src/lib/file-system.ts`): In-memory Map-based file tree. Serializes to/from JSON for Prisma storage. Never touches disk.

**Provider** (`src/lib/provider.ts`): `getLanguageModel()` returns either `anthropic("claude-haiku-4-5")` or a `MockLanguageModel` (static responses with fake delays) when `ANTHROPIC_API_KEY` is absent. Always restart the dev server after adding the key.

**AI Tools** (`src/lib/tools/`):
- `str_replace_editor` — create, view, str_replace, insert, undo_edit on virtual files
- `file_manager` — rename, delete virtual files

**JSX Transformer** (`src/lib/transform/jsx-transformer.ts`): Babel-based transform that compiles JSX in the browser for the live preview.

**Auth** (`src/lib/auth.ts`): JWT sessions stored in cookies. Authentication is optional — unauthenticated users can generate components but projects won't be persisted.

### Directory Structure

```
src/
  app/
    api/chat/route.ts       # Main AI endpoint (POST)
    [projectId]/page.tsx    # Project page
    main-content.tsx        # Root UI
  actions/                  # Server actions (auth, projects)
  components/
    chat/                   # ChatInterface, MessageList, MessageInput
    editor/                 # CodeEditor (Monaco), FileTree
    preview/                # PreviewFrame (iframe + blob URL rendering)
    auth/                   # SignInForm, SignUpForm
    ui/                     # Shadcn components
  lib/
    file-system.ts
    provider.ts
    auth.ts
    tools/
    transform/
    contexts/               # React contexts for chat and file system state
  generated/prisma/         # Auto-generated Prisma types (do not edit)
prisma/
  schema.prisma             # User + Project models (SQLite)
  dev.db                    # SQLite database file
```

### Database Schema

The schema is defined in `prisma/schema.prisma` — refer to it whenever you need to understand the structure of data stored in the database.

Two models: `User` (id, email, bcrypt password) and `Project` (userId FK, messages JSON, data JSON). Project `messages` stores the full AI conversation; `data` stores the serialized VirtualFileSystem.

### Tech Stack

- Next.js 15 App Router, React 19, TypeScript strict mode
- Tailwind CSS v4 (`@tailwindcss/postcss`)
- Prisma 6 + SQLite
- `@ai-sdk/anthropic` + Vercel AI SDK (`streamText`, tool calling, streaming)
- Monaco Editor for code display
- Vitest + React Testing Library for tests
