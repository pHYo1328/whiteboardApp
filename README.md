<div align="center">

# 🎨 whiteboardApp

**A real-time multiplayer whiteboard. Create a board, share the link, draw together.**

[![Live demo](https://img.shields.io/badge/▶_Live_demo-whiteboard--app--rosy.vercel.app-2CB67D?style=for-the-badge)](https://whiteboard-app-rosy.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js_14-000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![tldraw](https://img.shields.io/badge/tldraw-1d1d1d)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC-2596BE?logo=trpc&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![CockroachDB](https://img.shields.io/badge/CockroachDB-6933FF?logo=cockroachlabs&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)

<!-- Add a screenshot or GIF here: drag an image into a GitHub issue, copy the link, paste it below -->
<!-- ![demo](https://user-images.githubusercontent.com/.../demo.gif) -->

</div>

---

## ✨ Features

- 🖌️ **Infinite canvas** powered by [tldraw](https://tldraw.dev): shapes, arrows, text, freehand
- ⚡ **Live collaboration**: every stroke syncs to everyone in the room over Socket.IO
- 🔗 **Rooms by URL**: each board lives at `/<id>`, so sharing is just sending a link
- 🔐 **Sign in** with Discord, Google or GitHub (NextAuth.js)
- 💾 **Saved boards**: whiteboards and snapshots stored with Prisma + CockroachDB
- 🗂️ **Dashboard** to create, join and delete your boards

## 🏗️ How it works

```
 Browser A ─┐                        ┌─ Next.js app (Vercel)
            ├─► Socket.IO server ◄───┤   • tRPC API: create / list / delete boards
 Browser B ─┘   (socketIoServer/)    │   • NextAuth: Discord / Google / GitHub
                broadcasts tldraw    └─► Prisma ─► CockroachDB
                store changes per room
```

## 🚀 Run it locally

```bash
git clone https://github.com/pHYo1328/whiteboardApp.git
cd whiteboardApp
npm install
cp .env.example .env      # fill in DATABASE_URL, NEXTAUTH_SECRET, OAuth keys, NEXT_PUBLIC_SOCKET_URL
npm run db:push
npm run dev               # http://localhost:3000
```

In a second terminal, start the sync server:

```bash
cd socketIoServer
npm install
npm run dev
```

## 📁 Project structure

```
src/app/            Next.js App Router pages + components (TLDrawComponent, dashboard)
src/app/hook/       useStore: wires the tldraw store to Socket.IO
src/server/         tRPC routers, NextAuth config, Prisma client
socketIoServer/     standalone Express + Socket.IO relay
prisma/             database schema
```

---

<div align="center">Made by <a href="https://github.com/pHYo1328">pHYo</a> · ⭐ Star it if you like it!</div>
