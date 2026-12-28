---
name: connect-thoughts
description: "Goes through the thoughts already saved in VaultThoughts and connects them with thread pages, so related ideas join up in the Obsidian graph. Use when the user says 'connect my thoughts', 'find links between my notes', 'what keeps coming up', 'подбей темы', 'свяжи мысли', 'найди связи', or 'что у меня повторяется'."
---

# Connect saved thoughts

Find what the user keeps returning to and make it visible in the graph. Write in the user's language. Layout, thread page format and file rules are in the `save-thought` skill of this plugin; read it first.

1. Find the `VaultThoughts` folder (`ObsidianThoughts` in setups made before version 1.2) and list every note in it: `'<folder id>' in ancestors and mimeType != 'application/vnd.google-apps.folder'`, with `pageSize` 100, until the answer says there are no more pages. Read the thoughts. With more than about 150, take the newest 150 and say so.
2. Look for threads: one specific project, plan, person, book or question that runs through several thoughts. Three thoughts make a thread. Two are enough when they sit in different topics and one clearly builds on the other, because that joins two clusters.
3. Skip what a topic page already covers. "Everything about games" is a topic, not a thread. Do not force links: a few true threads beat many vague ones.
4. Create a page for each new thread. If a thread page already exists and older thoughts are missing from it, tell the user which ones. Do not create a second page.
5. Only create files. Never change, move or delete existing notes.

Answer briefly: the threads you made, with the thoughts in each, and then anything that needs the user's hand, such as two topics that mean the same. If there is nothing worth connecting, say that and create nothing.
