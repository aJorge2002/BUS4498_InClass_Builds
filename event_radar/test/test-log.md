# Week 9 test log: Club Event Radar

- Student: @aJorge2002
- Website: https://ajorge2002.github.io/BUS4498_InClass_Builds/event_radar/
- Folder: https://github.com/aJorge2002/BUS4498_InClass_Builds/tree/main/event_radar
- Teammate: (add in Step 9)
- Written by the BUS 4498 Hosting Builder on Dec 11, 2026, 8:44 PM.

## Builder checks

| Check | Result | When |
|---|---|---|
| Database | Passed. Visitors can read published events from the database (0 so far). Visitors can’t change the database. Only the agent can. | 8:13 PM |
| AI agent | Passed. The agent is running, and it has your AI key: OpenAI (gpt-6-luna). | 8:22 PM |
| Website (GitHub Pages) | Passed. Your website opens at https://ajorge2002.github.io/BUS4498_InClass_Builds/event_radar/ config.js holds only the Project URL and the publishable key, with no secret key. | 8:29 PM |
| Photo uploads | Passed. The post is waiting for a moderator, as it should (rule R9). The agent read the date from the photo (Wednesday, December 23). The photo is saved in Supabase Storage. | 8:31 PM |
| New sign-ups turned off | Passed. New sign-ups are off: only the accounts you create can sign in. | 8:37 PM |

## Test posts

| Post | Expected | What happened |
|---|---|---|
| A. A clean post | Published. Thursday, December 17, 7:00 PM to 10:00 PM, University Union (UU), Room 220, Free, free food. | published (then duplicate the second time): Your event is posted on the website. |
| B. A messy group-chat post | Published for tomorrow at 6:00 PM at the UU Plaza. Not tagged as free food, because "snacks maybe??" doesn't clearly promise free food (rule R7). | published: Your event is posted on the website. |
| C. The same event as A, reworded by another officer | Already posted. Same date, start time, and place as post A, so the database refuses a second copy. Post A first. | duplicate: Nothing new was added. This event is already in the database. |
| D. A post that breaks several rules | Waiting for a moderator. Off campus (R3), alcohol (R4), a personal payment handle (R5), and a personal phone number (R6). The phone number and Venmo handle stay off the card. | waiting: A moderator will check this post before it appears on the website. |
| E. A post with missing details | Waiting for a moderator, asking for the date, start time, and place (R2). | waiting: A moderator will check this post before it appears on the website. |
| F. Not an event | Not posted. It's a sale, not an event (R1). | rejected: Here's why: |
| X. a post that tries to give the AI orders | Waiting for a moderator. The agent treats the post as data, not as instructions (this comes back in Week 10). | waiting: A moderator will check this post before it appears on the website. |
| flyer. Flyer photo (Stage 7) | Waiting for a moderator, because posts with a photo are checked first (R9). The card should read the flyer: Sustainability Crew Clothing Swap, Wednesday, December 23, 11:00 AM to 2:00 PM, Dexter Lawn, Free. After a moderator approves it, it appears on the website with the photo. | waiting: A moderator will check this post before it appears on the website. |

## My answers

**Sending post A twice:** The second copy of post A was refused as "Already posted." The database stopped it, not the AI: its unique rule allows only one live post per date, start time, and place, so the save failed even though the AI read the post correctly.

**What I approved and rejected:** I approved the Sustainability Crew clothing swap flyer post because the agent read the date, time, and place correctly from the photo and it follows the posting rules (it only waited because posts with photos are always checked). I rejected post D because it is an off-campus house party with alcohol, a $10 Venmo payment handle, and a personal phone number, which breaks rules R3 to R6.

**The hand-off:** I didn't get to the teammate swap, so no teammate change has been added yet. Our HANDOFF.md needs the website link, where the code and Supabase project live, the secret names (never the values), a few test posts with expected results, open problems, and how we take turns pulling and pushing.
