# PI Agent routines

[PI Agent for Android](https://play.google.com/store/apps/details?id=com.piagent.app) uses [routines-v1.json](./routines-v1.json) for its default writing instructions. The app includes a complete offline copy. You can use the bundled instructions even if GitHub is unreachable. The AI and some content readers still require an internet connection.

## What’s included

| Trigger | Default action |
| --- | --- |
| Share an X post | Draft a reply and return to the source app |
| Send a pasted X link in Answer | Draft a reply and reopen the source |
| Share an X trend | Write a post |
| Share a TikTok video, Instagram post, Facebook post or LinkedIn post | Draft a comment and return to the source app |
| Share a Quora question | Write a three-paragraph answer |
| Share an article | Write a post |

The file contains nine built-in routines and five additional templates for optional triggers. An entry with `builtIn: false` does not start automatically on a fresh install. User preferences, personalized instructions, accounts and conversation data stay outside this repository.

## Publishing an instruction change

1. Edit the relevant `instructions` field in `routines-v1.json`. Use a nonempty string of up to 2,000 characters per routine.
2. Increase the top-level integer `revision`. Keep `schema`, `minBuild`, routine IDs, trigger definitions, actions and other fields unchanged for this version.
3. Review the diff, validate the JSON and merge into `main`. Keep the UTF-8 file under 64 KiB. Anyone can read it.
4. Compatible apps check for updates in the background on startup, resume or opening Routines, normally at most once every six hours. Failed checks can retry after 15 minutes. A valid update takes effect when the app is idle. Check the revision under Routines.

To reverse a change, publish the earlier instructions with a higher revision. PI Agent keeps the latest valid compatible package when it encounters a malformed, older or incompatible update. Personal edits take priority.

Version 1 supports prompt updates for existing routines. New tools, triggers, website readers, market research logic and changes to what the app can do require Android changes. The package contains no executable code.
