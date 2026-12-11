# Smile Keepers Dental Care

Website for a dental practice: home, treatments, smile gallery, journal, reviews, FAQs, patient information and a consultation request form.

Live: https://smile-keepers-dental-care.vercel.app

## Stack

React, TanStack Start and TanStack Router, TypeScript, Vite, Tailwind CSS, Radix UI.

## Install and run

```
npm install
npm run dev
```

Then open http://localhost:3000.

The consultation form reads its settings from `.env`: `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` for the rate limit, and `RESEND_API_KEY`, `CONSULTATION_FROM_EMAIL` and `CONSULTATION_TO_EMAIL` for sending the request by email.
