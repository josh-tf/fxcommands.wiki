# FXCommands Troubleshooting Guide

Based on common issues and discussions, this guide addresses frequent issues you may encounter.

## 1. Button Press Results in Grey Logo/Error and No In-Game Action

**Issue:** Pressing a Stream Deck button displays a grey logo/error, and no command executes in-game.

**Possible Causes and Solutions:**

- **Plugin Not Recognised by Stream Deck:**
  - Ensure the fxcommands plugin is correctly installed. Reinstall the plugin if necessary. See [How to Install and Uninstall Stream Deck Plugins](https://help.elgato.com/hc/en-us/articles/11434818801293-Elgato-Stream-Deck-How-to-Install-and-Uninstall-Stream-Deck-Plugins) for more info.

- **Command Configuration Issues:**
  - Verify that the command assigned to the button is correctly formatted and recognised by the game, test manually in the in-game console to confirm.

- **Stream Deck Software Update:**
  - Ensure your Stream Deck software is up-to-date, as outdated software may cause compatibility issues.

## 2. Commands Require Multiple Button Presses to Execute

**Issue:** A command only executes after pressing the assigned button twice (or multiple times).

**Possible Causes and Solutions:**

- **Button Action Type:**
  - Ensure the button is set to a 'Press' action rather than a 'Toggle' or multi-stage action.

- **Plugin Response Delay:**
  - Check for any delays or performance issues within the Stream Deck software that might cause slow plugin responses, and confirm no bottleneck issues with the game due to poorly optimised servers (high CPU usage, etc).

## 3. Commands Not Functioning Properly

**Issue:** Commands like `me` do not execute as expected.

**Possible Causes and Solutions:**

- **Command Syntax:**
  - Ensure the commands are correctly formatted. For example, use `me [action]`, in some cases prefixing the command with a `;` will function as a workaround.
  - Some servers register or process command arguments in different ways which can cause issues with the plugin.

## 4. Plugin Not Working After Stream Deck Update

**Issue:** The plugin stops working following a Stream Deck software update.

**Possible Causes and Solutions:**

- **Compatibility Issues:**
  - The latest Stream Deck update may have introduced changes affecting plugin compatibility. Check the issues section for any updates or patches addressing this issue.

- **Plugin Reinstallation:**
  - Try uninstalling and reinstalling the plugin to ensure it integrates correctly with the updated Stream Deck software. See [How to Install and Uninstall Stream Deck Plugins](https://help.elgato.com/hc/en-us/articles/11434818801293-Elgato-Stream-Deck-How-to-Install-and-Uninstall-Stream-Deck-Plugins) for more info.