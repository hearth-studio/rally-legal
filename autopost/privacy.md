---
title: autopost Privacy Policy
---

# autopost Privacy Policy

_Last updated: December 20, 2026_

autopost ("the bot") is a Discord app for scheduling one-time and repeating messages. It is run by Hearth ("we"). This policy explains what autopost stores,
why, and how to get it deleted.

## What autopost stores

autopost only stores what it needs to work. It does not read message content in your server, and it does
not request any privileged Discord intents (Message Content, Server Members or Presence).

**When someone schedules a post (`/post schedule`, `/post edit`):**

- Server ID and the ID of the channel to post in
- The Discord user ID of the person who created it
- The message text, and the role to ping (if any)
- The schedule: first send time, time zone, how often it repeats, the next send time and how many times it
  has run
- Whether it is paused, how many sends in a row have failed, and the last error message
- When it was created

**Server settings (`/post timezone`):**

- The server ID and its default time zone

autopost stores user IDs, not usernames, avatars or profiles. Names shown in its messages are shown by
Discord.

## What autopost does not do

- It does not read, log or store the messages in your server
- It does not store email addresses, IP addresses or payment details
- It does not sell, rent or share stored data with anyone
- It does not use stored data for advertising or profiling
- It does not send direct messages

## How the data is used

- To send each post on time in the chosen channel, pinging the chosen role
- To list, edit, pause, resume and delete posts
- To pause a post after it fails to send several times in a row, so it stops retrying

Posts are shown publicly in the channel they are sent to, to anyone who can see that channel.

## Third parties

- **Discord** delivers all commands and button presses to autopost and displays its messages. Discord's own
  [Privacy Policy](https://discord.com/privacy) applies to your use of Discord.
- **Hosting:** autopost runs on a server rented from Cherry Servers in Lithuania (EU). The database, its
  backups and the logs are stored on that server.

## Logs

autopost writes technical logs to help fix bugs. They contain record numbers and error messages. When a
request to Discord fails, the log can include part of that request, such as user IDs or text being posted.
Logs are kept for up to 30 days and are only used for debugging.

## How long data is kept

- One-time posts are deleted right after they are sent.
- Repeating posts are kept until someone deletes them with `/post delete`, or autopost is removed from the
  server.
- Server settings are kept while autopost is in the server.
- When autopost is removed from a server, everything stored for that server is deleted. If it is removed
  while autopost is offline, the data is deleted the next time it starts.
- Database backups are kept for 14 days, then deleted.

## Your choices and deletion requests

- Anyone who can use autopost's commands can delete a post with `/post delete`.
- A server admin can delete all of that server's autopost data by removing autopost from the server.
- To ask us to delete the data stored about you or to ask what we hold, ask in the #help channel of our
  [support server](https://discord.gg/57mvCd2AMS) and we'll follow up privately. Don't post personal details publicly. We will
  respond within 30 days.

## Children

autopost is only available through Discord, which requires users to meet its minimum age. autopost does
not knowingly collect any information beyond what is described above.

## Changes

If we change this policy, we will update the date above and post a notice in our support server.

## Contact

[Support server](https://discord.gg/57mvCd2AMS)
