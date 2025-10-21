*This checklist is meant to support learning, not to gate merges. Senior/PM reviewers remain responsible for final approval.*

**Time guideline:** Spend 10-15 minutes on this, you're not expected to catch everything.

---

## Understand the Change
- [ ] Do I understand what this PR is trying to do?  
- [ ] If not, can I find the answer in the PR description or code comments?  
- [ ] If it's still not clear, can I ask a clarifying question?

## Code Readability
- [ ] Are variable, function, and class names easy to understand?  
- [ ] Is the code easy to follow without having to guess what's happening?  
- [ ] Are there places where a small comment or clearer name could help?

## Consistency
- [ ] Does this follow patterns I've seen elsewhere in the codebase?  
- [ ] Are similar problems solved in a similar way?  
- [ ] If not, should I ask why it's different?

## Code Quality
- [ ] Is there any code that seems duplicated or could be simplified?  
- [ ] Are there any "what if" scenarios that might break this? (e.g., empty inputs, missing data, edge cases)

## Tests & Impact
- [ ] Are there any tests or clear ways to verify this works?  
- [ ] Can I understand how to manually test the change (if needed)?  
- [ ] What parts of the system does this touch? (e.g. Dependent components, use cases, entities, data layer, api calls)

## Reflection & Feedback
- [ ] One thing I'm curious about or would like explained
- [ ] Any small improvements I could suggest 
- [ ] Something I liked or learned from this PR 
- [ ] One thing I learned that I can apply to my own code

---

### Additional Notes:
- **It's okay not to understand everything.** That's actually *why* you're reviewing — to learn and ask questions.
- **Asking "why" is valuable** — it can surface unclear code, missing context, or prompt better documentation.
- **Positive feedback matters too** — calling out good code, clever solutions, or clear naming helps reinforce good patterns.
- **Engagement is valuable** — even if you don't find bugs, asking thoughtful questions and sharing what you learned contributes to the team.