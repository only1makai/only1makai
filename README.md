# Hi, I'm Makai

I'm a Technology and Information Management student at UC Santa Cruz (class of 2028). I build full-stack products on my own, and I do the marketing and design work around them too: outreach, social content, and event promotion.

Right now I'm Director of External Affairs for UCSC Slug Fund, campus manager for Fresh Prints, and an Adobe Student Ambassador.

## What I've built

### Campus Sandbox
A marketplace for verified UCSC students to buy and sell with each other. I built it solo, from the database to the design to the custom domain and email.
- Next.js, TypeScript, Supabase (Postgres, Auth, Row-Level Security), Vercel
- Live at [campussandbox.club](https://campussandbox.club)

### Mirror
A photo-tracking app for skin and grooming progress. An overlay of your previous photo keeps every new capture lined up, and you can compare any two sessions side by side.
- Deliberately has no attractiveness scoring, and the database is set up so it can't be added by accident.
- A Claude vision feature suggests labels from your photos, but nothing is saved until you review and confirm it. Each saved field records whether you edited the suggestion.
- Next.js, Supabase, Claude API
- [Live app](https://mirror-tau-two.vercel.app) | [Code](https://github.com/only1makai/Mirror)

### ScribeLocal
A meeting and call recorder that keeps your audio on your machine. It records both sides of a call, transcribes locally with faster-whisper, and sends only the text to Claude for a structured summary. I started it after taking real sales calls for Fresh Prints, so the sales-call template is built around objections, budget and timeline signals, commitments, and next steps.
- Python, faster-whisper, Claude API
- Runs on a regular CPU at under half a cent per call, covered by a 211-test suite

### CourseBridge AI (contributor)
Found and fixed a data bug that was producing empty transfer plans for students, traced across 114,499 college and major combinations. Added tests for the fix, and the full suite passes (34/34).

## Skills

- **Web and software:** Next.js, React, TypeScript, Python, SQL, Supabase, Git
- **Design and content:** Photoshop, Lightroom, Premiere, Canva, Instagram and TikTok content
- **Marketing and sales:** outreach, campaign planning, lead scoring

## Get in touch

- Email: lamadrid.makai@gmail.com
- LinkedIn: [linkedin.com/in/makai-l](https://linkedin.com/in/makai-l/)
- Instagram and TikTok: @only1makai
