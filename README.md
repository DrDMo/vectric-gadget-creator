# Vectric Gadget Creator — Claude Code Skill

A [Claude Code](https://claude.ai/code) skill that scaffolds a complete, ready-to-install Vectric gadget (Lua + HTML dialog) for **VCarve Pro** or **Aspire** from a plain-language description.

## What it does

Invoke the skill with a description of your gadget idea and it generates:

- A complete `.lua` gadget file with a working HTML dialog, field bindings, button handlers, unit-aware geometry helpers, and layer management
- An `INSTALL.txt` with installation instructions

## Installation

1. Copy the `vectric-gadget-creator` folder into your Claude Code skills directory:
   - **Windows:** `%USERPROFILE%\.claude\skills\`
   - **Mac/Linux:** `~/.claude/skills/`

2. Restart Claude Code (or reload the window).

## Usage

In any Claude Code session:

```
/vectric-gadget-creator a gadget that lays out shelf pin hole patterns
```

Or just describe what you want and Claude will invoke the skill automatically.

## What gets generated

- Embedded HTML dialog with Vectric's standard card/grid layout and color palette
- All inputs bound with `AddTextField`, `AddDoubleField`, `AddCheckBox`, `AddDropDownList`
- Button handlers wired via the `OnLuaButton_<Name>` convention
- Unit-aware helpers (`from_inch()`) so the gadget works in both inch and mm jobs
- Layer management and geometry scaffolding
- `pcall` error handling throughout
- Ready-to-install folder structure

## Requirements

- [Claude Code](https://claude.ai/code)
- VCarve Pro or Aspire (any recent version)
