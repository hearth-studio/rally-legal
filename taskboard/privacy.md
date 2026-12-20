---
title: taskboard Privacy Policy
---

# taskboard Privacy Policy

_Last updated: December 20, 2026_

taskboard ("the bot") is a Discord app for keeping a shared task list in a server. It is run by Hearth ("we"). This policy explains what taskboard stores,
why, and how to get it deleted.

## What taskboard stores

taskboard only stores what it needs to work. It does not read message content in your server, and it does
not request any privileged Discord intents (Message Content, Server Members or Presence).

**When someone adds or updates a task (`/task` commands and task buttons):**

- Server ID and the task's number in that server
- The task's title, status (to do, in progress, done) and priority
- The Discord user ID of the person who added it, and of the person it is assigned to (if any)
- The due date (if any), when it was added and when it was finished

**Server settings (`/board post`, `/board timezone`):**

- The server ID and its time zone
- The channel and message ID of the live board
- The date of the last daily reminder

taskboard stores user IDs, not usernames, avatars or profiles. Names shown in its messages are shown by
Discord.

## What taskboard does not do

- It does not read, log or store the messages in your server
- It does not store email addresses, IP addresses or payment details
- It does not sell, rent or share stored data with anyone
- It does not use stored data for advertising or profiling
- It does not send direct messages

## How the data is used

- To show tasks with `/task list` and `/task view`, and to keep the live board up to date
- To ping someone when a task is assigned to them
- To post a daily reminder in the board's channel listing tasks that are due or overdue, pinging their
  assignees

Tasks are shown publicly on the board and in replies, to anyone who can see those channels.

## Third parties

- **Discord** delivers all commands and button presses to taskboard and displays its messages. Discord's own
  [Privacy Policy](https://discord.com/privacy) applies to your use of Discord.
- **Hosting:** taskboard runs on a server rented from Cherry Servers in Lithuania (EU). The database, its
  backups and the logs are stored on that server.

## Logs

taskboard writes technical logs to help fix bugs. They contain record numbers and error messages. When a
request to Discord fails, the log can include part of that request, such as user IDs or text being posted.
Logs are kept for up to 30 days and are only used for debugging.

## How long data is kept

- Open tasks are kept until they are finished or deleted with `/task delete`.
- Finished tasks are deleted automatically 14 days after they are marked done.
- Server settings are kept while taskboard is in the server.
- When taskboard is removed from a server, everything stored for that server is deleted. If it is removed
  while taskboard is offline, the data is deleted the next time it starts.
- Database backups are kept for 14 days, then deleted.

## Your choices and deletion requests

- The person who added a task, its assignee, or a moderator can delete it with `/task delete`.
- A server admin can delete all of that server's taskboard data by removing taskboard from the server.
- To ask us to delete the data stored about you or to ask what we hold, ask in the #help channel of our
  [support server](https://discord.gg/57mvCd2AMS) and we'll follow up privately. Don't post personal details publicly. We will
  respond within 30 days.

## Children

taskboard is only available through Discord, which requires users to meet its minimum age. taskboard does
not knowingly collect any information beyond what is described above.

## Changes

If we change this policy, we will update the date above and post a notice in our support server.

## Contact

[Support server](https://discord.gg/57mvCd2AMS)
