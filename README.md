![VaultThoughts](assets/header.png)

[Русский](README.ru.md)

A Claude plugin that saves your thoughts to Obsidian. Type or dictate one to Claude, in a chat or in Claude Duet, and it ends up in your vault as a Markdown file, in the folder for its topic and linked to the thoughts it belongs with.

I made it for myself: I wanted Duet to save my thoughts and move them to Obsidian on its own.

You write:

```
idea: a boss like a huge wave, it chases you so you can't brake. important
```

and get `VaultThoughts/games/Boss like a huge wave.md`:

```
---
date: 2026-12-18
topic: "[[games]]"
related:
  - "[[Wave game]]"
important: true
tags:
  - thought
---
A boss like a huge wave, it chases you so you can't brake.
```

"Save this: ..." works too. "What did I write about books?" searches the notes you already have.

## Links and the graph

![Graph of linked thoughts: topics, notes and the threads between them](assets/graph.png)

Every thought links to its topic. Before saving, Claude also searches your earlier thoughts and links the ones that are really about the same thing, even when they sit in another topic.

When three thoughts turn out to be about one project or plan, it makes a thread page for it. That page is the node where the topics meet in the graph.

Already have a pile of notes? Say "connect my thoughts" and it will go through them.

The picture is a sample: topics are white, threads are yellow. In your own graph view, put `path:VaultThoughts` in the filter to see only these notes, and add a group `tag:#thread` to colour the threads.

## Install

Download [vault-thoughts.zip](https://github.com/VanyaKrutoi/obsidian-thoughts/releases/latest/download/vault-thoughts.zip) and upload it in Claude: Plugins, then Add. In Claude Code:

```
/plugin install vault-thoughts --marketplace VanyaKrutoi/obsidian-thoughts
```

Connect Google Drive in Claude, then say "set up VaultThoughts". It will walk you through the rest.

You need Windows or macOS, a Google account and Google Drive for desktop. No Obsidian plugins.

## How it gets there

Claude can't reach files on your computer from the cloud, so it goes through Google Drive. Claude creates the file in a Drive folder called `VaultThoughts`, and Drive for desktop syncs that folder with the same one inside your vault. If the computer is off, the file waits in Drive.

On a phone you'll see the notes once your usual vault sync picks them up.

## What it touches

The plugin is three text files with instructions for Claude. There is no code and no server, and nothing is sent to me.

It reads the `VaultThoughts` folder and creates files there, through your own Google Drive connection. If you give Claude access to the vault folder itself, it can write there directly. The instructions tell it not to edit or delete existing notes and not to save passwords, codes, card numbers or ID numbers.

Topic pages use Bases, so they need Obsidian 1.9 or newer. The notes themselves open in anything.

Versions before 1.2 were called ObsidianThoughts. If you have a folder with that name, it keeps working.

It's an early version. If something doesn't work, [open an issue](https://github.com/VanyaKrutoi/obsidian-thoughts/issues).

[Privacy](PRIVACY.md)

MIT. Not affiliated with Obsidian, Google or Anthropic.
