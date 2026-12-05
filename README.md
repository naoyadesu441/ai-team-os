# AI Team OS

**[@mugiwara_naoya](https://x.com/mugiwara_naoya)**  
X: [mugiwara_marketer_naoya (@mugiwara_naoya)](https://x.com/mugiwara_naoya)

A personal multi-agent operating system I actually run every day: **Grok Bot as chief of staff**, a home server that routes work, and specialized agents for code, review, video, and social — all inside subscriptions I already pay for, with **no added API bills**.

> 日本語の要約: Discord と Grok Bot（秘書）を統括に、自宅の HP Pavilion Aero 上の Hermes / n8n が仕事を振り分け、Codex・Claude Code・Antigravity が作業と検証を行い、Muse が Instagram / Threads を担う。音声はローカルクローン、動画は Remotion。既存のサブスクの範囲で、追加費用ゼロで回している。

This repository is a **description of the live system**, not a dump of private source, credentials, or internal URLs.

---

## Architecture

```mermaid
flowchart TB
  U["@mugiwara_naoya"] --> GB[Grok Bot 秘書 / Chief of Staff]
  U --> DC[Discord]
  DC --> GB
  GB --> HN[Hermes + n8n on HP Pavilion Aero<br/>always-on home server, via Tailscale]

  HN --> CD[Codex — implementation]
  HN --> CC[Claude Code — plans and work]
  HN --> AG[Antigravity — verification]
  HN --> MU[Muse — Instagram / Threads]
  HN --> VC[Local voice clone]

  CD --> RV[Remotion code-to-video]
  CC --> RV
  VC --> RV
  VC --> CPU[GPT-SoVITS on Aero CPU]
  VC --> Colab[VoxCPM2 and training<br/>Colab units in Google AI Plus]

  GB --- NT[Notion — progress dashboard]
  GB --- OB[Obsidian vault — shared knowledge]
  HK[Chakki-style hooks: block secrets before write] --- GB
  HK --- HN
  CF[Cloudflare Workers free tier<br/>lightweight always-on jobs]
```

---

## What each part does — and how I use Grok

**Grok Bot（秘書）** is the general manager, not the line worker. I give instructions in Grok Bot or in Discord. The bot clarifies intent, breaks work into jobs, routes them, reviews the result against the team's rules, and comes back to me when a decision or a publish approval is needed. It also does X research and keeps the overall picture of Instagram / Threads work. For motion-style videos, Grok Bot is the monitor: it does not render the video itself.

**Hermes + n8n**, running on an always-on **HP Pavilion Aero** home server (reached over Tailscale), is the dispatcher. Discord messages in the shared workspace are logged so every agent sees the same history. Hermes replies when it is mentioned or when the job is in its lane.

**Codex** and **Claude Code** do the actual building — including Remotion (or HTML/CSS) explainer videos, where copy and charts move on a shared set of pacing rules. **Antigravity** verifies the work. That plan / execute / verify loop is how longer jobs get done without me sitting in every tool.

**Muse** (free plan) owns Instagram and Threads end to end: research, structure, scripts, and finishing. Grok Bot oversees and gives Muse direct instructions. Nothing is published until I approve it. Heavier YouTube / X video work, when needed, is planned with Claude Code and executed with Codex.

**Local voice clone.** Short narration can run on the Aero with **GPT-SoVITS**. **VoxCPM2** and model training use **Colab compute units included in Google AI Plus** (the Gemini Plus plan I already pay for). A single `voice-clone` command chooses CPU or Colab. Fine-tuning on my own voice, and wiring the output into the video skill and Hermes, is the next step — the runtime is already in place.

**Notion** is the live progress dashboard (status, approvals, gaps). The **Obsidian vault** is the shared, lasting knowledge base other agents read and write to. I treat this as “write in the vault, decide in Notion, request in Discord.”

**Cloudflare Workers (free tier)** take lightweight, always-on jobs (cron, polling, retries) so Grok Bot does not have to keep checking in the background.

**Chakki-style (チャッキー式) security hooks** run at session start, before and after tool calls, and at stop. They block secrets before anything is written, and logs record only where a secret was, never the value. Any new agent, API, or permission change has to pass this inventory.

---

## Design principle: zero added cost

“Completely free” here means **no added cost** beyond subscriptions I already have. The core loop does not depend on new usage-based AI APIs.

| Already in place | What it pays for in this system |
| --- | --- |
| Grok | Chief-of-staff bot (orchestration, review, research) |
| ChatGPT | Codex and the Hermes reasoning path |
| Claude | Claude Code for planning and implementation |
| Google AI Plus (Gemini Plus) | Colab units for voice training and VoxCPM2 |
| Muse free plan | Instagram / Threads production |
| Cloudflare Workers free tier | Lightweight always-on jobs |
| Hardware I already own (Aero) | 24/7 home server, local GPT-SoVITS |

If a paid service would add a new bill (for example a hosted voice-clone API), I look for a local or already-paid route first. Social posts, contracts, and billing changes still require my approval.

---

## Why I built this

I run a side business called **Brighter**, under the title **麦わらの仕組み屋** — building AI- and Instagram-based systems, and accompanying people with developmental characteristics, including ADHD. I also hold the credentials 心理相談員 and 発達障害支援コーチ.

The point of AI Team OS is not a demo. It is the operating system I use to research, draft, review, and produce that outreach — so the work can keep moving even when my attention does not. Publishing stays human-gated.

---

## If I had Grok Ultra

I am applying to [Grok for Builders](https://grok.com/builders) as a **Builder or Creator**. Ultra would not be a new toy stack. It would give the chief-of-staff bot enough headroom to stay in longer review loops and to coordinate more jobs in parallel, without hitting the current plan's ceiling.

With that capacity, the next work I already intend to do is:

1. **Fine-tune the local voice clone on my own voice** and connect it to the Remotion video skill and the Hermes route, so explainers can be narrated in my voice at no added cost.
2. **Run Brighter's ADHD-support outreach on this team for real** — Instagram / Threads through Muse, later YouTube — still with my approval before anything goes public.
3. **Let Grok Bot carry more of the chief-of-staff job in my style**: tighter reviews, clearer routing, and less of me having to re-explain context in every tool.

---

## Related public work

- [Daily AI news research → source-checked Japanese briefs → scripts](https://github.com/naoyadesu441/-) — a two-stage pipeline designed for zero incremental API cost, with a primary-source-only publishing rule.
- [Buzz script generator](https://github.com/naoyadesu441/buzz-script-generator) — a static Cloudflare Pages app that generates Threads and Instagram post ideas with a bring-your-own Gemini API key.
- [cf-pages-starter](https://github.com/naoyadesu441/cf-pages-starter) — a Next.js template for Cloudflare Pages (direct upload).

---

## Status

The multi-agent home on the Aero is in daily use. The voice-clone runtime exists; training on my voice and the video/Hermes hookup are next. This README will be updated as those pieces land. Private source, secrets, machine identifiers, and other people's information stay out of this repository.
