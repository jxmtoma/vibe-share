# VibeShare for Mac

Share what you built with ChatGPT (Codex) or Claude Code. Friends can read a project on their phones and revisit the same link for updates. Reading a public project requires no account or installation.

[Browse projects](https://vibeshare.jxmtoma.workers.dev/) · [Mac setup guide](https://vibeshare.jxmtoma.workers.dev/setup) · [Download the Mac starter](https://github.com/jxmtoma/vibe-share/releases/latest/download/vibeshare-mac.zip)

## Connect a coding app

1. Install [Node.js](https://nodejs.org/en/download) 22.13 or newer and the coding app you use. ChatGPT for Mac bundles the Codex CLI. Claude users need the Claude Code CLI.
2. In [Releases](https://github.com/jxmtoma/vibe-share/releases/latest), choose **vibeshare-mac.zip** under Assets. The automatic source archives contain only the release documentation. To check the download, save **vibeshare-mac.sha256** alongside the ZIP and run `shasum -a 256 -c vibeshare-mac.sha256` in that folder.
3. Unzip the package somewhere permanent. Open Terminal in the extracted VibeShare folder. Run `node setup.mjs chatgpt`, `node setup.mjs claude` or `node setup.mjs both`.
4. Run `node start.mjs` and keep Terminal open. Restart your coding app and review the plugin hooks in **Settings → Hooks** in ChatGPT or `/hooks` in Claude Code.
5. In a new local coding session, send **Use VibeShare to connect this Mac**. Open the one-time link privately and confirm the connection.
6. In [My sessions](http://localhost:5173/sessions), open **This Mac → Check plugins**, then enable tracking for the apps you want. Choose **Auto-drafts → In the original conversation** to have the coding agent prepare updates.

Tracking is optional and applies to local coding sessions. Regular browser chats are unsupported. Your first draft stays private until you choose to publish it. Public project pages and earlier versions are visible to anyone. The public beta currently requires a builder invitation to publish.

Already paired? Check your plugins before reinstalling. If an update changes a hook, review it again before sending your next message.
