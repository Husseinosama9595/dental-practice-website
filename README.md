# Smile Keepers Dental Care

A dental practice website: home, treatments, smile gallery, journal, reviews, FAQs, patient information and a consultation request form.

Live: https://smile-keepers-dental-care.vercel.app

## What is in it

- Page routes generated from content files, so treatments, team members, gallery items and journal posts are added as data rather than new pages
- Consultation form handled by a TanStack Start server function: server-side field validation, a hashed-IP identifier and a sliding-window rate limit of five requests per 15 minutes through Upstash Redis
- SEO head builder with canonical URLs, Open Graph tags and a `noindex` default for pages that are not ready to be indexed
- Component library on Radix primitives with Tailwind CSS, plus a Vitest test for the canonical URL helper

## Stack

React, TanStack Start and TanStack Router, TypeScript, Vite, Tailwind CSS, Radix UI, Vitest. Deployed on Vercel.

## Running it
