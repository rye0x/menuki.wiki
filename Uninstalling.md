# Uninstalling

1. Quit Menuki.
2. Move Menuki from Applications to the Trash.
3. Remove its settings in Terminal:
   ```sh
   defaults delete io.github.rye0x.menuki
   ```
   If you used Menuki while it was called Tokki, remove those too:
   ```sh
   defaults delete io.github.rye0x.tokki
   ```
4. If Menuki opened at login, remove it in **System Settings → General → Login Items**.

Your Claude Code and Codex logins and history are not touched.
