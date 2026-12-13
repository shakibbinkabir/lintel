# Privacy policy

Lintel is a free, open-source app for Windows 10 and 11. This policy covers the app (version 2.0.0 and later), its installer, the agent relay `lintel-hook` and the optional hardware helper `lintel-hw`. It says what Lintel keeps on your PC, for how long, how to delete it, and what Lintel sends over the network and to whom.

- **Who is responsible:** Shakib Bin Kabir, who maintains Lintel.
- **Questions or requests:** [hello@thisissbk.com](mailto:hello@thisissbk.com), or an issue at [github.com/shakibbinkabir/lintel/issues](https://github.com/shakibbinkabir/lintel/issues).
- **Last changed:** 13 December 2026.

## In short

- Lintel has no account, no server of its own, no analytics and no crash reporting. Nothing Lintel keeps or does is sent to its maintainer.
- What Lintel keeps stays on your PC, in your own Windows user profile.
- Lintel sends data only to a service you turn on or set up, and only what that feature needs. A fresh install with default settings makes no network call.
- You can delete what Lintel keeps: item by item inside each feature, all at once with Reset or Uninstall in Settings, or with the Windows uninstaller. The [last section](#deleting-everything) lists every place, for removal by hand.

## What Lintel keeps on your PC

### Where

| Place | What is there |
|---|---|
| `%APPDATA%\lintel` | Your settings (`settings.json`), settings backups, sounds you picked, your SSH host list. |
| `%LOCALAPPDATA%\lintel` | The program itself; each feature's data in `features\<feature>\`; copies of dropped files in `inbox\`; the agent relay in `bin\`; the weekly recap (`recap.json`); the log (`lintel.log`). |
| `%LOCALAPPDATA%\dev.lintel.app` | The data of the app's web view: WebView2's cache, the island section you used last and the last plan usage reading of Claude. |
| Windows Credential Manager | API keys, tokens and calendar links, as generic credentials whose names end in `.lintel`. |
| Your own folders | Only what you save there: screenshots in `Pictures\Screenshots` (or the folder you chose), screen recordings in `Videos\Lintel`, a settings export in `Documents`, an exported note in `Downloads`, a weekly recap picture in `Pictures`. |

### What, for how long, and how to delete it

| Data | Feature (on by default?) | How long it is kept | How to delete it |
|---|---|---|---|
| Text, links, file paths and pictures you copy, with the program they were copied in and the time | Clipboard (on) | 90 days by default; you can choose 1, 7, 30 or 90 days or no limit. At most 100 entries by default (50 to 500 to choose), 20 MB of text and 128 MB of pictures; past a limit the oldest go first. Pinned entries stay until you unpin or delete them. Copies made in a password manager or a Windows credential prompt, copies made in an app you left out, and text that looks like a key are never kept. A screenshot Lintel puts on the clipboard is kept like any other copy. | Delete an entry, or Clear, in the clipboard section. Settings › Clipboard › Delete the history: "Clear history" (pinned entries stay) or "Delete everything, pinned entries too". |
| Screenshots you take | Capture (on) | Lintel keeps its own copy of the last 12. The copy saved to `Pictures\Screenshots` (on by default; you can choose another folder) is your file. | Remove or Clear in Captures deletes Lintel's copy. Delete the copy in your Pictures folder yourself. |
| Long captures made by scrolling | Editor (on) | Until the next start of the app. | Deleted by the app. |
| Screen recordings, with system sound (and your microphone only if you turn it on) | Recorder (on, records only when you start it) | Your files in `Videos\Lintel`, until you delete them. | Delete the files. |
| The files, text and links you put on the shelf, and files the shelf makes for you (zips, pasted text and pictures, mail attachments) | Shelf (on) | Until you remove them. Lintel never deletes your own files; it only forgets them. | Remove or Clear on the shelf. |
| Copies of files you drop on the island or attach to a chat | Drop (on) | Copies older than 7 days are deleted the next time you drop a file. | Settings › Tools and setup › Reset › "Dropped files". |
| A record of your AI coding agents' turns: the agent, the last part of the project folder's name, start and end times, how many files and lines changed, how many commands ran and questions were asked, and your Allow or Deny answers. Never the commands, paths or prompts themselves. | Weekly recap (on, once you have installed agent hooks) | 12 weeks, and at most 10,000 turns and 10,000 answers. | Settings › General › Weekly recap › "Clear history". Turn off "Keep a history of my coding sessions" to stop recording. |
| Readings of your agent plan's weekly usage (percentage and time) | Agent usage (on) | The current weekly cycle only, at most 500 readings. | Settings › Tools and setup › Reset. |
| For each day, the program files you had in front and for how long, and how often you switched. No window titles. | Screen time (off) | 7 days. | Clear in Screen time. |
| Calendar names and colours, and your reminders. Calendar links are kept in Credential Manager. Events are kept in memory only. | Calendar (on, keeps nothing until you add a calendar or a reminder) | Until you remove them. A reminder you ticked off is forgotten after 30 days. | Remove a calendar (its link goes too). Delete a reminder. |
| How often and when you picked each command bar result (apps, links, files by full path), and your pins | Command bar (off) | The 200 most recent results. | Forget, in the command bar's settings (pins stay). |
| Your notes, and the last 10 note tabs you closed | Notes (on, keeps nothing until you write) | Until you delete them. A closed tab stays among the last 10 closed tabs until newer ones push it out. | Close the tab. Settings › Tools and setup › Reset deletes all notes. |
| Your settings. They can hold details you typed: the weather place, the sender address for mail, links and folders for the command bar, website shortcuts, apps to leave out of the clipboard, SSH host names. | All | Until you change them. | Settings › Tools and setup › Uninstall… › "Your settings", or the Windows uninstaller with "Delete the application data" ticked. |
| Downloaded speech and language models, up to about 3 GB | Dictation, Voice (both off; downloaded only on your click) | Until you remove them. | Remove, for the speech voice and the language model, in Settings › Voice. Settings › Tools and setup › Reset removes all of them. |
| Small records Lintel uses to put things back as they were (microphones it muted, radios it turned off for sleep, your mouse acceleration), and the time of the last update check with the updates already announced | Mixer, Displays, Input tools, Apps | Until the setting is put back, or the next check. | Deleted by the app when the setting is put back. Settings › Tools and setup › Reset removes them all. |
| The log: dated lines such as the app's start and version, names of agent hook events, permission answers (Allow or Deny, with a shortened request number), shortcuts used, windows opened, names of apps you updated or uninstalled through Lintel, and paths of files that could not be read. It never records a song's name or what you said to Voice. | All | Deleted and started again once it passes about 1 MB. | Delete `%LOCALAPPDATA%\lintel\lintel.log`, or uninstall with "Delete the application data" ticked. |

Turning a feature off stops it from collecting, but does not delete what it kept. Use the controls above, or Reset.

### Kept only in memory

These are never written to disk and are gone when the app quits:

- Chat conversations. New chat or turning Chat off also clears them. When chat runs through a command-line agent you installed (such as Claude Code), Lintel starts it with that program's option not to keep the session where it has one. A task started from the chat's task chip is an ordinary session of that program and is kept under its own rules.
- Permission requests waiting for your answer, results fetched from integrations, calendar events, lyrics, and pictures pinned on the screen.
- Notifications read from other apps (Notifications and accessories, off by default).
- What you say to Voice. Dictation writes your audio to a temporary file and deletes it after each phrase.

## Files Lintel changes outside its own folders

- **AI agent settings.** When you install hooks (Settings › Agents), Lintel adds its own entries to that agent's settings file, for example `%USERPROFILE%\.claude\settings.json` for Claude Code. You see the change first and nothing is written before your click. Before each change Lintel saves the file as it was, beside it, as `<file>.bak-<date>-<time>`. Lintel never deletes these backups. The same applies to Claude Code in WSL distributions and on SSH hosts you list; on an SSH host Lintel also adds the folder `~/.lintel`.
- **Registry.** The startup entry (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value `lintel`; off by default). The Explorer entries "Add to Shelf" and its Send To shortcut (off by default; removed when you turn the setting off).
- **An identity package** named `dev.lintel.app`, only if you register it in Settings › Notifications and accessories.

## Deleting your data

1. **Item by item**, with the controls listed in the table above.
2. **All at once, inside the app:** Settings › Tools and setup › Reset or remove. It lists each part with a switch, and removes only what you leave ticked.
   - **Reset…** removes the startup entry, the saved keys of chat and integrations, everything the features keep (the `features` folder, downloaded models included), dropped files, and the agent hooks with the relay. Your settings stay.
   - **Uninstall…** removes the same and your settings folder, then opens Windows' Apps settings so that you can remove the program.
   - Neither removes the weekly recap (clear it in Settings › General), the log, the web view's data, the `.bak` backups of agent settings, the calendar links and the ElevenLabs key (remove those in Calendar and Voice settings), or hooks in WSL and on SSH hosts (remove those in Settings › Agents).
3. **The Windows uninstaller** (Settings › Apps › Installed apps › Lintel › Uninstall):
   - Always removes the program, the startup entry, Lintel's entries in the settings of agents on Windows (with a dated backup of each file), the Explorer entries, the identity package and the relay.
   - With **"Delete the application data"** ticked, it also removes `%APPDATA%\lintel`, `%LOCALAPPDATA%\lintel` (all feature data, the recap, the log, dropped files and models), `%LOCALAPPDATA%\dev.lintel.app`, and the saved keys of chat and integrations. In 2.0.0 four kinds of saved credentials stay behind: the Anthropic gateway token, the Linear key, calendar links and the ElevenLabs key. Remove them as in step 4.
   - An update or a reinstall keeps everything.
   - `winget uninstall ShakibBinKabir.Lintel` runs the uninstaller silently, so the box is not ticked and your data stays. Remove it as in steps 4 to 8.

### Deleting everything

To be sure nothing is left, after uninstalling:

4. Delete the folders `%APPDATA%\lintel`, `%LOCALAPPDATA%\lintel` and `%LOCALAPPDATA%\dev.lintel.app` if they are still there.
5. Open Control Panel › Credential Manager › Windows Credentials, and remove every generic credential whose name ends in `.lintel`.
6. Before uninstalling, remove hooks you installed in WSL distributions or on SSH hosts (Settings › Agents). Afterwards, you can only remove them by hand: the `~/.lintel` folder and Lintel's entries in `~/.claude/settings.json` on that system.
7. Delete the `.bak-<date>-<time>` backups beside your agents' settings files if you do not want them.
8. Delete what you saved yourself in Pictures, Videos, Documents and Downloads, and the folder `%TEMP%\lintel-update` (an installer that Update now downloaded).

## What Lintel sends, and where

This is every host the app can call, what turns the call on, and what is sent.

| Host | Feature | What turns it on | What is sent | On by default |
|---|---|---|---|---|
| lrclib.net | Lyrics | Turning on "Fetch lyrics from LRCLIB" (off by default), then a song playing | The song's title and artist; its album only when the first search finds too many versions | No. The feature is on, but the fetch setting is off. |
| api.open-meteo.com | Weather, Voice | Turning Weather on and choosing a place, or turning on Voice's weather answers | Latitude and longitude of the chosen place | No. Both are off by default. |
| geocoding-api.open-meteo.com | Weather, Voice | Searching for a city in Weather settings, or naming a city to Voice | The city name you typed or said | No. Both are off by default. |
| speed.cloudflare.com | System monitor | Clicking the speed test button | Test downloads and uploads of random data. Nothing about you. | No. Click only. |
| api.github.com | Apps (updates of Lintel) | Answering Yes when Lintel asks once, 45 seconds after its first start, whether to look for new versions; or turning on "Get new versions from the island"; or clicking "Check for updates". Once agreed, at start and every 6 hours. | A plain request for the list of Lintel's releases. No identifier. | No. Nothing is sent before you agree or click. |
| github.com (and GitHub's release file host) | Apps, Voice | Clicking Update now; clicking a Voice download | A plain download request for the installer, or for the speech data and the language model runtime | No. Click only. |
| winget sources (run by winget.exe, not by Lintel) | Apps, Cleaner and uninstaller | Clicking "Check now", a package search, Install, Update, or "uninstall through winget"; or choosing a daily or weekly check | What winget itself sends: your installed package list and search words. Install and Update download installers from each package's publisher. | No. The schedule is off by default. |
| winget sources (run by winget.exe, not by Lintel) | Hardware sensors | Clicking "Install with winget" on the PawnIO row | What winget itself sends to install the package `namazso.PawnIO` | No. Click only, and the feature is off by default. |
| huggingface.co (and its file host) | Dictation, Voice | Clicking a button that downloads a speech or language model | A plain download request for pinned files | No. Both are off by default. |
| Microsoft's online speech recognition, through Windows | Dictation | Choosing the "Windows speech" engine | Your dictated audio may be handled by Microsoft's online speech service, under Windows' own speech privacy settings | No. The default engine runs on this PC. |
| api.anthropic.com, or the gateway address you entered | Chat, Voice | Saving an Anthropic API key (or a gateway address and its token), then sending a message or listing models; for Voice, turning on its Claude switch | Your key (or the gateway's token), your messages, the context you chose (attached text, files, a window or a screenshot), and an instruction that includes the first name of your Windows account. With "Today's agenda" on, today's calendar events. Results of MCP tools you allowed. Anthropic may search the web to answer. For Voice: your question as text, up to three earlier exchanges and the part of the app's state it asks about. | No. Needs a saved key. |
| api.openai.com | Chat | Saving an OpenAI API key, then sending a message or listing models | Your key, your messages, the context you chose and the same instruction | No. Needs a saved key. |
| generativelanguage.googleapis.com | Chat, Voice | Saving a Google API key, then sending a message or listing models; for Voice, turning on its free online model | Your key, your messages, the context you chose and the same instruction; for Voice, as above | No. Needs a saved key. |
| openrouter.ai | Chat, Voice | Saving an OpenRouter API key, then sending a message or listing models; for Voice, turning on its free online model | Your key, your messages, the context you chose and the same instruction; for Voice, as above | No. Needs a saved key. |
| The address you entered (OpenAI-compatible server) | Chat | Entering an address and key in Settings | Your key (only to that address), your messages and context | No. Needs an address. |
| The address you entered (Ollama or LM Studio; usual address 127.0.0.1) | Chat | Choosing the server, then sending a message or listing models | Your messages and context | No. Needs a choice in Settings. |
| 127.0.0.1 on local ports | Chat | Opening the chat model list (looks for a local model server) | A model list request. It stays on this PC. | No. |
| Whatever an MCP server you switched on reaches | Chat | Switching on, in Settings › Chat, a server found in another app's settings | Lintel starts that program on your PC; what it sends is up to the program (a command such as `npx` downloads from npm). Each tool call needs your click, and its result goes to the chat provider. | No. Every server is off. |
| api.github.com | Integrations (GitHub) | Saving a GitHub token, or turning on "Use the gh login" (off by default) | Your token, and requests for your pull requests, review requests and checks, the repositories and branches of up to 5 folders your agent sessions work in, the repositories you watch and your contribution calendar | No. Needs a token. |
| The GitLab or Gitea address you entered | Integrations (GitHub card) | Saving the address and its token | Your token, and requests for your account, merge or pull requests with their pipelines, review requests and recent projects | No. Needs both. |
| api.linear.app | Integrations (Linear) | Saving a Linear key | Your key and a request for your inbox notifications | No. Needs a key. |
| api.stripe.com | Integrations (Stripe) | Saving a Stripe key | Your key and a read request for balance and charges | No. Needs a key. |
| api.vercel.com | Integrations (Vercel) | Saving a Vercel token | Your token and a read request for deployments | No. Needs a token. |
| api.resend.com | Integrations (Resend), Chat (send by email) | Saving a Resend key. Sending mail also needs your click. | Your key. For mail: the recipient, subject, text and attached file you chose. | No. Needs a key. |
| api.notion.com | Integrations (Notion) | Saving a Notion key | Your key and a search request | No. Needs a key. |
| api.cal.com | Integrations (Cal.com) | Saving a Cal.com key | Your key and a request for upcoming bookings | No. Needs a key. |
| The address you entered (n8n) | Integrations (n8n) | Saving an n8n address and API key | Your key (only to that address) and a read request | No. Needs both. |
| The address you entered (calendar link) | Calendar | Adding a calendar link in Calendar settings | A plain request for the .ics file. The link is stored in Credential Manager. | No. Needs a link. |
| api.elevenlabs.io | Voice | Turning on the ElevenLabs voice and saving its key | Your key, and each sentence Voice speaks, as text | No. |
| en.wikipedia.org | Voice | Turning on Voice's look-up switch | Up to 100 characters of your question | No. |
| OpenAI, through the Codex program you installed | Agents (Codex plan) | Turning on "Show Codex plan in the notch" | Lintel starts `codex app-server`, which asks for your plan's limits with your own Codex sign-in | No. |
| SSH hosts you listed, through your own `ssh.exe` | Agents › SSH hosts | Adding a host | Lintel connects with your SSH settings, reads Claude Code's settings there, changes them after your click, and keeps a tunnel open that carries hook events and your answers | No. The list is empty. |

### Before you configure anything

On a fresh install with default settings, Lintel makes no call to any host.

- Lyrics: the feature is on, but the "fetch" setting is off, so no request is made, even while a song plays.
- Updates: Lintel asks once, 45 seconds after its first start, whether to look for new versions. Nothing is sent unless you answer Yes.
- Apps: the winget schedule is off. A scan or search runs only on your click.
- Weather, Dictation, Voice, Hardware sensors: off by default.
- Speed test: runs only on a click.
- Integrations: every poller returns at once when no key is saved. Without a key there is no request.
- Chat: needs a saved key, a chosen server or your click. Model lists, favicons and cover art are not fetched from the web. Album art comes from Windows, and the chat window scan only talks to this PC. No MCP server is on.
- Agents: the Codex plan is off and the SSH host list is empty.

If you use a command-line agent for chat (such as Claude Code), that program makes its own calls. Lintel does not control them.

## Data you send to services you set up

When you set up a service (an AI provider, GitHub, Linear, Stripe, ElevenLabs and the others above), what Lintel sends goes to that service under your own account and under that service's terms and privacy policy. That service, not Lintel, decides how long it keeps the data and how you can have it deleted. Lintel keeps no copy on any server, and cannot delete anything a service holds.

- **To stop sending:** remove the key in Settings, or turn the feature off. This stops new requests. It does not delete what the service already has.
- **To stop a key from working:** revoke it in the service's own dashboard.
- **To have your data deleted there:** use the service's own controls, or ask the service.

The privacy policies of the services Lintel can call: [Anthropic](https://www.anthropic.com/legal/privacy), [OpenAI](https://openai.com/policies/privacy-policy/), [Google](https://policies.google.com/privacy) (and the [Gemini API terms](https://ai.google.dev/gemini-api/terms)), [OpenRouter](https://openrouter.ai/privacy), [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), [GitLab](https://about.gitlab.com/privacy/), [Linear](https://linear.app/privacy), [Stripe](https://stripe.com/privacy), [Vercel](https://vercel.com/legal/privacy-policy), [Resend](https://resend.com/legal/privacy-policy), [Notion](https://www.notion.so/privacy), [Cal.com](https://cal.com/privacy), [ElevenLabs](https://elevenlabs.io/privacy-policy), [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy), [Open-Meteo](https://open-meteo.com/en/terms), [Cloudflare](https://www.cloudflare.com/privacypolicy/), [Hugging Face](https://huggingface.co/privacy) and [Microsoft](https://go.microsoft.com/fwlink/?LinkId=521839). For a server you run yourself (n8n, Gitea, an OpenAI-compatible server, Ollama, LM Studio) or a calendar link, the rules are those of whoever runs it.

## No telemetry

Lintel has no analytics, no crash reporting and no usage counters. The code has no such client and no dependency for it. The speech engine of Dictation and Voice says its own telemetry is on unless told otherwise, so Lintel starts it with `NEEDLE_TELEMETRY=0` and `DO_NOT_TRACK=1`. The log records only that a lyrics lookup happened, never the song.

## Where keys are kept

API keys, tokens and calendar links are stored in Windows Credential Manager through the `keyring` crate, as generic credentials whose names end in `.lintel`. They are not written to disk or to git. The settings window can ask only whether a key exists. A key is sent only to the one host it belongs to, and redirects are not followed for requests that carry a key. A settings export leaves the keys out.

Links that open in your browser on a click (for example the integration dashboards, a GitHub profile, release notes and website shortcuts in the command bar) are not calls made by Lintel.

## Changes to this policy

Changes are made in this file. Its full history is in the [repository](https://github.com/shakibbinkabir/lintel/commits/main/docs/PRIVACY.md), and the date at the top says when it last changed.
