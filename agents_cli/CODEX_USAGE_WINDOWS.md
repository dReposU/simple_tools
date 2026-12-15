# Codex: five-hour usage windows and resets

_Checked December 15, 2026._

**Status: Incomplete.** This is an initial reference. I still need to study Codex’s five-hour usage window and reset behavior in more depth.

## Can I choose my own limit or reset time?

OpenAI documents a plan-defined allowance and a meter that shows when it resets. I found no documented Codex setting for changing the five-hour allowance, setting a lower account-wide cap, or choosing a fixed daily reset time. Five hours refers to the window, not active coding time or a fixed number of prompts. *[1, section "How your usage allowance works"]* *[2]*

| Goal | Native workflow |
| --- | --- |
| See what is left and when it resets | Open **ChatGPT → Settings → Usage**. Check the timestamp shown for the specific limit. *[1, section "How your usage allowance works"]* |
| Keep limits visible in the terminal | Run `/statusline` in the interactive Codex CLI and select the rate-limit fields offered by your version. Use `/usage` to open the account usage menu. *[3, section "Configure footer items with /statusline"]* *[3, section "View account usage with /usage"]* |
| Stop below the official limit | Set a manual cutoff, such as **20% remaining**, and stop sending new requests when you reach it. This is a personal rule, not an automatic block. Requests can use different amounts. *[1, section "How tasks use your allowance"]* |
| Start the next window at a convenient time | If Chat has separate limits, the first Work or Codex request after the previous window ends starts the next one. To start it at a time you choose, wait until that time to send a real request. This does not move a window that is already active. If limits are shared, use the displayed timer instead of assuming Codex alone controls it. *[1, section "How your usage allowance works"]* |

## How resets work

- **The five-hour and weekly allowances are separate.** On plans with both, you need capacity in both. The five-hour reset does not refill the weekly allowance. For example, if the short window resets at 2:00 p.m. but the weekly allowance is exhausted until Friday, 2:00 p.m. alone will not restore included Codex usage. *[1, section "How your usage allowance works"]*
- **Banked resets are separate from waiting for the timer.** If your account has one available, open `/usage` and select **Redeem reset**. Use the desktop app or web if your CLI does not offer it. *[4, section "Find and use a banked reset"]*
- **Paid instant resets depend on eligibility.** A completed purchase immediately refreshes the applicable five-hour and weekly allowances. The next weekly period starts with your first Work or Codex request afterward; the following automatic weekly reset is seven days after that request. *[5, section "Overview"]* *[5, section "Availability"]*

## What UsageLoop adds

UsageLoop is an unofficial scheduler and usage display. Its README says it can send a small Codex request after an eligible window ends so the next countdown starts while you’re away. The request consumes allowance. It changes when an eligible next window starts, not the amount OpenAI provides or when the active window expires. I’d use the built-in meter and a manual cutoff first. *[6, section "UsageLoop"]* *[1, section "How your usage allowance works"]*

## References

[1] OpenAI. (n.d.). *Managing usage with GPT-6 Astra in ChatGPT and Codex*. OpenAI Help Center. Retrieved December 15, 2026, from https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex

[2] OpenAI. (n.d.). *Configuration reference*. ChatGPT Learn. Retrieved December 15, 2026, from https://learn.chatgpt.com/docs/config-file/config-reference

[3] OpenAI. (n.d.). *Developer commands*. ChatGPT Learn. Retrieved December 15, 2026, from https://learn.chatgpt.com/docs/developer-commands?surface=cli

[4] OpenAI. (n.d.). *How resets work in Codex*. OpenAI Help Center. Retrieved December 15, 2026, from https://help.openai.com/en/articles/20001498-how-resets-work-in-codex

[5] OpenAI. (n.d.). *Paid weekly Work and Codex rate limit resets*. OpenAI Help Center. Retrieved December 15, 2026, from https://help.openai.com/en/articles/20001507-paid-weekly-work-and-codex-rate-limit-resets

[6] benthompsondev. (n.d.). *UsageLoop* [Computer software]. GitHub. Retrieved December 15, 2026, from https://github.com/benthompsondev/usageloop
