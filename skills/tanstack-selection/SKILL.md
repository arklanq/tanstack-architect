---
name: tanstack-selection
description: Choose which TanStack libraries fit an app, and rule out the ones that conflict with its stack. Use whenever planning or designing the architecture of a web or mobile app or feature in any framework, whatever the starting point: a PRD, a rough idea, or an existing codebase. Also use when asked whether an existing app should adopt TanStack libraries, and when choosing libraries for data fetching, caching, routing, URL state, forms, tables, long lists, charts, keyboard shortcuts, offline or optimistic UI, AI chat, or testing that critical logic keeps its intended behavior. Use it even if TanStack is not mentioned. Not for API usage of a library that is already chosen.
---

# TanStack selection

Turn what the user gives you into a short list of TanStack libraries that this app can actually use. The user's request sets the goal, the input, and the depth, for example a plan from a PRD, a plan from a rough idea, or a review of existing code. Two things stay fixed: the stack decides before the requirements, and the compatibility gate always applies. Recommending nothing is a valid result.

## Workflow

### 1. Establish the stack

Always inspect the working directory first, even when the brief reads like a new product. Look for `package.json` of the package being changed (not only the monorepo root), framework config files, and the lockfile. If any of them exists, this is an existing project, and they override anything you would otherwise assume.

Record the UI framework, the meta-framework, and which library already owns each concern: routing, server state, forms, tables, charts, client state, AI, and testing.

Only when the directory has none of these files is this a new project. Then use the constraints in the brief. If the brief sets no stack, follow "No stack chosen yet" in [references/stack-compatibility.md](references/stack-compatibility.md) and state the choice as an assumption.

### 2. Find the requirements

Take them from whatever the user provided: a document, a description, the existing code, or the conversation. List what the product must do, in product terms. Keep requirements that imply a technical capability, such as "filters survive a page refresh" or "the table holds 100,000 rows". Do not invent requirements to justify a library.

If the input is too thin to choose, name the answers that would change the result. Ask for them when you can talk to the user. Otherwise, state them as assumptions.

### 3. Match candidates

Match each requirement against [references/libraries.md](references/libraries.md). Respect its "skip when" column: a simple need does not justify a dependency.

### 4. Apply the compatibility gate

Check every candidate in this order against [references/stack-compatibility.md](references/stack-compatibility.md). The first failure rejects it.

1. **Framework support.** The library has an adapter for this UI framework.
2. **Concern ownership.** The framework or meta-framework does not already own this concern.
3. **Existing library.** The project does not already have a working library for this concern.
4. **Runtime.** The library works where the code runs, such as a browser, React Native, or a server.
5. **Maturity.** The risk of a beta or pre-1.0 library is acceptable for this requirement.

A rejected library is never offered as an option, a follow-up, or a "could also". Do not propose changing the framework or replacing an existing library to make a candidate fit, unless the user asked for it.

When the user asks to replace existing libraries or hand-written code, rule 3 no longer rejects. Weigh the benefit against the cost of the change instead, and say when keeping the current solution is better. Rules 1, 2, 4, and 5 still apply. Consider a framework change only when the user explicitly asks for one.

When a library is rejected, solve the requirement with what the stack already provides, and name that solution.

### 5. Verify against current data

These facts change quickly, so check them before answering:

- Frameworks and versions: `https://tanstack.com/api/data/libraries`.
- Library list and docs index: `https://tanstack.com/llms.txt`. Each library also has `https://tanstack.com/<id>/latest/llms.txt`.
- Maturity and limits: the library's overview page, at `https://tanstack.com/<id>/latest/docs/overview.md` where it exists.

Current data overrides the framework lists and maturity notes in the references. Also check it for libraries that the references do not list yet. If the data cannot be reached, continue from the references and say that the result is unverified.

### 6. Report the result

Unless the user asks for a different form, use these exact section headings and table columns, because other tools and agents read this report. Write the content in the language of the conversation, and keep the headings in English. Any wider plan goes after this report, not instead of it.

```markdown
## Stack
<UI framework, meta-framework, and who owns routing and data. Name the files you read, or say that none exist. Mark assumptions.>

## Recommended
| Requirement | Library | Package | Why it fits this stack |

## Handled without TanStack
| Requirement | Solution | Why |

## Migration
<Only when the user asked about replacing existing code, and only for libraries that passed the gate. Rejected libraries go under "Rejected by the stack", and changes that need no TanStack library go under "Handled without TanStack". Verdict is migrate, later, or keep.>
| Concern | Current solution | Library | Benefit | Cost | Verdict |

## Rejected by the stack
| Library | Reason |

## Risks
<Beta or pre-1.0 choices and anything not verified.>

## Next steps
<Install commands in the project's package manager, then `npx @tanstack/intent@latest install`. Omit this section when nothing is recommended.>
```

Omit empty sections. List only rejected libraries that someone would reasonably expect, not every library that does not apply.

## After the choice

This skill selects libraries, it does not teach their APIs. After installing the packages, run `npx @tanstack/intent@latest install` so the agent loads the skills shipped with those exact versions. For a library that ships no skills, use its `llms.txt`.
