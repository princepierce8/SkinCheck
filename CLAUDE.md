@AGENTS.md

# SkinCheck — Project Context

## What This Is
A web and mobile app that checks skincare ingredient 
conflicts before purchase. User builds a shelf of products 
they own. Before buying something new they paste a link 
or scan a barcode — AI returns a green/yellow/red verdict 
with plain-English explanation and safe alternatives.

## Stack
- Next.js App Router (frontend + backend)
- PostgreSQL + Prisma (database)
- Clerk (auth — NOT Firebase)
- Tailwind CSS + shadcn/ui (styling)
- Zustand (state management)
- Claude Sonnet 4.6 API (AI conflict checker)
- Stripe (web payments)
- RevenueCat (mobile payments later)
- Vercel (hosting)
- React Native + Expo (mobile — later)

## Project Rules
- Never use Firebase — we use Clerk
- Never write raw SQL — always use Prisma
- All AI calls go through /app/api/ai/ routes only
- All API routes must be protected with Clerk middleware
- No magic numbers — use constants files
- Every function needs a comment explaining what and why
- Think about security on every route — auth check first
- Explain before generating — never dump code without context

## Current Phase
Phase 1 — Web MVP
Building: shelf builder + ingredient conflict checker

## Decisions Made
- Clerk over Firebase: better Next.js App Router support
- Zustand over Redux: simpler, right size for this project
- Claude API over GPT: better structured outputs for 
  health-adjacent content
- Open Beauty Facts + INCIDecoder for ingredient data
- AI reads product URLs as fallback when product 
  not in database