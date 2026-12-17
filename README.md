# Flashi YouTube queue

Videos waiting to be posted to the Flashi App YouTube channel, and the rules the posting routine follows.
The video files are attached to this repo's Releases. The videos are made on Archie's Mac (see
`~/Projects/Flashi/Marketing/YouTube/pipeline/`), not here.

## What the routine does, once a day

1. Read `queue.json`. Take the items whose `date` is today (UTC) and whose `status` is `queued`. None: say so and stop.
2. Check the channel: `GET https://social.climbpast.com/api/v1/debug`. The `youtube` account's `platformUserId`
   must equal `channel_id` in `queue.json`. If it does not, post nothing and report "wrong channel connected".
3. Check the video link answers 200.
4. Post once: `POST https://social.climbpast.com/api/v1/youtube/post` with
   `{video_url, title, description, tags, privacy_status}` (`privacy_status` comes from the top of `queue.json`).
5. Report the YouTube link, or the exact error.

Rules: never send the same post twice (the tool cannot list or undo published posts, so a second call makes a
duplicate video). On any error or timeout after the POST was sent, stop and report; do not retry. Never change
this repo. The access key is added to requests by the cloud environment; the routine never sees or sends one.

## The test this serves (started Dec 2026)

Bet: useful study videos with Flashi behind them bring installs. Round one is nine videos across five languages
and five formats, about six a week. Judge at four weeks on installs from the `youtube` App Store campaign link
first, usual views second. Stop a format whose median is under 300 views at 14 days. Make more of the top two
or three.

## Changing the schedule

Edit `SCHEDULE` in `pipeline/make_queue.py` on the Mac, run it, and push `queue.json`. To hold one video, set its
`status` to `hold`.
