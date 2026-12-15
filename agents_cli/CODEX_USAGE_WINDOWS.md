# Codex: five-hour usage windows and resets

_Checked against OpenAI's documentation on 2026-12-15._

## Can I choose my own limit or reset time?

**No native setting is documented for changing the plan's five-hour allowance, setting a lower account-wide cap, or picking a fixed daily reset time.** Those are account-side limits, not Codex CLI configuration. The five hours are a usage window, not five hours of active coding or a fixed number of prompts. Model, reasoning level, speed, and task size affect how much allowance you use. See [OpenAI's usage guide](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex) and the [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).

You can do the everyday version without installing anything:

| Goal | Native workflow |
| --- | --- |
| See what is left and when it resets | Open **ChatGPT → Settings → Usage**. Use the reset time shown for the specific limit, not a timer calculated from when you opened the app. |
| Keep the allowance visible in the terminal | Run `/statusline` in the interactive Codex CLI and select the rate-limit fields offered by your version. `/usage` opens the account usage menu on supported versions. See [developer commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli). |
| Stop below the official limit | Pick a personal cutoff, e.g., stop sending new requests at **20% remaining**. This is a manual rule, not a native automatic block, and requests can use different amounts. |
| Start the next window at a convenient time | If Chat has separate limits and the previous Work/Codex window has already ended, wait until the desired time and then send your first real Work or Codex request. If a window is already active, this doesn't move its reset. With shared usage, check the displayed timer instead of assuming Codex alone controls it. |

## How resets work

- **Five-hour and weekly allowances are separate.** On plans that have both, a request needs room in both. If the short window runs out first, its normal reset restores short-window capacity but does not refill the weekly allowance.
- **Example:** If Settings shows the short window ends at 2:00 p.m. but the weekly allowance is exhausted until Friday, the 2:00 p.m. reset alone won't restore included Codex usage. If the weekly meter still has room, the short-window reset can let you resume.
- **Special resets are different.** A saved reset, if available, may be redeemable from `/usage`. Eligible personal accounts may have a paid instant reset in desktop Usage settings; a completed purchase refreshes the applicable short and weekly allowances immediately and changes the next weekly reset date. Check the offer and the updated meter rather than assuming eligibility or buying a reset just to shift the clock.

Sources: [shared usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), [how resets work](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex), and [paid instant resets](https://help.openai.com/en/articles/20001507-paid-weekly-work-and-codex-rate-limit-resets).

## What UsageLoop adds

[UsageLoop](https://github.com/benthompsondev/usageloop) is an unofficial scheduler and usage display. Its README says it can send a small Codex request after an eligible window ends so the next countdown starts around a chosen time. That request consumes allowance; it does not force a reset, change either cap, or increase the weekly allowance. You don't need it to inspect your usage, enforce a manual cutoff, or start a new eligible window yourself. I recommend the built-in meter and a manual cutoff first.
