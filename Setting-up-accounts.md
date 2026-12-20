# Setting up accounts

Menuki reuses the logins your AI tools already keep on your Mac. It never asks for your password.

## Claude Code

1. **Sign in to Claude Code.** Run `claude` in Terminal and log in with `/login`.
2. **Allow Keychain access.** The first time Menuki checks your usage, macOS asks whether `security` may use "Claude Code-credentials". Enter your Mac password and click **Always Allow**.

## Codex (ChatGPT)

1. **Sign in to Codex.** Run `codex login` and sign in with your ChatGPT account.
2. **Add the account** if Menuki didn't find it on its own: in **Settings → Accounts**, click **Add Account**, set **Service** to Codex (ChatGPT) and pick the login.

## More than one account of the same service

A personal and a work Claude account, or two ChatGPT accounts, can sit side by side. Each account needs its own login folder, so you sign in once per account. Your first account keeps using `claude` and `codex` as before.

### Another Claude account

1. Add a shortcut to `~/.zshrc`:
   ```sh
   alias claude-work='CLAUDE_CONFIG_DIR=$HOME/.claude-work claude'
   ```
2. Open a new Terminal window, run `claude-work` and sign in to the other account with `/login`.
3. In Menuki, open **Settings → Accounts**, click **Add Account** and pick `~/.claude-work`. Menuki shows each folder with the email signed in there.

### Another ChatGPT (Codex) account

1. Add a shortcut to `~/.zshrc`:
   ```sh
   alias codex-work='CODEX_HOME=$HOME/.codex-work codex'
   ```
2. Open a new Terminal window and run `codex-work login`.
3. In Menuki, open **Settings → Accounts**, click **Add Account**, set **Service** to Codex (ChatGPT) and pick `~/.codex-work`.

For a third account, do the same with another name, like `claude-team` and `~/.claude-team`.

## After you change logins

Signed in to a different account, or added a login folder? Click **Refresh** in **Settings → Accounts**. Menuki rereads every login and checks usage again, no restart needed.

In **Settings → Accounts** you can also drag accounts to reorder them, and give each one a label and color. See [[Using Menuki]].
