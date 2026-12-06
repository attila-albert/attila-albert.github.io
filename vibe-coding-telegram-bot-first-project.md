---
layout: default
title: "Vibe coding a Telegram bot: a first project that runs on your laptop, keeps its token secret, and doesn't answer twice"
description: "Vibe coding means describing what you want in plain language and letting an AI agent write the code, while you judge the result by using it rather than by "
---

# Vibe coding a Telegram bot: a first project that runs on your laptop, keeps its token secret, and doesn't answer twice

*By Daniel Okafor, NBT*

Vibe coding means describing what you want in plain language and letting an AI agent write the code, while you judge the result by using it rather than by reading every line. If the term is new to you, start with [what is vibe coding](https://www.ninjabuilder.app/blog/what-is-vibe-coding) and come back.

A Telegram bot makes a good first project. You talk to it in an app you already have, it needs no website or hosting to start, and you can see straight away whether it works. This guide builds a small notes bot: you send it a line, it saves it, `/list` shows your notes, `/clear` wipes them. Each step is a prompt you can give any coding agent, followed by what to check.

The Telegram details come from the official "Telegram Bot Features" and "Telegram Bot API" pages, read on 6 December 2026.

## Before you start: get a bot and a token

You make bots inside Telegram itself, by talking to an account called **@BotFather**:

1. Open a chat with @BotFather and send `/newbot`.
2. Give it a **name** (shown in chats) and a **username**. The username must be 5 to 32 characters, using Latin letters, numbers and underscores, and must end in `bot`, for example `my_notes_bot`. You can't change it later.
3. BotFather replies with a **token**, a long string with a colon in it.

Telegram's docs are clear about the token: anyone who has it can control your bot. Treat it like a password. If it ever leaks, send `/token` to BotFather to generate a new one.

## Step 1: the skeleton, with the token kept out of the code

```text
Create a Python project for a Telegram bot in this folder.
- Read the bot token from an environment variable TELEGRAM_BOT_TOKEN.
  Never write the token in any file. If it's missing, print a clear
  message and exit.
- Add a .gitignore that ignores .env and the data file we'll add later.
- Use only the Python standard library, or one well-known Telegram
  library if you think that's simpler. Tell me which and why.
- For now the bot should just reply "Hello" to any message.
- Give me the exact commands to run it on macOS and Windows.
```

**Check:** set the variable in your terminal (`export TELEGRAM_BOT_TOKEN=...` on macOS or Linux, `$env:TELEGRAM_BOT_TOKEN="..."` in PowerShell), run the bot, and message it. You should get "Hello". Then search the project for the first few characters of your token. It should appear nowhere.

## Step 2: understand how the bot hears you

Bots get messages one of two ways, and the Bot API docs say they're mutually exclusive: **long polling** with the `getUpdates` method, or **webhooks**, where Telegram calls a public web address you provide. On a laptop, long polling is the easy choice because it needs no public address.

One detail decides whether your bot answers each message once or over and over. Each update has an `update_id`. You confirm updates by calling `getUpdates` with an `offset` one higher than the last `update_id` you handled. If the code forgets to do that, every restart replays old messages. Also, Telegram keeps undelivered updates for at most 24 hours.

```text
Make sure the bot uses long polling with getUpdates, keeps track of the
offset correctly (last update_id + 1) so each message is handled exactly
once, and uses a long-poll timeout so it isn't hammering the API.
Explain in two sentences where the offset is stored and what happens
after a restart.
```

**Check:** send three messages, stop the bot, start it again. It must not answer the three old messages a second time. If it does, show the agent what happened and ask it to fix the offset handling.

## Step 3: the actual feature

```text
Now make it a notes bot:
- Any normal text message is saved as a note for that chat, with the time.
- /list replies with that chat's notes, numbered, newest last.
- /clear deletes that chat's notes, but first asks "Are you sure? Send
  /clear yes" and only deletes on that.
- Store notes in a JSON file, notes.json, keyed by chat id, so two people
  using the bot never see each other's notes.
- Write the file safely: write to a temp file, then rename, so a crash
  can't leave half a file.
```

**Check:** use it from two Telegram accounts, or ask a friend. Each should see only their own `/list`. Kill the bot while it's saving, start it again, and confirm `notes.json` still opens.

## Step 4: make it feel like a real bot

Telegram shows a command menu when you type `/`, from a list you give to BotFather with `/setcommands`. A short description also helps. Users see it in a box titled "What can this bot do?", set with `/setdescription` (up to 512 characters).

```text
Write me the text to paste into BotFather for /setcommands (list, clear,
help) and a one-sentence /setdescription. Also add a /help command to the
bot that says the same thing.
```

**Check:** type `/` in the chat with your bot. The three commands should pop up with their descriptions.

## Step 5: the edge-case pass

This is the step that separates a demo from something you can leave running:

```text
Test these cases and fix whatever breaks, then tell me what you changed:
1. A message with only emoji, and a 4,000-character message.
2. /list when there are no notes yet.
3. A photo or sticker instead of text (reply politely that only text is saved).
4. The internet drops for a minute while the bot is running.
5. notes.json is deleted while the bot runs.
Add a small test file for the note-saving logic that runs without Telegram.
```

**Check:** run the tests yourself. Then pull your Wi-Fi for a minute while the bot runs. It should log the error, wait, and carry on without crashing.

## Common problems

- **The bot replies twice or replays old messages**: the offset isn't being saved or advanced. Go back to step 2.
- **Nothing happens at all**: check the token variable is set in the same terminal you ran the bot from. Also check you haven't set a webhook earlier. While one is set, `getUpdates` won't receive anything, and the API has a `deleteWebhook` method to remove it.
- **"Unauthorized" errors**: the token is wrong or was regenerated. Copy it again from BotFather.

## Where to go next

Once it works on your laptop, the natural next steps are a small server or always-on machine so the bot runs while your laptop sleeps, and then webhooks instead of polling. Ask the agent for each step separately, with its own checks, just like above.

That's vibe coding done properly: you described the bot, the agent wrote it, and at every step you checked the behaviour yourself, including the boring cases where first projects usually break.
