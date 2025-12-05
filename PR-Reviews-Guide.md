# PR Review Guidelines

## Types of Review

* **Code-Level Review**: Zoom in on implementation details.
* **Architecture Review**: Zoom out to evaluate structure, patterns, and boundaries. (Good [architecture notes](https://github.com/noahbald/awesome-architecture-md) are very useful for that)
* **Feature-Level Review**: Run the branch locally (Docker or remote environment) to validate behavior.

## Before Reviewing

* Read the **ClickUp task**, the **PR description**, and any comments from the Project Manager or developer.
* Assess PR size & scope: if it’s too large or mixes unrelated concerns, suggest splitting it.
* Check that the PR includes:
  * Steps to **reproduce** the environment and functionality (docker, app steps to get the feature page, ...)
  * **Screenshots** or **demo steps** for UI-related changes.
* Scan the commit history. A series of small, logical commits is easier to review than one giant commit.
* Breaking changes? Migrations? check them very carefully that the environment is not broken.

## Working Locally

* Check out the branch locally: IDE navigation is faster and clearer.

## Communication

* Acknowledge **good patterns and decisions**, not only issues.
* Avoid unnecessary nit-picking. 
* Reviewer comments should **explain the reasoning** behind suggested changes.

## PR Review as a Conversation

* The **developer** has the most context -> comments may often take the form of questions.
* The **reviewer** has the fresh perspective -> they are more likely to notice missing explanations, especially around the **“why”**, even when the **“what”** and **“how”** seem clear.

## Typical things to review

* **TypeScript**: Avoid `any`, unsafe casts, type aliases, ....
* **React**: Use custom hooks to keep components small and focused.
* **Style**: Prefer functional/immutability as a default.
* **Declarative code**: short, focused functions/methods/classes, careful naming of variables.
* **Architecture**: Follow Clean Architecture conventions.

## Commenting

* When helpful, prefix comments with tags such as: `[best practices]`, `[clean arch]`, `[performance]`, `[subjective]`.

## GitHub Tips

* Prefer reviewing using **“Changes since last review”** unless you need a full review.
* Use GitHub’s **file extension filters** to stay focused (e.g., exclude snapshot or i18n files).

## Comment Resolution Workflow

1. Reviewer leaves a comment.
2. Developer either replies with a `+1` if they agree and will take action (this also signals the comment has been read), or comments to counter or clarify the reviewer comment.
3. Reviewer: When resolved → mark the conversation as **Resolved**.

## AI Assistance

* An AI agent can review the diff in the context of the project (Copilot, Codex, ...).
* Never rely solely on AI, it is a tool, not a decision-maker.

## As a Developer (Before Requesting Review)

* Once all code has been pushed, do a quick preview the pull request as the reviewer will do. This often reveals issues that went unnoticed while working in the IDE, where the focus was primarily on making the code work.