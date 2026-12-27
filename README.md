# Caleb Love

I'm a Senior Solutions Architect at [Harvey](https://www.harvey.ai), the AI platform for legal and professional services.

Outside work I build tools that help people see what AI agents are doing, and fix them when they get it wrong.

## Foxhound

<p>
<a href="https://foxhound.caleb-love.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/agent-trace-dark.svg">
    <img src="assets/agent-trace-light.svg" width="640" alt="Example trace of an agent run with four steps. The last step, Write the answer, failed because it cited the wrong source.">
  </picture>
</a>
</p>

I built [Foxhound](https://foxhound.caleb-love.com) for teams running AI agents in production. When a run fails, it shows you the step that broke.

- **Trace** every tool call and model call in a run.
- **Replay** what the agent saw at each decision.
- **Compare** a good run with a bad one.
- **Test** fixes against real failures before you release.
- **Control** cost with a budget for each agent.

It works with LangGraph, CrewAI, OpenAI Agents SDK, Claude Agent SDK and OpenTelemetry.

## What I've learnt from building agents

- **Be specific.** Agents don't read between the lines, so vague specs produce vague output.
- **Check fluent answers.** AI fails confidently. The skill is catching what looks right and isn't.
- **Keep tasks small.** Multi-agent systems need right-sized tasks and clean handoffs.
- **Use a script when a script will do.** Half the job is knowing the economics.

## Tools I use

TypeScript, Python, Node.js, Fastify, PostgreSQL, Redis, Next.js, React, Claude, LangGraph and MCP.

## Open source

I fixed a [command injection vulnerability in Dex](https://github.com/davekilleen/dex/pull/37), a personal knowledge system that runs on Claude.

## Get in touch

I'm always up for a chat about agents, evaluation and enterprise AI. Find me on [LinkedIn](https://linkedin.com/in/caleb-love) or at [caleb-love.com](https://caleb-love.com).
