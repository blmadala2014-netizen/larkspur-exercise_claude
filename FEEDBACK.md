# Client review: Larkspur disruption-care agent

**To:** larkspur-exercise_claude  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-15 05:38

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py: EXTRA_TOOLS and LOCAL_TOOLS are populated only inside comment markers, so next_available_day and fare_rules are never offered to Claude.**

The static scan reports EXTRA_TOOLS declared: 0 and LOCAL_TOOLS executors: none. The diff adds a live fare_rules() function that opens data/americas/fare_rules_excerpt.md, but its schema and the LOCAL_TOOLS entry are both commented out. The next_available_day schema also lists required fields origin, destination, departure_date while its properties are named origin, dest, date.

Run python3 run.py --show-tools and paste the tool list to show whether fare_rules or next_available_day appears.

**2. agent.py tool_list(): the diff swaps EXTRA_TOOLS for mcp_client.tools(), so uncommenting EXTRA_TOOLS would still add nothing to what Claude sees.**

tool_list() now returns build_tools() + mcp_client.tools(). The EXTRA_TOOLS list is no longer read anywhere in that function. Fixing the commented-out schemas alone would leave fare_rules invisible to the model.

Run python3 run.py --show-tools after uncommenting your schemas and paste whether fare_rules is listed.

**3. agent.py run_agent(): the loop now appends response.content and returns text_of(response), but only one run is on record.**

The diff removes the old answer = text_of(response) assignment and the messages.append of text_of(response), which sent back only the text and dropped the tool_use blocks. readout-trace.json shows 4 API turns, 3 tool calls (lookup_booking, get_flight_status, check_policy) and no search_alternatives, hold_seat or send_confirmation. That is one booking shape, so the fix is shown on one path only.

Run python3 run.py --all --trace and paste the totals footer.

**4. agent.py check_policy and search_alternatives descriptions: your edits steer behaviour, and nothing in the repo measures whether they help.**

search_alternatives went from "search" to a 701-character description with explicit do-not-call cases. The check_policy addition begins "Call this immediately after get_flight_status" and is concatenated onto "Resolve what Larkspur owes..." with no space or full stop between the two sentences. There is no evals/cases.json, and readout.html banks only gate 1.2, so no before-and-after number exists for either edit.

Run python3 bench.py --label before --stage 1 --runs 3 and again with --label after, then paste the python3 bench.py --compare before after output.

**5. readout-trace.json: 16538 input tokens over 4 turns with 0 cache reads and 0 writes, and agent.py has no cache_control anywhere.**

The static scan finds no cache_control in agent.py, and the trace shows prompt caching at 0 read, 0 written. The system prompt, nine tool schemas and growing message history are re-sent every turn, and wall clock is 9.0s. Larkspur's question has a measured input-token and latency baseline under it, and a larger model would multiply those numbers while leaving the caching gap untouched.

Run python3 run.py --tool-tax and paste the output, then run python3 readout.py and paste the cache and token totals.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (316 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `review.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/models.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`, `support/access.py`, `support/keyscan.py`, `support/review.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
