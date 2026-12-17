---
name: loop
description: Repeat a specified prompt or skill at an interval to monitor progress or perform bounded recurring work. Use when the user requests $loop or periodic agent checks; not for programming loops or merely discussing scheduling.
---

# Loop for Codex

Locally authored Codex adaptation inspired by Claude Code /loop, not the Anthropic bundled skill or a port of its scheduler. Installation does not start a task.

## Establish the loop

Accept `$loop 5m <task>`, or equivalent natural language. Extract the task, interval, completion condition and duration/iteration budget. Preserve explicit user settings. If absent, announce a five-minute interval and a one-hour maximum for session polling. If the task itself is missing, ask for it; do not invent maintenance work. The interval is best effort, not a real-time guarantee.

Keep the authorized task and project role boundaries. A request to observe permits observation, not automatic repairs, downloads, deployments or messages to others. Repeating an authorized mutation does not make it idempotent: inspect prior results and avoid duplicate effects. Load a named skill if the repeated task invokes one.

## Select an actual execution mechanism

1. If a native scheduling tool is available, inspect its schema and use it when it supports the requested cadence and execution environment. Include task scope and stopping conditions in the scheduled prompt. Confirm creation only after a successful tool receipt, recording its identifier, schedule and how to cancel. Do not silently round to a materially different interval. Do not invent CronCreate or assume Claude Code tools exist in Codex.
2. Otherwise, use foreground session polling when wait/sleep and task tools are available. Explain that the active turn must remain running; closing the client, interruption, sleep or connection loss can stop polling. This is not a persisted background job. Check immediately, then wait until the next due time using interruptible waits of no more than 60 seconds per call. Use elapsed time to avoid busy-polling; never issue rapid empty checks. Respect higher-priority progress-report requirements. Never send a final response promising later checks: a final response ends foreground polling.
3. If neither mechanism exists, say recurring execution is unavailable in this session. Do not claim a Markdown skill provides a scheduler. Do not install cron, launchd, daemons or recursively launch Codex as a hidden fallback; persistent infrastructure requires a separately scoped request.

## Execute and stop

Run iterations sequentially, with no overlap or backlog catch-up. Report meaningful changes and failures; retain the last successful observation and its time. An inaccessible target is unknown, not a successful result. After three consecutive failed observations, stop foreground polling (or cancel the owned scheduled job) and report the blocker. Honor explicit user retry policies instead when provided.

Stop on completion, cancellation or the announced budget. Cancel only the scheduled job created for this loop and verify the cancellation receipt. If cancellation is unavailable or fails, disclose that it may still run. On user interruption, process the new instruction before doing more work; a stop request forbids another iteration. On completion, summarize the observed result, last check time and whether anything remains scheduled. Do not silently extend the budget or create unrelated goals.

## Example

`$loop 5m 检查镜像拉取日志，只读；89 个镜像核对完成后停止，最多运行 1 小时。`

## References

- Inspiration: https://code.claude.com/docs/en/scheduled-tasks
- Codex skills: https://developers.openai.com/codex/skills
- Native scheduling availability: https://developers.openai.com/codex/app/automations
