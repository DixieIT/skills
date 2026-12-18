---
name: ticket-claude
description: Take a ticket or raw task description end to end — grill it into an issue + sub-issue plan, dispatch each sub-issue to the goal-coder subagent in the background as soon as its spec locks, and keep grilling/dispatching the rest while earlier sub-issues execute. Verify each result yourself when it reports back. Use when the user wants a ticket worked end to end without lele/Herdr, or invokes /ticket-claude.
argument-hint: "<ticket ref, pasted issue, or raw description of the work>"
disable-model-invocation: true
---

Input: $ARGUMENTS

This is `/ticket`'s loop with lele+Herdr swapped for the `goal-coder` subagent
via the Agent tool. No panes, no `/goal` command, no polling banners —
dispatch in the background, keep planning, react to task-notifications as
they land.

## Loop structure

```
input → grill into issue + ordered sub-issues (one at a time, with dependencies marked)
      → write the locked plan back into the tracker (update parent, create linked sub-issues)
      → as EACH sub-issue's spec locks: dispatch Agent(goal-coder, run_in_background) for it
      → keep grilling/locking the NEXT sub-issue while that one runs
      → task-notification lands → verify independently (run the e2e steps it hands back)
        → pass: mark done in the tracker too, unblock dependents
        → fail: SendMessage back to that same agent with the failure, re-verify (max 5 rounds)
      → once all sub-issues verified: summarize, ask before push/PR
```

## Step by step

1. **Resolve the input.** If it's a YouTrack/GitHub/GitLab ref, fetch it (`get_issue` / `gh issue view` / `glab issue view`) for the starting description. If it's raw text, that's the starting description as-is. Don't assume it's already scoped — even a "complete-looking" ticket gets grilled in step 2.

2. **Grill it into an issue + sub-issue plan.** Run a `/grilling`-style interview, one question at a time, your recommended answer included, waiting for the user's response before the next question. Don't batch several questions into a single multi-question ask and call that "grilled" — a batched round can cover scope, but it does not substitute for working through the rest one at a time. Keep going until all of these are actually resolved, not just the first one or two:
   - Overall intent and acceptance criteria for the ticket as a whole, AND for each sub-issue individually — "acceptance criteria" means a concrete check someone can run, not just a one-line goal.
   - The breakdown into sub-issues — each one independently implementable, independently testable, and small enough that a single `goal-coder` dispatch can self-validate it (a sub-issue that can't be verified on its own is too big or too coupled — split it or merge it).
   - Dependencies between sub-issues: which are strictly sequential (sub-issue B needs A's code to exist) vs. parallel-safe (touch disjoint files/areas).
   - Base branch to work off of.
   Facts discoverable by reading the code (existing patterns, file locations, conventions) — look them up yourself, don't ask. Only put real decisions to the user. If you find yourself about to dispatch the first sub-issue and haven't asked about acceptance criteria or dependencies yet, that's the tell you skipped the grill — go back and ask before dispatching, not after.

3. **Mirror the locked plan into the tracker before dispatching.** The whole point of starting from a tracker ref is that the tracker stays the source of truth — a plan that only lives in the conversation isn't done. As soon as the sub-issue breakdown locks (even if not every sub-issue's fine detail is nailed yet):
   - Update the parent issue's description with the final scope and the list of sub-issues (`update_issue` for YouTrack, `gh issue edit --body` / `glab issue update -d` for GitHub/GitLab).
   - Create one tracker issue per sub-issue, linked to the parent as a subtask (`create_issue` with `parentIssue` for YouTrack; `gh issue create` + a "part of #N" reference, or the repo's actual sub-issue mechanism, for GitHub/GitLab).
   - If a raw-text input was never a tracker ref, skip this step — there's no tracker to mirror into, say so rather than inventing one.
   This happens *before or alongside* dispatch, never skipped as an afterthought — do it in the same batch of tool calls as locking the plan, not after the agents are already running.

4. **Lock and dispatch as you go — don't wait for the whole plan.** The moment a sub-issue's spec is nailed down (clear goal, clear acceptance test), dispatch it immediately:
   ```
   Agent({
     description: "<short sub-issue label>",
     subagent_type: "goal-coder",
     prompt: "<full sub-issue spec: goal, acceptance criteria, relevant file/dir pointers,
               env/toolchain notes (Node version, install steps), base branch, and
               'deliver e2e test steps when done'>",
     run_in_background: true,     // default — do NOT block on it
     isolation: "worktree"        // only when this sub-issue runs concurrently with another
                                   // that may touch overlapping files; omit if it's the only
                                   // one in flight or the areas are clearly disjoint
   })
   ```
   Then keep grilling the next sub-issue in the same turn. This is the whole point: planning and execution overlap, they don't alternate.

5. **Respect dependencies.** Don't dispatch a sub-issue whose spec assumes another sub-issue's code exists until that dependency's agent has reported back AND you've verified it (step 6). Independent sub-issues can run concurrently — prefer `isolation: "worktree"` for those so parallel edits don't clobber each other; merge/rebase worktree branches back before their dependents start.

6. **On each task-notification: verify, don't trust.** Read the agent's report (what changed, the e2e test steps it handed back). Actually run those steps yourself — the curl command, the browser click-through, the test file — against the real code, not against the agent's claim. If it used `isolation: "worktree"`, verify inside that worktree path.
   - **Pass:** mark the sub-issue done (both the local task list and, if step 3 created one, the tracker sub-issue), unblock anything waiting on it, keep grilling/dispatching the rest.
   - **Fail:** use `SendMessage` to that same agent (by the id/name the Agent call returned) with the concrete failure — command run, expected vs. actual, error — so it continues with full context instead of restarting cold. Re-verify when it reports back. Max 5 rounds per sub-issue; past that, stop dispatching further work on it and flag it to the user with your best next hypothesis.

7. **Land it, or hand back.** Once every sub-issue is verified: summarize what changed (sub-issue → files → verification result) and ask the user before pushing/opening a PR/merging worktree branches — authorization for that is the same as any other change, dispatching to a subagent doesn't waive it. If a tracker plan was written in step 3, reflect the final state there too (close/resolve verified sub-issues, note anything stuck). If any sub-issue is stuck after 5 rounds, report that clearly instead of declaring the ticket done.

## When NOT to use this

- The whole task is one small, unambiguous change — that's `/quick-fix` or just doing it directly, not a multi-sub-issue plan.
- You need to watch execution step by step and steer interactively — that's what the pane-based `/ticket` (lele/Herdr) gives you; `goal-coder` runs headless in the background and only reports at the end.
