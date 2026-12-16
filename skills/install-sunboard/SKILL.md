---
name: install-sunboard
description: "Use when the person asks to install, add or set up Sunboard, the Sunboard widget or `@sunboard/react` in their app's code, and the code is open with a terminal. Runs the `sunboard` command line to write the project's keys to the env file, then adds the Sunboard component and the user token made on the server."
license: MIT
---

# Install Sunboard in an app

The `sunboard` command line writes the project's keys to the app's env file, so the identity
secret never passes through this conversation. You then edit the code by the steps it prints.

## Steps

1. From the app's folder, run:

   ```bash
   npx -y sunboard@1.0.0 init
   ```

   It prints JSON. On an error it prints `{"error": "..."}` and exits with 1. The sentence says
   what to pass or run next.

2. If the error starts with `Not signed in` and `SUNBOARD_API_KEY` is not set, run `npx -y sunboard@1.0.0 login`. It opens the person's browser. Tell
   them to sign in and press Allow, wait for the command to end, then run `init` again.

3. If the error names several projects, ask the person which one and pass `--project <id>`. If it
   cannot tell the front end, pass `--frontend` with `nextjs`, `react-router`, `tanstack` or `vite`.

4. Read `secret.state` in the answer:
   - `written` or `kept`: the secret is in the env file. Go on.
   - `skipped`: read `secret.why` to the person and go on with the other steps. The app will not
     connect until the secret is there.

5. Do what `steps` says, in order. It is written for this app's front end and already leaves out
   what the command line did.

6. Run the project's type check and build.

7. Ask the person to sign in to their app, then run `npx -y sunboard@1.0.0 status`. `"connected": true`
   means Sunboard has heard from the app.

## Rules

- Never open, print or copy the line `SUNBOARD_IDENTITY_SECRET` in an env file. Do not `cat` the
  env file. To see whether the secret is there, trust `secret.state`.
- Never write the secret yourself and never ask the person to paste it into the chat.
- If the env file is not in `.gitignore`, add it there first, then run `init` again.
- When the app's server is in another folder, pass its env file: `--server-env <path>`.
- On a machine with no browser, the person sets `SUNBOARD_API_KEY` in the environment, from
  Settings › Account in the Sunboard app. Never put the key in a command, a file in the
  repository or this conversation, and do not ask the person to paste it here.
- Running `init` twice is safe. It keeps the secret the file already has.
