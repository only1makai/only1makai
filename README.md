# Hi, I'm Makai

I'm a Technology and Information Management student at UC Santa Cruz (class of 2028). I find the slow, manual part of how a team works, then build the system that takes it over.

Right now I'm:

- Building the guest and event system for **dear, ROME**, a private events company, as a freelancer
- Co-leading the wearables project at **hack.dev**, UCSC's AI hackathon group, as an intern
- Running campus sales for **Fresh Prints**, with a pipeline dashboard I built myself
- Director of External Affairs for **UCSC Slug Fund**, and an Adobe Student Ambassador

## Client work

### dear, ROME: guest CRM and event operations
*AI & Operations, freelance, November 2026 to present*

dear, ROME hosts small, curated gatherings, and its guest history was spread across years of spreadsheets, sign-up forms and payment apps. I work directly with the founder to turn that into one system she can run herself.

- **One guest list.** Pulled years of separate records into a single CRM, merged 100+ duplicate records, and kept every original so nothing was lost. Matches I couldn't prove went to the founder to decide.
- **An AI agent for guest messages.** Texts and voicemails to the event line get sorted into the guest list on a schedule. It never marks someone paid because a text says so, and it flags anything unclear.
- **A live guest book.** A dashboard for phone and laptop that reads the guest list directly, with guests, events, payments and open questions in one place.
- **RSVP and payment tracking.** Built the intake and payment matching for the December dinner, checked against real receipts.
- **In progress now:** one intake flow that works for every event, a phone questionnaire for guests, and a matching set of editorial-style emails.

The code and data are private because they hold real guests' information.

## What I've built

### MakaiOS
The set of AI agents I run my own work on, every day. They pull from email, CRM and social inboxes on a schedule, keep 6+ dashboards current, and post me a daily summary.
- Rules in code for what each agent can read, write and open, backed by 150+ automated tests
- No email goes out until I approve it
- Claude Code, Node.js, MCP (private)

### [ScribeLocal](https://github.com/only1makai/scribelocal)
A call recorder that keeps your audio on your own machine. It records both sides, transcribes locally, and sends only the text to Claude, which writes up objections, budget and next steps. I started it after taking real sales calls.
- Python, faster-whisper, Claude API
- Under half a cent per summary on a real recording, with 200+ automated tests

### [Mirror](https://github.com/only1makai/Mirror) (in progress)
A photo-tracking app for skin and grooming. An outline of your last photo lines up each new one, so you can compare any two sessions fairly.
- No attractiveness score, left out at the database level
- Claude suggests labels from your photos, and nothing saves until you review it
- Next.js, Supabase, Claude API | [Try it](https://mirror-tau-two.vercel.app)

### [Campus Sandbox](https://github.com/only1makai/campus-sandbox) (in progress, not launched)
A marketplace for verified UCSC students, built around one question: how do you know who you're buying from?
- Every write goes through server-side functions under row-level security
- Caps on review boosts, after I found friends could trade reviews to stay on top
- Next.js, TypeScript, Supabase, Vercel

### CourseBridge AI (contributor)
Traced empty transfer plans to one mislabeled data source across 114,499 college and major combinations, then fixed it in two layers. The full test suite passes (34/34).

## Skills

- **Systems and data:** CRM design, dashboards, data cleanup, SQL (Postgres), Supabase, Excel
- **Building:** Python, TypeScript, Next.js, React, Node.js, REST APIs, Git
- **AI:** Claude API, Claude Code agents and scheduled tasks, checking AI output against the source
- **Business:** client discovery, sales pipeline, lead scoring, outreach, content and design

## Get in touch

- Email: lamadrid.makai@gmail.com
- LinkedIn: [linkedin.com/in/makai-l](https://linkedin.com/in/makai-l/)
