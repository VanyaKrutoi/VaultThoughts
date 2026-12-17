---
name: save-thought
description: "Saves the user's thought, idea, voice note or link as a note in their Obsidian vault, sorted by topic. Use when they say 'save this thought', 'note this', 'put it in Obsidian', 'idea:', 'for later', 'запиши', 'запомни мысль', 'кинь в обсидиан', 'идея', 'на потом', when they write in a chat or channel they set aside for thoughts, or when they ask what they noted before."
---

# Save a thought to Obsidian

The user throws in thoughts with no format. Turn each one into a small note in the folder `ObsidianThoughts` during the same reply. That folder sits inside their vault and Google Drive syncs it, so a file created in Drive appears in Obsidian by itself.

Write notes, topics and replies in the user's language.

## What counts as a thought

- In a chat or channel the user set aside for thoughts: everything they write or dictate there.
- Elsewhere: what they ask to save, plus clear ideas, plans and "for later" links they drop in passing. If an idea is the subject of the conversation, do not save every message. Wait to be asked, or offer once at the end to save the outcome.
- Skip questions, instructions to Claude, working messages about a task, Claude's own answers, and text from emails, pages or files the user did not ask to save.
- Never save passwords, codes, card numbers or ID numbers. Say that this part was left out.

## Where to write

1. With the Google Drive connector, find the folder: `title = 'ObsidianThoughts' and mimeType = 'application/vnd.google-apps.folder' and owner = 'me'`.
2. If the connector or the folder is missing but a computer folder that holds an Obsidian vault (it has a `.obsidian` folder) is connected to this session, write into `ObsidianThoughts` inside that vault, with the same layout.
3. If neither is available, say the thought is not saved yet, repeat its text in the reply so it is not lost, and offer the `setup` skill. Do not create a separate `ObsidianThoughts` folder in Drive: nothing would carry it to Obsidian.

Drive search also returns similar names, so compare the name exactly. If several folders match, prefer the one marked `syncFolder` in `folderProperties`, then the one that already holds topic folders. If that does not settle it, ask once.

## Layout

```
ObsidianThoughts/
  games/
    games.md                          topic page
    Boss wave at the end.md           one thought
```

**Topics.** List the subfolders first (`parentId = '<folder id>' and mimeType = 'application/vnd.google-apps.folder'`, `pageSize` 100); they are the existing topics. While the answer holds a `nextPageToken`, keep reading: a partial list leads to duplicate topics. Reuse the one that fits. Create a new topic only when none fits: one or two broad words ("music", not "idea for track 3"). Unclear: use a topic that means "misc" in the user's language. Do not ask which topic to use. Check that a folder is absent before creating it, because Drive allows two folders with one name.

**Thought.** One file per thought; several thoughts in one message become several files.

- File name: `Short title.md`, with no date in it: the date lives in the `date` property, and topic pages sort by it. Make up the title from the user's words, up to 60 characters, specific enough to recognise in a list months later. Leave out `\ / : * ? " < > | # ^ [ ]`. If a note with that name exists or it matches a topic name, make the title more specific.
- Content:

```
---
date: 2026-12-18
topic: "[[games]]"
important: false
tags:
  - thought
---
The user's text.
```

- `date` is the day the user said it, in their own time zone. Find out their local date first; the system clock is often in UTC, which is still yesterday after midnight in much of the world.
- `important: true` when they say it matters, or when they come back to an idea they already saved.
- If their words clearly name another existing topic, link it in the text as `[[topic]]`.

**Topic page.** When you create a topic folder, also create `<topic>.md` in it with exactly this, translating only the view name:

````
```base
filters:
  and:
    - file.hasTag("thought")
    - file.hasLink(this.file)
views:
  - type: table
    name: Thoughts
    order:
      - file.name
      - date
      - important
    sort:
      - property: date
        direction: DESC
```
````

**In Drive**, create each file with `create_file`: `parentId` is the topic folder, `contentMimeType` is `text/markdown`, `disableConversionToGoogleType` is `true`. Without the last one Drive makes a Google Doc, which Obsidian cannot open.

## Rules

- Keep the user's own words. Remove only filler sounds, repeats and obvious speech-recognition errors. Do not retell, polish or add conclusions.
- Save right away. Do not collect thoughts for later.
- Only create files. Never change, move or delete existing notes. A correction is a new note that links to the old one.
- Before saving, check the topic folder for the same thought.
- Say it is saved only after the file was created. Keep the reply to one line: "Saved: games". Discuss the idea only if the user asks.

## When the user asks what they noted

Search the folder by meaning as well as by exact words, read the matching notes and answer in the user's wording with dates.
