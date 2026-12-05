```text
████████╗ █████╗ ███╗   ██╗███╗   ███╗ █████╗ ██╗   ██╗
╚══██╔══╝██╔══██╗████╗  ██║████╗ ████║██╔══██╗╚██╗ ██╔╝
   ██║   ███████║██╔██╗ ██║██╔████╔██║███████║ ╚████╔╝
   ██║   ██╔══██║██║╚██╗██║██║╚██╔╝██║██╔══██║  ╚██╔╝
   ██║   ██║  ██║██║ ╚████║██║ ╚═╝ ██║██║  ██║   ██║
   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝     ╚═╝╚═╝  ╚═╝   ╚═╝
```

```console
$ whoami
Tanmay Surte, AI engineer
builds LLM agents, and the tests and evals that keep them honest

$ head focus.txt
→ agent safety: prompt injection, approvals, guards in code the model can't talk past
→ evals that check what a model does, not what it says it does
→ small open models on everyday laptops

$ head off-hours.txt
MMA: drill, spar, watch the tape, fix one thing. same loop as a good eval.
```

Building full-time: open source, [Vigil](https://getvigil.in) and independent research on LLM evaluation · B.E. AI & Data Science, Mumbai (2027).

Portfolio: [tanmay-ts.github.io](https://tanmay-ts.github.io/)

## Projects

- **[Vigil](https://getvigil.in)**: brand-reputation SaaS that asks ChatGPT, Gemini and Perplexity what they say about a brand and flags crises early. Solo build (Next.js, FastAPI, Supabase); code is private. Grew out of [NeuroChain](https://github.com/Tanmay-Ts/neurochain), top 5 of 5,000 teams at Mumbai Hacks 2025.
- **[driving-seat](https://github.com/Tanmay-Ts/driving-seat)**: a Claude Code skill that keeps the developer in control of the decisions that matter. Claude turns the goal into something measurable, asks before significant choices, and logs every choice it made without asking.
- **[The Tireless Hand](https://github.com/Tanmay-Ts/Tireless)**: an LLM agent injects realistic bugs into a drone flight cockpit, and a deterministic Playwright harness with no LLM calls in the test loop has to catch them. Zero false alarms; the bugs it missed are written up too.
- **[Highlight reel pipeline](https://github.com/Tanmay-Ts/Reel-MMA)**: turns raw MMA gym footage into 9:16 reels. Motion and audio heuristics find moments, GPT-4o vision scores them, ffmpeg renders. Ran on GitHub Actions; paused because of the API cost.
- **Execution Divergence Metric**: LLM evaluation paper on the gap between how well a model explains a rule and how well it follows it (900 preregistered instances, Llama 3.1 and Gemini 2.0 Flash). Under review at ACL Rolling Review.

## Open source

- [strands-agents/harness-sdk#6295](https://github.com/strands-agents/harness-sdk/pull/6295): Ollama models stream their thinking, and reasoning from other providers is no longer sent to Ollama (merged)
- [aws-powertools/powertools-lambda-python#8617](https://github.com/aws-powertools/powertools-lambda-python/pull/8617): wrap `GetParameters` client errors in `get_parameters_by_name` (merged, released in v3.39.0)
- [existence-master/Sentient#479](https://github.com/existence-master/Sentient/pull/479): an OpenAI-compatible API so other apps can chat with Sentient, with its approvals still in place (merged)
- [existence-master/Sentient#515](https://github.com/existence-master/Sentient/pull/515): demo seed scripts stay quiet and never touch the real data folder (merged)
- [existence-master/Sentient#486](https://github.com/existence-master/Sentient/pull/486): activity timeline finds a tool call's details by its id, not its timestamp (merged)
- [existence-master/Sentient#476](https://github.com/existence-master/Sentient/pull/476): memory saves the user's name instead of "the user" (merged)
- [liliu-z/stashbase#308](https://github.com/liliu-z/stashbase/pull/308): the agent stops retrying for minutes when the hosted model provider is down, and says so (merged)
- [liliu-z/stashbase#311](https://github.com/liliu-z/stashbase/pull/311): agents are told when a PDF or DOCX conversion failed, instead of being told to wait (merged)
- [liliu-z/stashbase#310](https://github.com/liliu-z/stashbase/pull/310): fewer approval cards for read-only commands in Auto mode (merged)
- [liliu-z/stashbase#307](https://github.com/liliu-z/stashbase/pull/307): the agent's `move_file` moves any ordinary file, not only ones StashBase can display (merged)
- [liliu-z/stashbase#306](https://github.com/liliu-z/stashbase/pull/306): one unreadable file no longer makes moving or renaming another file fail (merged)
- [liliu-z/stashbase#309](https://github.com/liliu-z/stashbase/pull/309): older Windows-1252 exports open read-only instead of being refused (merged)
- [liliu-z/stashbase#264](https://github.com/liliu-z/stashbase/pull/264): the search index stops reserving about 1.2 GB of memory it never used on Windows (merged)
- [liliu-z/stashbase#282](https://github.com/liliu-z/stashbase/pull/282): the tab strip's plus says "New document", so it isn't mistaken for a new chat (merged)
- [liliu-z/stashbase#225](https://github.com/liliu-z/stashbase/pull/225): scheduled-task run results, missed days, Windows test fixes (merged)
- [j-haacker/CryoSwath#52](https://github.com/j-haacker/CryoSwath/pull/52): pixi support and install docs (merged)
- [existence-master/Sentient#559](https://github.com/existence-master/Sentient/pull/559): a prompt-injection benchmark through web pages, emails and files, run on a local qwen3:8b (under review)
- [existence-master/Sentient#567](https://github.com/existence-master/Sentient/pull/567): a code step that changes a file nobody mentioned asks first (under review)
- [strands-agents/harness-sdk#6415](https://github.com/strands-agents/harness-sdk/pull/6415): the steering judge caches its fixed instructions apart from each call's history (under review)
- [strands-agents/harness-sdk#6454](https://github.com/strands-agents/harness-sdk/pull/6454): `retrieve_context` refuses offloaded video and audio instead of returning token-heavy base64 (under review)

## Contact

[LinkedIn](https://www.linkedin.com/in/tanmay-surte-9a26622a0/) · tanmaysurte.ts@gmail.com · [getvigil.in](https://getvigil.in)
