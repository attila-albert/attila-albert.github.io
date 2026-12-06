---
layout: default
title: "A Claude Code IDE setup for Neovim: claudecode.nvim, diffs you accept with :w, and the fixes when it won't connect"
description: "Anthropic ships Claude Code extensions for VS Code and JetBrains. If you live in Neovim, you don't have to give up the parts that make those extensions use"
---

# A Claude Code IDE setup for Neovim: claudecode.nvim, diffs you accept with :w, and the fixes when it won't connect

*By Daniel Okafor, NBT*

Anthropic ships Claude Code extensions for VS Code and JetBrains. If you live in Neovim, you don't have to give up the parts that make those extensions useful: Claude seeing your current selection, sending a file with a keypress, and reviewing each proposed change in a real diff before it lands. A plugin called claudecode.nvim gives Neovim the same connection.

This guide walks through installing it with lazy.nvim, the everyday commands, the diff workflow, and what to check when Claude doesn't see your editor. It's based on the plugin's README on GitHub (coder/claudecode.nvim), read on 2026-12-06. It's a community plugin under the MIT licence, published under the Coder organisation on GitHub, not by Anthropic.

## How it works, in one paragraph

The README describes it as a pure Lua implementation of the WebSocket-based MCP protocol that the official VS Code and JetBrains extensions use. When it starts, it opens a WebSocket server on a random port bound to `127.0.0.1` and writes a lock file to `~/.claude/ide/<port>.lock` (or under `$CLAUDE_CONFIG_DIR/ide/` if that variable is set). Claude Code finds the lock file and connects. A connection has to present a token that matches the lock file, so another program on the machine can't just attach.

Knowing this makes troubleshooting much easier: no lock file, no connection.

## Requirements

- Neovim 0.8.0 or newer.
- The Claude Code CLI installed and signed in.
- folke/snacks.nvim, listed for enhanced terminal support.

## Step 1: install with lazy.nvim

A trimmed version of the README's spec:

```lua
{
  "coder/claudecode.nvim",
  dependencies = { "folke/snacks.nvim" },
  config = true,
  keys = {
    { "<leader>a",  nil, desc = "AI/Claude Code" },
    { "<leader>ac", "<cmd>ClaudeCode<cr>", desc = "Toggle Claude" },
    { "<leader>af", "<cmd>ClaudeCodeFocus<cr>", desc = "Focus Claude" },
    { "<leader>ar", "<cmd>ClaudeCode --resume<cr>", desc = "Resume Claude" },
    { "<leader>aC", "<cmd>ClaudeCode --continue<cr>", desc = "Continue Claude" },
    { "<leader>am", "<cmd>ClaudeCodeSelectModel<cr>", desc = "Select model" },
    { "<leader>ab", "<cmd>ClaudeCodeAdd %<cr>", desc = "Add current buffer" },
    { "<leader>as", "<cmd>ClaudeCodeSend<cr>", mode = "v", desc = "Send to Claude" },
    { "<leader>aa", "<cmd>ClaudeCodeDiffAccept<cr>", desc = "Accept diff" },
    { "<leader>ad", "<cmd>ClaudeCodeDiffDeny<cr>", desc = "Deny diff" },
  },
}
```

The full README version also lists the commands under `cmd` so they exist before any key is pressed, and adds `<leader>as` in file-explorer buffers (NvimTree, neo-tree, oil, mini.files, netrw, snacks picker) to add the file under the cursor.

Restart Neovim, then run `:checkhealth claudecode`. It checks the CLI, the server, the lock file and the connection.

## Step 2: the everyday commands

- `:ClaudeCode` (`<leader>ac`): open or close the Claude terminal.
- `:ClaudeCodeFocus` (`<leader>af`): jump to the Claude terminal, opening it if needed.
- `:ClaudeCodeAdd <file> [start] [end]`: add a file, optionally a line range. `<leader>ab` adds the current buffer.
- `:ClaudeCodeSend` (`<leader>as` in visual mode): send the selection.
- `:ClaudeCodeSelectModel` (`<leader>am`): pick a model and open the terminal.
- `<leader>ar` and `<leader>aC`: start Claude with `--resume` or `--continue`.

A good first loop: select the function you want changed, press `<leader>as`, then type in the Claude terminal what you want done with "the selected code". Claude gets the exact lines, not your description of them.

## Step 3: review changes as Neovim diffs

This is the reason to set up the integration at all. When Claude proposes an edit, it opens in a native Neovim diff view. In the proposal buffer:

- **Accept:** `:w` or `:ClaudeCodeDiffAccept` (`<leader>aa`).
- **Reject:** `:q` or `:ClaudeCodeDiffDeny` (`<leader>ad`).

You can edit Claude's suggestion in the buffer before accepting, so a near-miss becomes a small fix instead of a rejection and a new prompt. Diffs close by themselves when the Claude session that opened them disconnects. One edge case from the README: a diff accepted with `:w` stays open until Claude writes the file; if the session exits first, `:ClaudeCodeCloseAllDiffs` cleans up.

## Step 4: or keep Claude in a separate terminal

If you'd rather run Claude in its own terminal window or tmux pane, set the plugin's terminal provider option to `provider = "none"` (the README's configuration section shows where it goes in `opts`). The plugin then opens no windows. Start Claude yourself with `claude --ide`, or run `claude` and choose your editor with the `/ide` command. Selections, file adds and diffs still flow through the lock-file connection.

## Step 5: when Claude doesn't see Neovim

Work through these in order:

1. **Run `:checkhealth claudecode`.** It tells you which part is missing.
2. **Run `:ClaudeCodeStatus`** and check that a lock file exists in `~/.claude/ide/`. If you set `CLAUDE_CONFIG_DIR` in one shell but not the other, Neovim and Claude are looking in different folders.
3. **Check which `claude` it starts.** For the native installer, run `claude doctor` and `which claude`, then set `terminal_cmd` in the plugin options to that path. For an older local install, the README suggests `terminal_cmd = "~/.claude/local/claude"`.
4. **Terminal acting strangely with snacks.nvim?** Try `provider = "native"`.
5. **Still stuck?** Set `log_level = "debug"` in `opts` and read the log.

## Is it worth it?

If you only ever chat with Claude about code in a terminal, you don't need this. If you want to point at exact lines and approve each edit the way VS Code users do, it closes most of the gap in about ten minutes of setup. A fair test: ask Claude to rename a function used in three files and review the three diffs with `:w` and `:q`. If that feels natural, keep it.

For how Neovim compares with the other ways to run Claude Code with a visual interface, see our roundup of [Claude Code IDE and GUI options](https://www.ninjabuilder.app/blog/claude-code-gui-apps-compared).

*Sources, checked 2026-12-06: coder/claudecode.nvim README on GitHub (requirements, installation, commands, diff handling, external terminal, troubleshooting, protocol).*
