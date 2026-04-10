# Secure Chat

A real-time, end-to-end encrypted chat app built with React, TypeScript, Vite, and Supabase.

Users join a room using a `Room ID + Password`. The password is never stored directly. Messages are encrypted in the browser before being sent to Supabase.

---

## Features

- End-to-end encryption (client-side)
- Password-protected temporary rooms
- Real-time messaging with Supabase Realtime
- Typing indicator and online presence
- Optimistic UI updates with retry for failed sends
- Message auto-expiry (24 hours)
- Room auto-expiry support (configurable in backend)
- Responsive UI with Tailwind CSS

---

## Tech Stack

- React 19 + TypeScript
- Vite
- Tailwind CSS
- Zustand
- Supabase (Postgres + Realtime)
- Web Crypto API (PBKDF2 + AES-GCM)

---

## How Encryption Works

1. A key is derived from the room password using **PBKDF2 (SHA-256, 200,000 iterations)**.
2. The app uses **AES-GCM (256-bit)** for message encryption/decryption.
3. A room verifier is encrypted to validate password correctness without storing raw password.
4. Message content is stored in Supabase only in encrypted format.
5. Decryption happens only on clients that have the correct room password.

---

## Prerequisites

- Node.js 18+
- npm
- Supabase project

---

## Local Setup

### 1) Clone repository

```bash
git clone https://github.com/<your-username>/secure-chat.git
cd secure-chat
```

### 2) Install dependencies

```bash
npm install
```

### 3) Configure environment variables

Create a `.env` file in the root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 4) Run development server

```bash
npm run dev
```

Visit:

```text
http://localhost:5173
```

## Available Scripts

- `npm run dev` - Start Vite dev server
- `npm run build` - Type-check and build production bundle
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Supabase Schema (Example)

```sql
create table if not exists public.private_rooms (
  room_id text primary key,
  salt text not null,
  verifier text not null,
  created_at timestamptz not null default now()
);

create table if not exists public.private_messages (
  id uuid primary key,
  room_id text not null references public.private_rooms(room_id) on delete cascade,
  sender_id text not null,
  content text not null,
  created_at timestamptz not null default now(),
  expires_at timestamptz not null
);

create index if not exists private_messages_room_id_idx
  on public.private_messages(room_id);

create index if not exists private_messages_expires_at_idx
  on public.private_messages(expires_at);
```

## Supabase Realtime Notes

Enable Realtime for `public.private_messages` so new messages stream instantly to connected clients.
