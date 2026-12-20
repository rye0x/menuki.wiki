# Privacy

Menuki is local first: everything it knows stays on your Mac. The same points are in **Settings → Privacy**.

- **Only the services you add are contacted.** To check your limits, Menuki asks each AI service for your usage, using the login you already use there. There is no Menuki server, no account, no analytics, no tracking and no crash reporting.
- **Update checks.** Once a day Menuki asks GitHub for the number of its latest release. Nothing about you or your usage is sent. Turn it off in **Settings → General → Check for updates**.
- **Logins stay where they are.** Menuki reads each tool's login where the tool keeps it, such as Claude Code's in your macOS Keychain or Codex's `auth.json`. It never copies, stores or sends them anywhere else.
- **What Menuki saves.** Your accounts' names, labels, colors and folder paths, and your preferences. No passwords, tokens, emails or usage history.
- **Stats are read, never uploaded.** The 7-day stats come from your tools' own history files and are added up in memory.
- **Notifications stay on your Mac.** They're local macOS notifications.

The full version is in [docs/PRIVACY.md](https://github.com/rye0x/menuki/blob/main/docs/PRIVACY.md), and every network request is in the code under [`Sources/Providers/`](https://github.com/rye0x/menuki/tree/main/Sources/Providers) and [`Sources/Updates/`](https://github.com/rye0x/menuki/tree/main/Sources/Updates).
