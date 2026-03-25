# Troubleshooting Guide

This guide covers common issues and solutions for FXCommands. If your issue isn't listed here, please [open a GitHub Issue](https://github.com/josh-tf/fxcommands/issues).

---

## Button Shows Grey Alert Icon (No Command Sent)

When you press a button and see a grey/warning flash, it means the plugin failed to send the command to the game client.

![Alert icon on a Stream Deck button](images/sd-alert-icon.png)

### Game is not running

FXCommands connects to the FiveM/RedM client console on `localhost:29200`. The game **must be running** on the same PC for commands to work.

- Launch FiveM or RedM and connect to a server before pressing buttons
- The plugin will automatically reconnect when the game becomes available

### Firewall or antivirus blocking the connection

Some security software may block local TCP connections on port `29200`.

- Add an exception for Stream Deck or the FXCommands plugin in your firewall/antivirus
- The connection is **local only** (`127.0.0.1`) and does not access the internet

### Plugin not installed correctly

- Verify FXCommands appears in the Stream Deck actions list
- Try reinstalling: download the `.streamDeckPlugin` file from the [latest release](https://github.com/josh-tf/fxcommands/releases/latest) and double-click to install
- See [How to Install and Uninstall Stream Deck Plugins](https://help.elgato.com/hc/en-us/articles/11434818801293-Elgato-Stream-Deck-How-to-Install-and-Uninstall-Stream-Deck-Plugins) for more info

### Stream Deck software is outdated

FXCommands requires **Stream Deck 6.9** or later. Ensure your software is up to date.

---

## Commands Require Multiple Presses to Execute

### Multiple stages are configured

If your button has more than one stage configured, it will cycle through them with each press. You may have accidentally set the **Number of States** to more than 1.

- Open the button settings in Stream Deck
- Under **Advanced Options**, confirm **Number of States** is set to `1` if you only need a single command
- If you do want multiple stages, note that the button cycles: Stage 0 &rarr; Stage 1 &rarr; ... &rarr; back to Stage 0

### Command is on the wrong action type

If your command is in the **On Release** field but you expect it to fire on press (or vice versa), it may seem like extra presses are needed.

- Check that your command is in the correct field (**On Press** or **On Release**)
- If in doubt, place your command in **On Press** and leave **On Release** empty

### Performance or connection delay

In rare cases, a slow or heavily loaded game server may delay command processing.

- Test the command manually in the FiveM/RedM in-game console (`F8`) to confirm it works
- Check for high CPU usage on the game or Stream Deck processes

---

## Commands Not Working as Expected

### Command syntax issues

Commands are sent exactly as entered to the FiveM/RedM console. Ensure the command is valid by testing it in the in-game console (`F8`) first.

- Use the correct format, e.g. `me [action]` or `e [emote]`
- Some server frameworks register commands differently - if a command doesn't work, try prefixing it with `/` (e.g. `/me action`) as some servers require it

### Chained command issues

A single `;` chains commands natively in FiveM (both run in the same console submission). If chained commands aren't working:

- Ensure you're using a **single** semicolon: `e sit;me relaxes on the ground`
- Do **not** add spaces around the `;` - use `cmd1;cmd2`, not `cmd1 ; cmd2`
- Note that chained commands run almost simultaneously - if you need a pause between them, use delayed syntax instead (see below)

### Delayed command syntax issues

The delay syntax allows pauses between commands. Common mistakes:

| Syntax | Meaning |
|--------|---------|
| `;` | Chain commands (no delay, passed to FiveM) |
| `;;` | 500ms default delay between commands |
| `{500ms}` | Custom delay of 500ms |

**Common mistakes:**
- Using `{500}` instead of `{500ms}` - the `ms` suffix is **required**
- Using `;;` when you meant `;` (or vice versa)
- Forgetting that `;;` is a delay, not a double-chain

**Examples:**
```
e think;me thinking;{2000ms};e c     -- emote, /me, wait 2s, cancel
me sits;;me stands up                -- /me, wait 500ms, /me
e sit;me relaxes on the ground       -- emote + /me (no delay)
```

---

## Button Stuck on Wrong Stage

If a multi-stage button appears stuck or isn't cycling correctly:

- The stage advances on **key release**, not key press
- If you reduced the number of states after already cycling through them, the button may appear stuck until it wraps back around
- To reset: set **Number of States** to `1`, press the button once, then set it back to your desired number of states

---

## Plugin Not Working After Stream Deck Update

Stream Deck software updates can occasionally affect plugin compatibility.

1. Check the [issues page](https://github.com/josh-tf/fxcommands/issues) for known compatibility problems
2. Try reinstalling the plugin:
   - Download the latest `.streamDeckPlugin` file from the [releases page](https://github.com/josh-tf/fxcommands/releases/latest)
   - Double-click to install (this will replace the existing version)
3. Restart the Stream Deck software after reinstalling

> **Note:** If you installed from the Elgato Marketplace, the version there may be outdated. Install manually from the [latest release](https://github.com/josh-tf/fxcommands/releases/latest) to get the most recent version.

---

## FiveM vs RedM

FXCommands works with **both FiveM and RedM**. Both games use the same console protocol on port `29200`. No additional configuration is needed - just ensure the game is running on the same PC.

---

## Viewing Logs

If you need to diagnose an issue further, Stream Deck plugin logs can be found at:

- **Windows:** `%appdata%\Elgato\StreamDeck\logs`
- **macOS:** `~/Library/Logs/ElgatoStreamDeck`

Look for log entries from `FXCommandAction` or `ConnectionManager` for connection and command details.

---

## Still Need Help?

If none of the above resolves your issue:

1. Check the [open issues](https://github.com/josh-tf/fxcommands/issues) to see if it's already reported
2. [Open a new issue](https://github.com/josh-tf/fxcommands/issues/new) with:
   - Your Stream Deck software version
   - Your FXCommands plugin version
   - The game you're using (FiveM or RedM)
   - What you expected vs what happened
   - Any relevant log output
