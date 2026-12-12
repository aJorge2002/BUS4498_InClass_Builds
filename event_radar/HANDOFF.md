# Handoff notes: Club Event Radar

For my teammate, so you can pick up this build on your own laptop.

## 1. What works now

- **Website:** https://ajorge2002.github.io/BUS4498_InClass_Builds/event_radar/
- A club officer pastes an announcement (and can attach a flyer photo). The AI agent turns it into an event card, checks the posting rules, and refuses duplicates.
- Clean posts are published right away. Posts with missing details, rule problems, or a photo wait for a moderator.
- A moderator signs in on the website to approve or reject waiting posts. New sign-ups are turned off.
- A nightly job (`archive-past-events`) takes events off the website a week after their date.

## 2. Where things live

- **GitHub repository:** https://github.com/aJorge2002/BUS4498_InClass_Builds (folder `event_radar`)
- **Supabase project:** `event-radar`, Project URL `https://kinecqkoxywbqetettdy.supabase.co`
- **Files that matter:**
  - `index.html`, `app.js`, `style.css`: the website (GitHub Pages serves these)
  - `config.js`: the Project URL and the publishable key (both are public)
  - `supabase/migrations/`: the database changes, one SQL file per stage
  - `supabase/functions/submit-event/index.ts`: the AI agent (Edge Function)
  - `context/posting-rules.md` and `context/campus-places.md`: the rules and place codes the agent uses
  - `test/sample-announcements.md`: test posts and what should happen
  - `test/test-log.md`: results of the builder checks and test posts

## 3. Secrets

- `OPENAI_API_KEY`: set in Supabase → Edge Functions → Secrets. The agent reads it there.
- You don't need the value, and it is never written in this repository, in a chat, or on the website.
- The moderator password is also not shared here. Ask me if you need to approve posts.

## 4. How to test

1. Post A from `test/sample-announcements.md` (Board Game Guild game night) → **Published**.
2. Post A again → **Already posted**. The database refuses the copy.
3. Post F (textbook sale) → **Not posted**, because it isn't an event.

## 5. What's next

- The "Free food only" filter button hasn't been added yet. Change only `index.html`, `style.css`, and `app.js`. `style.css` already has the chip styles.
- `test/sample-flyer.png` isn't in the folder. The builder's "Download the flyer" button makes it.
- Idea: let moderators edit a waiting post's details before approving it.

## 6. How we take turns

- Before you start: in GitHub Desktop, click **Fetch origin**, then **Pull origin**.
- When you stop: **Commit to main**, then **Push origin**, and tell me "pushed."
- Tell each other before working, so we never push to the same repository at the same time.
