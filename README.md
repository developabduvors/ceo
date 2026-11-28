# CEO AI — Company Platform

An interactive virtual tour of a company office. A scroll-driven video camera "walks" through the building and stops at each department — Finance, Marketing, HR and Warehouse — where visitors can open a detailed page with services, process and stats.

**Live demo:** https://ceo-ai-beige.vercel.app

## Features

- Video-based camera tour: each department is tied to an exact timestamp in the video
- SD / HD video sources with preloading for smooth playback
- Dynamic department pages (`/bolim/[slug]`)
- Reveal-on-scroll animations, responsive framing for narrow screens

## Tech stack

Next.js (App Router) · React · TypeScript · Tailwind CSS

## Getting started

```bash
git clone https://github.com/developabduvors/ceo.git
cd ceo
npm install
npm run dev        # http://localhost:3000
```

## Project structure

```
app/                 home page and department routes
components/tour/     tour player, camera and video preload hooks
lib/departments.ts   department content and video timestamps
public/media/        tour videos and posters
```
