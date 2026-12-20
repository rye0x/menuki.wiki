# Troubleshooting

## What Menuki's messages mean

| Menuki says | What to do |
| --- | --- |
| No Claude Code login | That folder was never signed in. Open Claude Code with it and log in, or pick another login. |
| Keychain access was denied | Quit and reopen Menuki, then click **Always Allow** when macOS asks. |
| No Codex login | Run `codex login` for that folder, or pick another login. |
| Login expired | Open Claude Code, or run `codex`, for that account once. Menuki picks up the renewed login. |
| Rate limited | The service limits how often usage can be checked. Menuki waits and tries again on its own. |

## Other problems

**macOS says Menuki can't be opened.** It isn't signed with an Apple developer certificate yet. See [[Installation]] for the one-time **Open Anyway** step.

**I signed in to another account but Menuki shows the old one.** Click **Refresh** in **Settings → Accounts**.

**My second Claude account doesn't show up.** It needs its own login folder. See [[Setting up accounts]].

## Still stuck?

[Open an issue](https://github.com/rye0x/menuki/issues) and say what Menuki shows, your macOS version and which services you use.
