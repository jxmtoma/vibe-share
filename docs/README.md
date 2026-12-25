# VibeShare for Mac

Turn a local coding session into a project update. Friends can open your link on their phones and return to it for later versions. Reading a public project requires no account or installation.

## Connect Codex or Claude Code

1. Open [Set up on Mac](https://vibeshare.jxmtoma.workers.dev/setup) and choose **Copy setup prompt**.
2. Paste it into a local Codex or Claude Code session on your Mac. The agent checks for an existing installation, verifies the download if needed, installs the plugin and starts VibeShare. To connect both apps, use the prompt once in each.
3. Review the hooks in **Settings → Hooks** in ChatGPT or `/hooks` in Claude Code. If asked to restart, start a new coding session and send **Use VibeShare to connect this Mac**.
4. Open the private pairing link and choose **Connect this browser**. Go to [My sessions](http://localhost:5173/sessions) and use **This Mac → Check plugins**. Enable tracking for the apps you choose.

## Publish once and keep the same link

1. Under **This Mac**, turn on **Auto-drafts** and set **Post writer** to **In the original conversation**. For automatic updates, also turn on **Auto-publish updates**. Review the audience notice before enabling it.
2. Finish a task in a new local coding session. Review the draft in **My sessions** and publish it locally.
3. Choose **Share → Review online** on that post. Use your builder invitation or sign in. In that same tab, check **Automatically publish future session updates** if you want new summaries to appear on your public page. Confirm public sharing and publish.
4. Keep VibeShare running and continue the same session. The next completed task that produces a summary updates that link. Friends can open earlier versions in history.

With automatic publishing on, Claude Code plugin 0.4.5 or later can ask Claude once to check for a missed summary after file edits. This may use one extra model step in the same conversation. Only saved summaries update the page.

Anyone can see the public page and its history. Leave the automatic option unchecked for a one-time copy. To stop ongoing updates, open **Edit** on the project.

[Browse projects](https://vibeshare.jxmtoma.workers.dev/) · [Mac setup and manual installation](https://vibeshare.jxmtoma.workers.dev/setup) · [Releases and checksums](https://github.com/jxmtoma/vibe-share/releases/latest)
