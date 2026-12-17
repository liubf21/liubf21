### Buffer Liu

AI systems engineer building **agent orchestration** and **control planes** for long-horizon work.  
THU CS · ByteDance · Part-time trader.

---

### Featured

#### [Trifold](https://github.com/liubf21/trifold) — *A bootloader for silicon life*

Chat was built for humans taking turns. For AI agents tackling complex work, that single thread is the biggest bottleneck.

Trifold orchestrates local sessions from **Claude Code, Codex, Antigravity, DeepSeek Harness, and Cursor Agent** on a single parallel, traceable task graph—with human-locked decisions and cross-session raw trace reads instead of lossy chat summaries.

```bash
npx trifold
```

<a href="https://github.com/liubf21/trifold">
  <img src="https://raw.githubusercontent.com/liubf21/trifold/main/docs/assets/trifold-demo-en.gif" alt="Trifold demo: parallel multi-agent task graph with cross-session trace inspection" width="760" />
</a>

[Repository](https://github.com/liubf21/trifold) · [Getting Started](https://github.com/liubf21/trifold/blob/main/docs/getting-started.md) · [npm](https://www.npmjs.com/package/trifold)

#### [LoopX](https://github.com/loopx-project/loopx) — *Core Contributor*

The control plane for 24/7 always-on agents—turning long-horizon goals into verifiable results across Codex, Claude Code, and custom runtimes. Contributing to control-plane contracts, runtime orchestration, SSH workflows, and fail-closed security.

---

### Thesis

- **Stay thin above native harnesses.** Foundation labs co-evolve their own CLIs and loops with every model release; orchestration should connect native harnesses instead of rebuilding them.
- **Share raw trajectories, not summaries.** Passing summaries between agents drops failed commands, edge cases, and exact evidence—letting downstream agents unfold upstream sessions on demand beats lossy telephone.
- **Human intent is the real bottleneck.** On complex engineering work, specs emerge iteratively; humans need to lock key decisions, revise one node, and re-run only what depends on it.
