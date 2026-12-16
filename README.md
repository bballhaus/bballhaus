# Brooke Ballhaus

AI engineer building systems that separate what should be automated from what is uniquely human, empowering people to use AI and focus on what only they can do. BS/MS student in Computer Science (Artificial Intelligence concentration) at **Stanford**. I just finished [Prose.ai](https://prose-ai-topaz.vercel.app) and am thinking about my next project now.

### Research projects

| Project | What it asks | Stack |
|---|---|---|
| [**context-stress-test**](https://github.com/riyanarain/context-stress-test) | How much do long-horizon AI agents fail because they lose context? On synthetic healthcare tasks, production Codex missed a buried allergy in 7 of 144 long-session subtasks, and a lossless tool-output proxy missed none. In 308 of 335 missed allergy decisions, the note never reached the model. With Riya Narain. [Paper](https://github.com/riyanarain/context-stress-test/blob/main/paper.pdf) · [demo video](https://github.com/riyanarain/context-stress-test/blob/main/demo/demo.mp4). · CS 224V | Python · MCP · Codex · Synthea |
| [**emergent-cooperation-pandemic**](https://github.com/bballhaus/emergent-cooperation-pandemic) | Can selfish multi-agent RL agents learn to share scarce medical resources during a pandemic? An *impact reward* cuts deaths 4–11% vs. selfish baselines. · CS 224R | PyTorch · IPPO / MAPPO · SEIR sim |
| [**cot-faithfulness-audit**](https://github.com/bballhaus/cot-faithfulness-audit) | Is chain-of-thought causal, or post-hoc rationalization? Logit lens + activation patching on Llama-3-8B. · CS 281 | TransformerLens · Llama-3 |
| [**showjumping-ssl**](https://github.com/bballhaus/showjumping-ssl) | Predicting showjumping outcomes from broadcast video with self-supervised video representations, controlling for the venue confound. · CS 131 | R(2+1)D · YOLOv8 · InfoNCE |
| [**mcphases-rl**](https://github.com/riyanarain/mcphases-rl) | Offline RL (FQI + behavior cloning) for personalized menstrual-health recommendations from wearable data. · CS 238 | scikit-learn · offline RL · WIS |
| [**HeuristicWithQLearning**](https://github.com/bballhaus/HeuristicWithQLearning) | Can Q-learning learn better A* heuristics for imperfect mazes with loops? · CS 221 | Python · Q-learning |

### Products

- [**Civitas**](https://github.com/bballhaus/civitas): helps small government contractors find compatible RFPs across 62 California procurement sites using semantic matching. Led a 5-person team, ran 10+ user discovery interviews, and wrote most of 640+ commits. *Next.js · Postgres + pgvector · AWS Lambda · Playwright*
- [**Rooted**](https://github.com/bballhaus/rooted-prod): an AI decision partner and decision history for startup product managers. It pulls context from where the team already works, helps weigh the options, and keeps a searchable record of what was decided and why. The working prototype has real sign-in (email link, Google or Slack), a Claude-powered agent with its own evals, and a live Slack connection. Shaped by 16 interviews with product managers and revised through rounds of usability testing. Built with Team Geckos for Stanford CS 177. [Prototype](https://rooted-cs177.vercel.app/) · [Landing page](https://rooted-stanford.vercel.app/). *Vite · React · Supabase · Claude · Python on Modal · Vercel*
- [**SAIPIENS**](https://github.com/elizamg/saipiens): a novel AI homework system that grades students' reasoning, not just their answers. Teachers upload curriculum PDFs, the system extracts learning objectives, and it generates units for students, using research-backed pedagogy to cut teacher and student workload. Top contributor (155 commits). Stanford CS 224G. [Live app](https://saipiens-chi.vercel.app/). *React · Vite · Tailwind · AWS Lambda + Cognito · Gemini*
- [**Prose.ai**](https://prose-ai-topaz.vercel.app): a website builder for people who don't code, where plain English is the source code. A short interview turns an idea into numbered sentences, and each sentence compiles through Claude into its own module, so changing one sentence rebuilds only that part. Access rules and tests are written in English too: the server enforces the rules, and an AI agent runs the tests in a sandboxed copy of the app. Built solo for Stanford CS 146S, with 1,000+ automated tests, 5 user tests, and an agentic issue-to-PR pipeline. Finished and live, private repo. *Next.js · TypeScript · Claude · Supabase · Vercel*
- [**BookClubB**](https://github.com/bballhaus/BookClubB): an iOS app for book clubs with groups, discussion threads, and profiles. *SwiftUI · Firebase*

### Team projects (private repos)

- **ReelLife**: a narrative Unity game with day-by-day schedules, character stats, branching dialogue, and multiple endings. Built with Team Reithrodon for Stanford CS 247G. *Unity · C#*

### Open source

Four merged PRs to [crewAI](https://github.com/crewAIInc/crewAI), the multi-agent orchestration framework: an offline evaluation runner for agent routing and guardrail decisions ([#8230](https://github.com/crewAIInc/crewAI/pull/8230), 46 tests, mutation-tested), credential-free AWS Bedrock contract tests ([#9096](https://github.com/crewAIInc/crewAI/pull/9096)), a fix so each Flow gets its own state id instead of sharing one from a class-level `initial_state` ([#9499](https://github.com/crewAIInc/crewAI/pull/9499)), and a fix so file path checks reject only real `..` segments instead of any name containing two dots, like `report..v2.txt` ([#10091](https://github.com/crewAIInc/crewAI/pull/10091)). I also filed [#9095](https://github.com/crewAIInc/crewAI/issues/9095), a Bedrock Converse bug the contract tests caught, and [#9498](https://github.com/crewAIInc/crewAI/issues/9498), the Flow id bug that #9499 fixes.

---

**Tools:** Python · PyTorch · TypeScript · Swift · SQL · AWS

**How I build:** Claude Code, Cursor, Factory; my own agent skills and MCP servers. Every public repo has an AGENTS.md, one-step setup, and tests an agent can run.

[brookeballhaus.com](https://brookeballhaus.com) · [LinkedIn](https://www.linkedin.com/in/brooke-ballhaus)
