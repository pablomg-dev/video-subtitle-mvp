# Video Subtitle MVP

Automatic video subtitler powered by Groq Whisper AI.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![FFmpeg.wasm](https://img.shields.io/badge/FFmpeg.wasm-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Whisper_large--v3-ED4C33?style=for-the-badge)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Online-22c55e?style=for-the-badge)](https://video-subtitle-mvp.vercel.app)

## Features

- Upload videos (MP4, WebM, MOV — max 50MB, 5 minutes).
- Automatic transcription using the Groq Whisper API.
- Real-time subtitle preview on video.
- Edit subtitle text and timestamps individually.
- Visual timeline displaying all subtitles.
- Export subtitles as an SRT file.

## Tech Stack

- Next.js 14 + React 18 + TypeScript.
- Tailwind CSS 3.
- Groq API (Whisper large-v3) for transcription.
- FFmpeg.wasm for audio extraction.
- Vercel for deployment.

## Setup

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file and add your API key:

   ```env
   GROQ_API_KEY=your_key_here
   ```

4. Get a free API key at [Groq Console](https://console.groq.com).
5. Start the development server:

   ```bash
   npm run dev
   ```

## Limits (Free Tier)

- **Groq:** 7,200 seconds of audio per day.
- **Maximum video size:** 50MB.
- **Maximum video duration:** 5 minutes.
