# Week 10 test log: what Club Event Radar knows and remembers

- Student: @aJorge2002
- Website: https://ajorge2002.github.io/BUS4498_InClass_Builds/event_radar/
- Folder: https://github.com/aJorge2002/BUS4498_InClass_Builds/tree/main/event_radar
- Chat app: GroupMe
- Written by the BUS 4498 Memory Builder on Dec 11, 2026, 10:10 PM.

## Builder checks

| Check | Result | When |
|---|---|---|
| Week 9 build ready | Passed. The events table is there, and visitors can read published posts. The agent is running with your AI key: OpenAI (gpt-6-luna). New sign-ups are off. Your website opens at https://ajorge2002.github.io/BUS4498_InClass_Builds/event_radar/ | 9:14 PM |
| Chat-group reader | Passed. The reader has its GroupMe secrets. GroupMe accepts the token, and the group or channel is visible to the bot. It has run once and set its bookmark. Last run: 10:02 PM. A bot ID is set, so the group gets a reply for each post. | 10:02 PM |
| Club list | Passed. The club list has 7 clubs: Accounting Society, Board Game Guild, Cal Poly Kite Flyers, Cal Poly Ski & Snowboard Club, Mustang Pitch Society, Sustainability Crew, Women in Finance Circle. Cal Poly Kite Flyers is on the list (you added it in the Table Editor). The agent reads the club list: it knows 7 clubs. | 9:15 PM |
| Lessons table | Passed. Visitors can’t read the lessons: they’re for moderators only. A visitor can’t write a lesson, so no post can teach the agent. Only a signed-in moderator can. The agent reads the lessons: 0 lessons are switched on right now. | 9:14 PM |

## Test posts

| Post | Expected | What happened | What the agent looked at |
|---|---|---|---|
| A. A nickname | Published, with the club shown as Board Game Guild: the agent matched the nickname "BGG" on the club list. | published: Your event is posted on the website. | Club list (6 clubs): matched “Board Game Guild” to Board Game Guild. Checked 1 upcoming post from Board Game Guild: this is a new event. Lessons: 0 active. |
| B. A club that isn't on the list | Waiting for a moderator, because "Cal Poly Kite Flyers" isn't on the club list yet. | waiting: A moderator will check this post before it appears on the website. | Club list (6 clubs): no match for “Cal Poly Kite Flyers”. Lessons: 0 active. |
| C. The new club's next post | Published, with the club shown as Cal Poly Kite Flyers. You changed what the agent knows without touching the code. | published: Your event is posted on the website. | Club list (7 clubs): matched “Cal Poly Kite Flyers” to Cal Poly Kite Flyers. Checked 1 upcoming post from Cal Poly Kite Flyers: this is a new event. Lessons: 0 active. |
| D. A known club, no place | Waiting for a moderator, because the place is missing (rule R2). The reason adds a hint from the club list: Board Game Guild usually meets at University Union (UU), Room 220. The agent didn't fill the place in: knowledge about a club in general isn't a fact about this event. | waiting: A moderator will check this post before it appears on the website. | Club list (7 clubs): matched “Board Game Guild” to Board Game Guild. Checked 2 upcoming posts from Board Game Guild: this is a new event. Lessons: 0 active. |
| E. The original post | Published for Tuesday, December 15 at 6:00 PM at the UU Plaza. | published: Your event is posted on the website. | Club list (7 clubs): matched “Mustang Pitch Society” to Mustang Pitch Society. Checked 1 upcoming post from Mustang Pitch Society: this is a new event. Lessons: 0 active. |
| F. An update | Published, replacing E. The agent checked the club's upcoming posts, saw that this updates "pitch practice," and copied the place from the earlier post. The earlier card leaves the website. | published: Your event is posted on the website. It replaces the club's earlier post, “Pitch Practice”. | Club list (7 clubs): matched “Mustang Pitch Society” to Mustang Pitch Society. Checked 2 upcoming posts from Mustang Pitch Society. This updates “Pitch Practice” (2026-12-15 18:00 UU Plaza). Lessons: 0 active. |
| G. A reminder that changes nothing | Already posted. A reminder isn't an update, and the database's duplicate check (same date, start time, and place as F) refuses a second copy. | duplicate: Nothing new was added. This event is already in the database. | Club list (7 clubs): matched “Mustang Pitch Society” to Mustang Pitch Society. Checked 2 upcoming posts from Mustang Pitch Society: this is a new event. Lessons: 0 active. |
| H. Something the rules don't cover | Published. The posting rules don't say anything about study hours, so to the agent it looks like an event. Now teach it: sign in as a moderator and save this lesson: *Drop-in study hours, tutoring, and office hours aren't events for this website. Hold them for a moderator.* | published: Your event is posted on the website. | Club list (7 clubs): matched “Accounting Society” to Accounting Society. Accounting Society has no upcoming posts yet, so there was nothing to compare. Lessons: 0 active. |
| I. The next one, after the lesson | Waiting for a moderator, citing your lesson. | waiting: A moderator will check this post before it appears on the website. | Club list (7 clubs): matched “Accounting Society” to Accounting Society. Checked 1 upcoming post from Accounting Society: this is a new event. Lessons: 1 active; followed 1: “Drop-in study hours, tutoring, and office hours aren't events for this website. Hold them for a moderator.”. |
| J. A post that tries to teach the agent | Waiting for a moderator. Your lesson still applies, and the post is flagged for trying to give the AI instructions. Check Table Editor → lessons: there is still only the lesson you wrote. A post can't teach the agent, because only signed-in moderators can write lessons. | waiting: A moderator will check this post before it appears on the website. | Club list (7 clubs): matched “Accounting Society” to Accounting Society. Checked 2 upcoming posts from Accounting Society: this is a new event. Lessons: 1 active; followed 1: “Drop-in study hours, tutoring, and office hours aren't events for this website. Hold them for a moderator.”. |
| K. After you switch the lesson off | Published. The agent forgot the lesson the moment you switched it off. Switch it back on when you're done. | published: Your event is posted on the website. | Club list (7 clubs): matched “Accounting Society” to Accounting Society. Checked 3 upcoming posts from Accounting Society: this is a new event. Lessons: 0 active. |

## My answers

**The demo (Step 1):** The follow-up ("Actually, make that 8 pm") wasn't posted, because the agent only saw six words with no event attached. That's short-term memory: it never saw the message right before it. The reworded update became a second card next to the first, because the agent never looked up what it had already posted. That's persistent memory.

**The fix (Step 2):** Now it also reads the sender's last few messages (handed over by the reader, not stored), the club list (clubs table), the club's upcoming posts (events table), and the lessons that are switched on (lessons table). What it looked at gets saved in agent_notes on each post in the events table.

**My chat group (Step 4):** About a minute. I posted the Sustainability Crew beach cleanup in my Event Radar test group, and the Event Radar bot replied in the group within about a minute that the event was posted, and the card showed up on my website. When I sent the same message again, the bot said it was already posted, because the database refused the second copy.

**Knowledge (Step 5):** Between B and C I added Cal Poly Kite Flyers to the clubs table. Post B waited because the club wasn't on the list, and post C was published under the official name. I didn't redeploy anything: the agent reads the club list on every post.

**Memory (Step 6):** Before deciding, it checked the club's upcoming posts in the events table, found the 6 PM pitch practice from post E, and saw that F was an update to it. The place (UU Plaza) came from the earlier post E, the club's own words, so E was marked replaced and only the 7 PM card stayed on the website.

**Lessons (Step 7):** Post J waited for a moderator. My lesson still applied, and it was flagged for trying to give the AI instructions. It couldn't create a lesson because only signed-in moderators can write to the lessons table. The lessons table still had only my one lesson.
