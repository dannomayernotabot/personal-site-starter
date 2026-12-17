# Personal site starter

A fast, good-looking personal website you can have live in about ten minutes,
built by your own AI agent. Four looks that are each a completely different
site (Midnight, Paper, Sunset and Retro), and every word in one file.

**The easy way:** go to [danno.fyi/build](https://danno.fyi/build), copy the
prompt, and paste it into Claude or Codex. Your agent asks about you, builds
it, shows you a preview, sets up your free GitHub and Vercel accounts for you
and puts it on the internet.

**No agent?** Click to copy this into your GitHub and put it live on Vercel,
then edit `site.config.js` on GitHub:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdannomayernotabot%2Fpersonal-site-starter&project-name=my-site&repository-name=my-site)

## Edit it yourself

```sh
npx degit dannomayernotabot/personal-site-starter my-site
cd my-site
npm install
npm run dev        # http://localhost:5173
```

Everything on the page lives in [`site.config.js`](site.config.js): your
name, links, what you're up to, your work and the look (`midnight`, `paper`,
`sunset` or `retro`). Run `SITE_THEME=retro npm run dev` to try a look before
you pick it.

[`AGENTS.md`](AGENTS.md) has the full playbook your agent follows.

Made with Vite and Three.js, set in Geist, Fraunces, Bricolage Grotesque and VT323. MIT licensed.
