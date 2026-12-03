# LinkedIn Content to Clients: a Claude skill for client-attracting LinkedIn carousels and posts

An open-source AI agent skill (Claude Skills / Claude Code plugin) for writing LinkedIn content that brings clients, not just likes. It turns your ideal client's "stuck moments" into LinkedIn carousels, posts and hooks, and adds a diagnostic quiz that sorts readers into yes, maybe and no.

Works with Claude (claude.ai, Claude Desktop, Claude Code) and any agent that reads `SKILL.md` files.

## Keywords

LinkedIn content strategy, LinkedIn carousel generator, content to clients, empathy-based hooks, B2B lead generation, Claude skill, AI agent skill, founder-led content.

## What it does

1. Pins down one ideal client profile.
2. Maps 6 to 10 stuck moments: the scene, what they say, what they fear, the problem they assume and the real one.
3. Writes each post or carousel on a fixed 7-step arc, from scene hook to a priority question or quiz invitation.
4. Designs a short diagnostic quiz that works as a filter, so sales time goes to real buyers.

## Install

**Claude Code**

```
/plugin marketplace add macardev/linkedin-content-to-clients-skill
/plugin install linkedin-content-to-clients@linkedin-content-to-clients
```

**claude.ai or Claude Desktop:** Customize > Plugins > Add marketplace, enter `macardev/linkedin-content-to-clients-skill`, then install it from Discover.

**Any agent:** point your agent at `skills/linkedin-content-to-clients/SKILL.md`.

## Example prompt

> Use linkedin-content-to-clients. My clients are owners of private dental clinics that want patients from abroad. Map 6 stuck moments, then write a 10-slide LinkedIn carousel for the strongest one.

## Credits

The method is adapted from Chris Do's "content to clients" whiteboard session on [The Futur](https://www.youtube.com/@thefutur). Watch the original: [The Only Content You Need to Post if YOU Want Clients](https://www.youtube.com/watch?v=POnPkjjT6Pw). This repository is an independent summary for AI agents and is not affiliated with The Futur.

Built and maintained by [SenninWeb](https://senninweb.com/en): AI visibility and conversion optimisation for private clinics.

## License

MIT
