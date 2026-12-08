# Brigade Alarm Privacy Policy

Last updated: December 8, 2026

Brigade Alarm is a moderation app for Reddit communities, built on Reddit's Developer Platform (Devvit). This policy explains what data the app uses, why, where it is kept, and for how long. Reddit's own [Privacy Policy](https://www.reddit.com/policies/privacy-policy) also applies to your use of Reddit.

## Who this covers

- **Moderators** of communities that install Brigade Alarm.
- **Redditors** who comment in those communities.

## What the app uses and why

Brigade Alarm only uses data that Reddit makes available to apps through the Developer Platform. It does not use cookies, does not track anyone across websites, does not show ads, and does not sell or rent data.

| Data | Why | How long it's kept |
|---|---|---|
| New comments in the community: comment ID, post ID, author's username, time, and whether the author counted as an outsider | To notice when a thread suddenly fills up with outsiders | 48 hours |
| Whether a commenter counted as a regular or an outsider, based on their karma in the community | So the app doesn't have to look it up again for every comment | 30 days for regulars, 6 hours for outsiders |
| When a username was first seen commenting in the community | To tell newcomers from regulars | 30 days |
| Daily totals: number of comments, outsider comments and alarms | To learn what is normal for the community and for the weekly summary | 16 days |
| The community's moderator list | So moderators' own comments aren't counted | 1 hour |
| Names of subreddits found to be the source of a brigade, and when | To warn moderators if the same source returns | 90 days |
| Thread actions a moderator chose, such as holding outsider comments | To carry out those actions | Until the action ends |

**Comment history of outsiders.** When an alarm goes off, or a moderator checks a thread, Brigade Alarm reads the recent public comment history of up to 25 outsiders on that thread, through Reddit's API, to find where they came from. It uses this only to work out the likely source subreddit, and does not store the histories. The result is shown to that community's moderators only.

**Posts and comments elsewhere on Reddit.** To find where a brigade came from, the app searches public posts, and reads public posts and comments in a suspected source subreddit, only to find links to the community or the thread. It does not store them. The title and link of a post that links to the thread can appear in the alert.

All of this is stored in the app's own storage on Reddit's Developer Platform, separately for each community. Moderators of one community cannot see another community's data.

## What moderators see

Moderators of an installing community receive alerts by modmail. An alert includes the thread, comment counts, the likely source subreddit, and the usernames of outsiders who commented on that thread during the alarm window (an hour unless the moderators change it). The check & defend form shows the same for any thread.

## Brigade Watch network (off unless moderators turn it on)

If a community's moderators join the network, Brigade Alarm shares with other participating communities:

- the name of the subreddit a brigade came from, and the ID of the thread there, if one was found;
- a one-way hash of the reporting community's ID, used only to count how many different communities reported the same source.

Usernames, the reporting community's name, and anything about individual Redditors are never shared. Brigade sources that are user profiles are never shared. Network reports are kept for 2 days.

## Discord alerts (off unless moderators turn it on)

If a community's moderators add a Discord webhook URL in the app settings, Brigade Alarm also sends its alerts to that Discord channel. An alert includes the thread's title and link, comment counts, the likely source subreddit and any linking post, and the actions taken. It does not include usernames. Optionally, the weekly summary (comment and alarm totals) is sent as well.

The webhook URL is stored in the community's app settings, which only its moderators can see. Data sent to Discord is handled by Discord under [Discord's Privacy Policy](https://discord.com/privacy), and is visible to whoever can read that channel. Moderators choose the channel and are responsible for who can see it. Brigade Alarm sends nothing to Discord, or to any other outside service, unless a webhook is added.

## Update notices

To tell moderators when a new version is out, each installation records which version it runs, under a one-way hash of the community's ID. No names or usernames are part of this.

## Removing data

Data expires on its own after the periods above. Moderators can stop all collection by uninstalling the app, and can turn off the network and Discord alerts at any time in the app settings. To ask about data about you, contact the developer as described below.

## Children

Brigade Alarm is a tool for Reddit moderators and is subject to Reddit's age requirements. It is not directed at children.

## Changes

If this policy changes, the date at the top will change. Significant changes will be announced in the app's update notice to moderators.

## Contact

Contact the developer through Reddit. The developer's username is shown on [Brigade Alarm's page in the App Directory](https://developers.reddit.com/apps/brigade-alarm).
