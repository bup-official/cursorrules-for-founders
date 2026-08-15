# Glossary

Terms that come up constantly, in plain language. Not precise enough for an exam. Precise enough to keep building.

**Repository (repo)** — The folder holding your project and its full history of changes.

**Commit** — A save point with a note attached. You can return to any commit.

**Branch** — A parallel copy of your project where you can try something without touching the working version.

**Pull request (PR)** — A proposal to merge a branch back in, so changes can be reviewed first.

**Environment variable** — A setting kept outside your code, like a password or API key. Lives in `.env.local`, never gets committed.

**API** — A way for one program to ask another program for something.

**API key** — The password that proves your program is allowed to ask. Treat it like a password, because it is one.

**Endpoint** — One specific address an API answers at, like `/api/users`.

**Frontend** — What runs in the browser. What people see.

**Backend** — What runs on a server. What people do not see.

**Server Component / Client Component** — In Next.js, code that runs on the server before the page is sent, versus code that runs in the browser. Server by default. Client when you need buttons that react, forms with state, or anything using browser features.

**Database migration** — A file that changes your database's structure, saved so the change can be repeated on another copy.

**Schema** — The shape of your database: what tables exist and what columns they have.

**Row Level Security (RLS)** — Database rules deciding which user can see which rows. Without it, anyone who finds your database address may read everything.

**Deploy** — Putting your code somewhere on the internet where people can use it.

**Build** — Packaging your code so it can run in production. "The build failed" means it did not package successfully.

**Localhost** — Your own computer, running the app for you only. `localhost:3000` is not on the internet.

**Package / dependency** — Someone else's code you are using. Listed in `package.json`.

**Framework** — A large opinionated package that decides your project's structure. Next.js is a framework.

**Component** — A reusable piece of interface. A button, a card, a form.

**State** — Data that changes while someone uses your app, like what is typed into a box.

**Props** — Values passed into a component to configure it.

**Stack** — The set of tools you chose. "Next.js and Supabase on Vercel" is a stack.

**MVP** — The smallest version a real person could get value from. Smaller than you think.
