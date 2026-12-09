# Social media autopilot: HOTCOCKER + HOTHENS

Every day an agent drafts posts for both brands and saves them as **drafts in Postiz**.
Nothing is published until you approve it in Postiz.

## Flow
1. **Daily (scheduled task):** read `brands/*.md` and `calendar.md`, pick today's theme,
   pull photos and clips from each brand's Google Drive folder, write captions for each
   platform, make images in Canva, and save one Postiz draft per brand per platform at
   the posting time below.
2. **Notification:** a push to your phone when the day's drafts are ready.
3. **You:** approve, edit or delete each draft in Postiz.
4. **Monthly:** check engagement and update `calendar.md` to do more of what works.

## Channels (connect in Postiz under Add Channel)
| Brand     | Facebook | Instagram | TikTok |
|-----------|----------|-----------|--------|
| HOTCOCKER | yes      | yes       | yes    |
| HOTHENS   | yes      | yes       | yes    |

## Posting times (Mountain Time, adjust after the first monthly review)
- Facebook: 12:00 pm
- Instagram: 7:00 pm
- TikTok: 8:00 pm
- HOTCOCKER and HOTHENS posts are at least 1 hour apart on the same platform.

## Rules every post must pass (see `safety.md`)
A post that fails any rule is not drafted. It goes into the daily note as "flagged".
