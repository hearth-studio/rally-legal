---
title: intake Privacy Policy
---

# intake Privacy Policy

_Last updated: December 20, 2026_

intake ("the bot") is a Discord app for building forms that members fill in inside Discord. It is run by Hearth ("we"). This policy explains what intake stores,
why, and how to get it deleted.

## What intake stores

intake only stores what it needs to work. It does not read message content in your server, and it does
not request any privileged Discord intents (Message Content, Server Members or Presence).

**When a server admin creates or edits a form (`/form create`, `/form edit`):**

- Server ID
- The form's name, description and questions
- The ID of the results channel, and the role to give when a response is accepted (if any)
- When the form was created

**When a member submits a form:**

- Their Discord user ID and which form they filled in
- The response's status (pending, accepted or denied)
- The channel and message ID of the response post in the results channel
- When it was submitted, when it was decided, and the user ID of the staff member who decided

**intake does not store the answers themselves.** They are posted as a message in the server's private
results channel and live there, in Discord, like any other message. Deleting that message deletes them.

intake stores user IDs, not usernames, avatars or profiles. Names shown in its messages are shown by
Discord.

## What intake does not do

- It does not read, log or store the messages in your server
- It does not store email addresses, IP addresses or payment details
- It does not sell, rent or share stored data with anyone
- It does not use stored data for advertising or profiling

## How the data is used

- To post each response in the results channel with Accept and Deny buttons
- To stop a member from sending a second response while their first is still waiting
- To give the chosen role when a response is accepted
- To send the applicant one direct message with the decision (and the reason, if staff gave one)

Answers are shown to anyone who can see the results channel. Server admins choose who that is.

## Third parties

- **Discord** delivers all commands and button presses to intake and displays its messages. Discord's own
  [Privacy Policy](https://discord.com/privacy) applies to your use of Discord.
- **Hosting:** intake runs on a server rented from Cherry Servers in Lithuania (EU). The database, its
  backups and the logs are stored on that server.

## Logs

intake writes technical logs to help fix bugs. They contain record numbers and error messages. When a
request to Discord fails, the log can include part of that request, such as user IDs or text being posted.
Logs are kept for up to 30 days and are only used for debugging.

## How long data is kept

- Forms and response records are kept while intake is in the server.
- Deleting a form with `/form delete` deletes the records of its responses.
- Answers posted in the results channel stay until someone in the server deletes those messages.
- When intake is removed from a server, everything stored for that server is deleted. If it is removed
  while intake is offline, the data is deleted the next time it starts.
- Database backups are kept for 14 days, then deleted.

## Your choices and deletion requests

- Staff can delete any response message in the results channel.
- A server admin can delete a form with `/form delete`.
- A server admin can delete all of that server's intake data by removing intake from the server.
- To ask us to delete the data stored about you or to ask what we hold, ask in the #help channel of our
  [support server](https://discord.gg/57mvCd2AMS) and we'll follow up privately. Don't post personal details publicly. We will
  respond within 30 days.

## Children

intake is only available through Discord, which requires users to meet its minimum age. intake does
not knowingly collect any information beyond what is described above.

## Changes

If we change this policy, we will update the date above and post a notice in our support server.

## Contact

[Support server](https://discord.gg/57mvCd2AMS)
