![A ginger kitten tosses a ball of yarn toward two baskets labelled games and music](assets/banner.png)

# ObsidianThoughts

**English** · [Русский](README.ru.md)

Tell Claude a thought in any chat or in Claude Duet. It lands in your Obsidian vault as a note, sorted by topic. You never pick a folder, a title or a format.

![A message to Claude on the left and the finished note under the topic games on the right](assets/demo.png)

## Try it

| You say | What happens |
|---|---|
| "Save this thought: a boss that chases you like a wave" | A new note appears under *games* |
| "Idea: record rain on the balcony for the next track, this one matters" | A new note appears under *music*, marked important |
| "What did I note about books?" | Claude finds your notes on books and answers with dates |

It works in any language you write in.

## Install

**In the Claude app:** [download the plugin](https://github.com/VanyaKrutoi/obsidian-thoughts/releases/latest/download/obsidian-thoughts.zip), then open Plugins, choose Add, and upload it.

**In Claude Code:**

```
/plugin install obsidian-thoughts --marketplace VanyaKrutoi/obsidian-thoughts
```

## Set up once

1. Connect Google Drive in Claude.
2. Say **"set up ObsidianThoughts"**. Claude walks you through making one folder in your vault and syncing it with Google Drive for desktop.

You need an Obsidian vault on a Windows or macOS computer and a Google account. You do not need any Obsidian plugins.

## How it works

1. You throw Claude a thought.
2. Claude picks a topic and puts a small Markdown note into the `ObsidianThoughts` folder in your Google Drive.
3. Google Drive for desktop copies it to the same folder in your vault, and Obsidian shows it.

If your computer is off, the note waits in Drive.

## Your data

- The plugin is only instructions for Claude. It has no server, scripts or tracking, and it downloads nothing.
- Through your own Google Drive connector it looks for one folder named `ObsidianThoughts`, reads it and creates files in it. If you connect your vault folder to Claude directly, it can write there instead.
- It is told never to change or delete existing notes, and not to save passwords, codes, card numbers or ID numbers.
- Your notes stay in your Google Drive and on your computer until you delete them.

## Good to know

- Topic pages use Bases, a core feature of Obsidian 1.9 and later. The notes are plain Markdown and open anywhere.
- Notes reach your phone through whatever you already use to sync your vault.
- This is an early version. If something breaks, [open an issue](https://github.com/VanyaKrutoi/obsidian-thoughts/issues).

[MIT license](LICENSE). An independent project, not made or endorsed by Obsidian, Google or Anthropic.
