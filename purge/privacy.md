---
title: purge Privacy Policy
---

# purge Privacy Policy

_Last updated: December 20, 2026_

purge ("the bot") is a Discord app that lets moderators bulk-delete messages. It is run by Hearth ("we"). This policy explains what purge stores,
why, and how to get it deleted.

## What purge stores

purge only stores what it needs to work. It does not read message content in your server, and it does
not request any privileged Discord intents (Message Content, Server Members or Presence).

purge stores almost nothing.

**Server settings (`/purge log channel`):**

- The server ID and the ID of the log channel (if one is set)

That is all purge keeps. To decide which messages to delete, it looks up the recent messages in the channel
and checks their author, whether they are pinned and their age. It does this at the moment of the purge and
does not save any of it. Because purge does not have the Message Content intent, Discord does not give it the
text of those messages.

## What purge does not do

- It does not read, log or store the messages in your server
- It does not store email addresses, IP addresses or payment details
- It does not sell, rent or share stored data with anyone
- It does not use stored data for advertising or profiling
- It does not send direct messages

## How the data is used

- To delete the messages a moderator asked to delete
- To post a one-line record in the log channel, if the server set one: who purged, how many messages, in
  which channel, and with which filter

## Third parties

- **Discord** delivers all commands and button presses to purge and displays its messages. Discord's own
  [Privacy Policy](https://discord.com/privacy) applies to your use of Discord.
- **Hosting:** purge runs on a server rented from Cherry Servers in Lithuania (EU). The database, its
  backups and the logs are stored on that server.

## Logs

purge writes technical logs to help fix bugs. They contain record numbers and error messages. When a
request to Discord fails, the log can include part of that request, such as user IDs or text being posted.
Logs are kept for up to 30 days and are only used for debugging.

## How long data is kept

- The log channel setting is kept while purge is in the server.
- Deleted messages are deleted by Discord. purge never keeps a copy.
- When purge is removed from a server, everything stored for that server is deleted. If it is removed
  while purge is offline, the data is deleted the next time it starts.
- Database backups are kept for 14 days, then deleted.

## Your choices and deletion requests

- A server admin can turn logging off with `/purge log` and no channel.
- A server admin can delete all of that server's purge data by removing purge from the server.
- To ask us to delete the data stored about you or to ask what we hold, ask in the #help channel of our
  [support server](https://discord.gg/57mvCd2AMS) and we'll follow up privately. Don't post personal details publicly. We will
  respond within 30 days.

## Children

purge is only available through Discord, which requires users to meet its minimum age. purge does
not knowingly collect any information beyond what is described above.

## Changes

If we change this policy, we will update the date above and post a notice in our support server.

## Contact

[Support server](https://discord.gg/57mvCd2AMS)
