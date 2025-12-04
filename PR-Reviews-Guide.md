# PR Review Guidelines

## Types of Review

* **Code-Level Review**: Zoom in on implementation details.
* **Architecture Review**: Zoom out to evaluate structure, patterns, and boundaries.
* **Feature-Level Review**: Run the branch locally (Docker or remote environment) to validate behavior.

## Before Reviewing

* Read the **ClickUp task**, the **PR description**, and any comments from the Project Manager or developer.
* Assess **PR size**: if it’s too large or mixes unrelated concerns, suggest splitting it.
* Check that the PR includes:
  * Steps to **reproduce** the environment and functionality (docker, app steps to get the feature page, ...)
  * **Screenshots** or **demo steps** for UI-related changes.

## Working Locally

* Check out the branch locally:
  * IDE navigation is faster and clearer.
  * Verify that TypeScript compiles, tests pass, and there are no lint or `yarn localize` warnings.

## Communication

* Acknowledge **good patterns and decisions**, not only issues.
* Avoid unnecessary nit-picking. If you do leave a nit-pick, make it explicit that it’s subjective.
* Reviewer comments should **explain the reasoning** behind suggested changes.

## PR Review as a Conversation

* The **developer** has the most context -> comments may often take the form of questions.
* The **reviewer** has the fresh perspective -> they are more likely to notice missing explanations, especially around the **“why”**, even when the **“what”** and **“how”** seem clear.

## General Best Practices

* **TypeScript**: Avoid `as`, `any`, and unsafe casts, and so on.
* **React**: Use custom hooks to keep components small and focused.
* **Style**: Prefer functional patterns as a default.
* **Architecture**: Follow Clean Architecture conventions.

## Commenting

* When helpful, prefix comments with tags such as: `[best practices]`, `[clean arch]`, `[performance]`, `[subjective]`.

## GitHub Tips

* Prefer reviewing using **“Changes since last review”** unless you need a full review.
* Use GitHub’s **file extension filters** to stay focused (e.g., exclude snapshot or i18n files).

## Comment Resolution Workflow

1. Reviewer leaves a comment.
2. Developer replies with `+1` if they agree and will take action (this also signals the comment has been read).
3. Reviewer: If resolved → mark the conversation as **Resolved**. Otherwise → return to step 1.

## AI Assistance

* An AI agent can review the diff in the context of the existing code.
* Never rely solely on AI, it is a helper, not a decision-maker.

## As a Developer (Before Requesting Review)

* Once all code is pushed, preview what the reviewer will see. A diff in another interface often reveal issues that went unnoticed while working in the IDE.