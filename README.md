# Claude Code Setup Guide

A step-by-step guide to setup Claude Code on Linux / MacOS for developers

## Installation

- Make sure you have Node.js installed
```
node -v
npm -v
npx -v
```
- Make sure you have Bun installed
```
bun -v
```
- Run the following command to install Claude Code, or check https://code.claude.com/docs/en/overview
```
curl -fsSL https://claude.ai/install.sh | bash
```

## Configuration

Make sure you have configured the following files:
- [.claude.json](.claude.json)
- [.claude/CLAUDE.md](.claude/CLAUDE.md)
- [.claude/settings.json](.claude/settings.json)

## Extensions

- Install [claude-mem](https://docs.claude-mem.ai/introduction)
```
npx claude-mem install
```
- Install [claude-hud](https://github.com/jarrodwatts/claude-hud), inside Claude Code
```
/plugin marketplace add jarrodwatts/claude-hud
/plugin install claude-hud
/reload-plugins
/hud
```

## Licence

[GNU General Public Licence 3.0](LICENSE)
