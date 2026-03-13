# ProofOfSkill

A lightweight, scalable proof-of-skill platform where users complete short task challenges and publish verifiable work as skill proofs.

## Tech Stack

- **Frontend**: Next.js 14 (App Router), React, TypeScript, Tailwind CSS
- **Backend**: Next.js API routes (serverless)
- **Database**: PostgreSQL via Supabase
- **Authentication**: Supabase Auth (email/password)
- **Storage**: Supabase Storage (or external links)
- **Deployment**: Vercel (free tier)

## Features

- User authentication (signup/login)
- Profile creation with avatar, headline, bio
- Browse challenges, filter by difficulty/tags
- Submit solutions (GitHub repo link or file upload)
- Public/private submissions
- Upvote and comment on submissions
- Admin moderation (flag, remove submissions, create challenges)

## Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/proof-of-skill.git
   cd proof-of-skill