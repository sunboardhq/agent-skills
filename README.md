# Sunboard

Sunboard gives your users help inside your own app: an assistant that answers from your docs, a
pointer that walks them through the app one click at a time, and a way to reach your team.

This plugin lets your assistant run Sunboard for you.

## What is in it

- **The Sunboard server.** Your assistant can set up a project, write and import docs, connect
  your app's code, change how the Help widget looks, answer users in Inbox and read what they
  asked. The first time, your browser opens so you can sign in and press Allow.
- **The `sunboard` skill.** What Sunboard is, the order setup goes in, and which steps need you.
- **The `install-sunboard` skill.** Adds Sunboard to your app's code. It runs the `sunboard`
  command line, which writes your keys to the env file so the secret never passes through the
  conversation.

How to connect, what you can ask for and every tool: https://www.sunboardhq.com/mcp/setup

## Install

In Claude Code:

```bash
claude plugin marketplace add sunboardhq/agent-skills
```

```bash
claude plugin install sunboard@sunboard
```

In another coding assistant, the skills alone:

```bash
npx skills add sunboardhq/agent-skills
```

## Try

- "Set up Sunboard for my company."
- "Add Sunboard to this app."
- "What did users ask this week that our docs do not answer?"
