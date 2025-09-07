# FeedRise - Development Requirements

You are an expert full-stack engineer. I want you to build me the core structure of a small web app named **FeedRise** with a clean architecture and well-commented code.

## Project Setup

I already created an empty Next.js 15 app with the App Router. **Do not re-initialize or reinstall Next.js.** Only write the code and structure that plugs into my fresh app.

## App Description

This is a **news-to-social-post generator** for a single user.

### Core Idea:

- **n8n** handles fetching the news automatically every 24 hours
- **n8n** will push the fetched news into my app via an API route (`/api/articles`)
- The API validates incoming data and stores it in **PostgreSQL** using **Prisma**
- The dashboard lists articles (title + short description + date)

### User Actions:

- **Select** an article → later generate a post from it
- **Ignore/Delete** articles they don't want

### Important Notes:

- For now, **skip AI post generation & posting to LinkedIn/X** (we'll add later)
- **Single user only** → configured via `.env` (e.g., `ADMIN_EMAIL`, `ADMIN_PASSWORD`)
- Auth can be simple: a basic login form that checks against `.env` values

## Features to Implement Now

### Database (PostgreSQL via Prisma)

- Use a hosted DB (**Supabase** or **Neon**)
- **Tables:**
  - `Article`: `id`, `title`, `description`, `url`, `publishedAt`, `status` (new, ignored, selected)
- Add seed/example migration

### API Route for n8n Integration

- Create `/api/articles` route
- Accept **POST** requests from n8n with article JSON (`title`, `description`, `url`, `publishedAt`)
- Validate data and insert into DB with Prisma
- Return success/error JSON

### Authentication

- Simple login page → compare input credentials with `.env` values
- Protect dashboard routes

### Dashboard (Next.js frontend)

- List articles from DB (title + description + date + status)
- **Actions:** Select, Ignore, Delete
- Store action result in DB

### Dockerized n8n (self-hosted locally)

- Provide `Dockerfile` and `docker-compose.yml` to run n8n locally
- n8n should connect to hosted DB (Supabase/Neon) or send news via HTTP POST → `/api/articles`

### PowerShell Script

- Create a `.ps1` script to start the entire stack (DB + Next.js + n8n)

## Tech Stack

- **Next.js 15** (App Router)
- **TypeScript**
- **Tailwind CSS with shadcn/ui** (When you will install new shadcn components, use their supported commands: example: `npx shadcn@latest add button`)
- **PostgreSQL** (hosted: Supabase or Neon)
- **Prisma ORM**
- **n8n** (Dockerized)

## File Structure Expected Output

```
src/
  app/
    api/
      articles/
        route.ts
    auth/
      login/
        page.tsx
    dashboard/
      page.tsx
    layout.tsx
    page.tsx (landing/home)
  components/
    ui/ (reusable UI components)
    auth/ (auth-related components)
    dashboard/ (dashboard-specific components)
    common/ (common components)
    etc.. (other components)
  lib/
    auth.ts
    db.ts
    utils.ts
  types/
    index.ts
prisma/
  schema.prisma
docker/
  docker-compose.yml
  n8n/
    Dockerfile
scripts/
  start-dev.ps1
.env.example
README.md
```

## Key Points

- Clean, production-ready code with **TypeScript**
- Well-commented and organized
- Responsive design with **Tailwind CSS + shadcn/ui** (When you will install new shadcn components, use their supported commands: example: `npx shadcn@latest add button`)
- Error handling and validation
- Security best practices (env vars, input validation)
- Database migrations and seeding
- Clear setup instructions in **README.md**

## What NOT to Include

- Don't create AI post generation features yet
- Don't implement LinkedIn/X posting yet
- Don't add user registration (single user only)
- Don't overcomplicate auth (simple `.env` check is fine)

## Deliverables

- All the code files mentioned above
- **README.md** should be descriptive about the app and with setup instructions
- **.env.example** with required variables
- Database schema and seed data
- Docker setup for n8n
- PowerShell script to start everything

---

**Please start by creating the file structure and then implement each component systematically. Focus on clean, maintainable code that I can easily extend later.**
