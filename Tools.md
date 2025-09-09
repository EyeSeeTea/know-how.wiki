# Aider
## What is [Aider](https://aider.chat/)?
Aider is a command-line tool that lets you work with your codebase using LLMs (e.g. GPT, Claude). It integrates directly with Git, so you can ask the model to implement changes, refactor, or document code, and it commits edits as patches.

### Features
- Git integration: AI edits are made as commits so changes can be reviewed easily
- `/ask` mode to chat and plan with Aider. 
- `/code` mode to allow Aider to attempt to add or edit files. To implement planned changes in `/ask` mode, switch to `/code` mode and send a "go ahead"
- `/add` or `/drop` files to and from context
- `/readonly` files to limit edit access but include it in the context

## Installation
Install Python 3.8-3.13 and then run
```
python -m pip install aider-install
aider-install
```
More options [here](https://aider.chat/docs/install.html)

## Setup [personal]
I have a dir at `~/.aider` for global configurations
### .env
The .env file can store all API keys and other parameters required for LLM models used

View variables [here](https://aider.chat/docs/config/aider_conf.html)

### CONVENTIONS.md
An md file to provide Aider some guidelines or conventions. Sample conventions file:
```
## Core Principles
- Prefer **declarative and functional programming** over imperative loops and mutations.
- **Readability > cleverness**. Favor clear, explicit code even if longer.
- Keep functions **small and focused** (single responsibility).

## TypeScript Rules
- Always use **TypeScript types** (`string`, `number`, `boolean`, `Record<K,V>`, etc.) — no `any` unless unavoidable.
- Use **interfaces** for contracts, **types** for unions/aliases.
- Prefer **const** over `let`; avoid `var`.
```

## conf.yml
This config file can be set upon initializing an Aider session and may hold global preferences, point to files Aider should read, or the .env file.

Recommendation: enable prompt caching to decrease cost. More details [here](https://aider.chat/docs/usage/caching.html)

Simple sample config:
```
#model details
model: anthropic/claude-3-5-sonnet-20241022
cache-prompts: true

#general
read: ~/.aider/CONVENTIONS.md
env-file: /home/nonee/.aider/.env

#personal
gitignore: false
dark-mode: true
auto-commits: false
show-diffs: true
yes-always: false
```


## How to start
- `cd` to your project directory
- Run `aider --config ~/.aider/conf.yml`
- Start prompting!
- If you add new files to the repo during a session, run `/map-refresh` so Aider can see them.  
- Aider shows you **cost per session after each prompt**.  
  Use **`/clear`** to reset history/context if cost grows too large.


More commands [here](https://aider.chat/docs/usage/commands.html)

### Personal Observations
- Strengths: 
    - when dealing with minor edits in legacy code and multi-file edits
    - model agnostic, even has a copy paste model where Aider copies the prompt it uses so you can paste in an LLM chat and then paste the response back to Aider to perform necessary updates.

- Weakness: Token cost awareness can **disrupt flow** if you are constantly watching usage

- Final recommendation: For developers with high familiarity with the code base