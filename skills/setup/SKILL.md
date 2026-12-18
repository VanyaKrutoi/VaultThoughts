---
name: setup
description: "Sets up VaultThoughts for the first time or fixes it: links a folder in the Obsidian vault with Google Drive and checks that a note arrives. Use when the user says 'set up VaultThoughts', 'настрой VaultThoughts', or when thoughts do not show up in Obsidian."
---

# Set up VaultThoughts

Goal: one folder named `VaultThoughts` inside the Obsidian vault, synced with Google Drive. If the user already has a synced folder named `ObsidianThoughts` from a version before 1.2, keep it: it works the same, and renaming it would break the sync. Speak the user's language, in plain words, one step at a time. First check what already works and skip those steps.

1. **Google Drive in Claude.** If the Google Drive connector is missing, help the user connect it.
2. **Folder in the vault.** If a computer folder with the vault is connected to this session, create `VaultThoughts` at the top of the vault yourself after the user agrees. Otherwise ask them to create it in Obsidian: right-click in the file list, new folder, name `VaultThoughts`.
3. **Google Drive for desktop.** The user gets it from Google's website, if it is not on the computer yet, and signs in with the same Google account that is connected to Claude. This works on Windows and macOS.
4. **Link the folder.** In Google Drive for desktop: settings, folders from your computer, add folder, pick `VaultThoughts` inside the vault, choose "Sync with Google Drive" (not Google Photos). Add only this folder, not the whole vault.
5. **Check.** Find the folder through the connector. It can take a minute to appear. Confirm that `canAddChildren` is true. Then save one real thought with the `save-thought` skill and ask the user whether it showed up in Obsidian.
6. **Claude Duet (optional).** Suggest the user tells Duet once: "Everything I write in this channel is a thought. Save it with VaultThoughts right away."

If the note is in Drive but not in Obsidian: check that Google Drive for desktop is running and not paused, that the account is the same, and that the linked folder is the one inside the vault the user has open.

Notes reach the computer only while it is on. Until then they wait in Drive and are not lost. They reach a phone through whatever the user already uses to sync the vault.
