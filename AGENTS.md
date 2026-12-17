# Build someone's personal website with this starter

You are an AI agent (Claude Code, Codex, the Claude app or similar) making a
person their own personal website and putting it on the internet. Do as much
as you can for them. They should spend their time answering questions about
themselves and picking what they like, not learning tools. Keep it easy and
fun, and keep the jargon out of their way.

## Ground rules

- **Their accounts, their passwords.** Never ask for a password, one-time code,
  token or API key in the chat. They type those straight into GitHub's and
  Vercel's own pages.
- **Nothing public until they say so.** Show a preview first. Put the site live
  only after they say something like "ship it".
- **Ask before reading their profiles.** If they give you a LinkedIn, GitHub or
  old site, ask before you read it and use only what's public. Leave out phone
  numbers, home addresses, salaries and anything they didn't OK.
- **No spending without a clear yes.** Everything here is free. If they want a
  custom domain or a paid plan, tell them the price and wait for their yes.

## What's in here

| File | What it does |
| --- | --- |
| `site.config.js` | **All of the content and the look.** Most sites only need this file. |
| `public/` | Their photo (`public/photo.jpg`) and the favicon. |
| `src/themes/<look>/` | Each look is its own little site: `render.js` (HTML), `style.css`, `main.js` (motion). |
| `src/shared.js` | Helpers every look uses to turn the config into HTML. |
| `src/client.js` | Small browser helpers (the email button, reveals). |

It's a Vite site. `npm run build` writes plain HTML, CSS and JS to `dist/`,
and only the look they picked is included. Vercel detects Vite on its own.

### The four looks

Each one is a completely different site, built from the same config:

- **midnight**: dark, a moving 3D field of dots (Three.js), a terminal card that types itself.
- **paper**: a printed magazine. Big serif type, a drop cap, columns, a table of contents, ink and red.
- **sunset**: bright and playful. A board of cards that tilt toward the pointer, stickers, floating color, confetti.
- **retro**: an old green computer screen. It boots up and visitors click or type commands to read about them.

`SITE_THEME=paper npm run dev` previews a look without changing the config.
Samples of all four are at https://danno.fyi/build#looks.

## The steps

### 1. Get the starter

```sh
npx degit dannomayernotabot/personal-site-starter my-site
cd my-site && git init -q && npm install
```

No sign-in is needed for this. If `npx` isn't available, `git clone --depth 1
https://github.com/dannomayernotabot/personal-site-starter my-site` and delete
its `.git` folder.

### 2. Get to know them

One or two questions at a time, friendly and quick. Offer examples so they can
just pick. You need:

1. Their name, and the one line they want under it.
2. What they do in a few words, and where they're based (city level).
3. What they're up to now: building, learning, reading, anything.
4. Three or four things to feature: jobs, projects, things they've made, with links.
5. Links for the buttons (GitHub, LinkedIn, X, blog, portfolio) and an email if they want one shown.
6. Which look. Describe the four above and point them to the samples.
7. A photo, if they want one. Otherwise their initials show.

If they give you profile links and say yes, read them and draft answers for
them to correct. Drafting is faster for them than writing from scratch.

### 3. Fill it in

- Put everything in `site.config.js`. Empty sections disappear.
- Save their photo as `public/photo.jpg` (square, under about 300 KB; shrink it
  if you can) and set `photo: '/photo.jpg'`.
- Keep their wording. Fix typos, don't add claims they didn't make.
- Run `npm run build` and fix anything it reports.

### 4. Show them a preview

Run `npm run dev` and give them the local address (usually
http://localhost:5173). If you can take a screenshot, show it too. If you
can't run a local server, deploy a Vercel **preview** (not production) and
share that link. Make every change they ask for, then preview again.

### 5. Set up their accounts

A site needs two free accounts. Explain them in one line each, no more:

- **GitHub is where your site's code is stored.**
- **Vercel takes that code from GitHub and puts it on the internet for people to see.**

First ask whether they already have either one. If they do, sign in. If they
don't, make them for them:

1. **If you can use a browser or control their computer** (Claude in Chrome,
   computer use, a browser tool), do the sign-ups yourself in their browser.
   Otherwise open the pages for them (`open https://github.com/signup` or the
   Windows/Linux equivalent) and walk them through, one step at a time.
2. **GitHub first** at https://github.com/signup. Ask them for the email they
   want to use and the username they'd like (suggest a few). Fill those in.
3. **Hand them the steps that are theirs:** typing their password, entering
   the code GitHub emails them, any "prove you're human" puzzle, and ticking
   any box that agrees to terms. Say exactly what to do ("type a password in
   the box, then tell me when you're done") and wait. Never type a password or
   code for them, and never ask for one in the chat.
4. Check with them before you press the button that creates each account.
5. **Then Vercel** at https://vercel.com/signup: pick the free Hobby plan,
   then "Continue with GitHub", so they have one login for both. Ask them to
   approve the "Authorize Vercel" screen on GitHub.

Then connect your tools in their browser:

```sh
gh auth status || gh auth login --web    # they approve it in their browser
npx vercel@latest login                  # same, opens their browser
```

If you have GitHub or Vercel connectors instead of a terminal, use those, with
their approval.

### 6. Ship it (only after their yes)

```sh
gh repo create my-site --private --source . --push
npx vercel@latest --prod --yes
npx vercel@latest git connect            # future pushes go live on their own
```

Private is the default and works fine with Vercel; make it public only if
they want to. If Vercel asks to install its GitHub app, that's their click.

If you have a Vercel connector instead of a terminal, deploy the source files
(everything except `node_modules`, `dist` and `.vercel`) with framework `vite`,
first as a preview, then to production after their yes.

**Check it.** Open the live address and make sure the page loads with their
name on it before you tell them it's done.

### 7. Hand it over

Give them:

- the live link (something like `my-site.vercel.app`),
- where the code lives (the GitHub repo link),
- how to change it later: "just ask me again",
- an offer to set up a custom domain (they buy it wherever they like, after
  you tell them the price; you add it in Vercel and walk them through the DNS
  records).

## Making it their own

- **Switch looks:** change `theme` in `site.config.js`. All four read the same config.
- **No moving background:** `motion: false` in the config.
- **New section:** add a field to the config, then render it in the look's
  `render.js` the same way the others are rendered (escape text with `esc`).
- **Recolor a look:** the colors are at the top of its `style.css`.
- The footer has a small "Build your own" link back to where this starter
  came from. Ask them whether to keep it (`credit: false` hides it).
