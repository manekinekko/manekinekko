<div align="center">

<h1>Wassim Chegham</h1>

<p>
  <strong>Developer Tools · Runtimes · AI Agent Platforms</strong><br/>
  <sub>Senior Developer Advocate Engineer at <strong>Microsoft</strong> — JavaScript/TypeScript, Cloud, WebAssembly &amp; MCP</sub>
</p>

<p>
  <a href="https://wassim.dev"><img src="https://img.shields.io/badge/wassim.dev-0f172a?style=flat-square&logo=rss&logoColor=38bdf8" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/wassimchegham/"><img src="https://img.shields.io/badge/LinkedIn-0f172a?style=flat-square&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
  <a href="https://bsky.app/profile/wassim.dev"><img src="https://img.shields.io/badge/Bluesky-0f172a?style=flat-square&logo=bluesky&logoColor=38bdf8" alt="Bluesky" /></a>
  <a href="https://x.com/manekinekko"><img src="https://img.shields.io/badge/X-0f172a?style=flat-square&logo=x&logoColor=38bdf8" alt="X" /></a>
  <a href="https://dev.to/wassimchegham"><img src="https://img.shields.io/badge/DEV-0f172a?style=flat-square&logo=devdotto&logoColor=38bdf8" alt="DEV" /></a>
  <a href="https://www.youtube.com/wassimchegham"><img src="https://img.shields.io/badge/YouTube-0f172a?style=flat-square&logo=youtube&logoColor=38bdf8" alt="YouTube" /></a>
  <a href="https://github.com/sponsors/manekinekko"><img src="https://img.shields.io/badge/Sponsor-0891b2?style=flat-square&logo=githubsponsors&logoColor=ffffff" alt="Sponsor" /></a>
</p>

<br/>

<p>
  <em>I work at the intersection of technical strategy and hands-on engineering—shaping platform roadmaps,<br/>
  building developer tooling, and turning emerging systems into reliable, governable production patterns.</em>
</p>

</div>

---

### Selected Engineering Impact

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Azure/static-web-apps-cli">Azure Static Web Apps CLI</a> <sub><code>Creator</code></sub></h4>
      <p>
        <strong>Problem:</strong> Full-stack Azure Static Web Apps developers lacked a faithful local environment for routing, auth/authz, and Azure Functions APIs.<br/><br/>
        <strong>Approach:</strong> Created <code>@azure/static-web-apps-cli</code> as a unified local emulator and deployment CLI—proxying dev servers and Functions runtimes while replicating production ACL and routing semantics.<br/><br/>
        <strong>Outcome:</strong> Adopted as the official local development and deployment workflow for Azure Static Web Apps (<a href="https://azure.github.io/static-web-apps-cli/">docs</a>).
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/manekinekko/azure-community-mcp-servers">AI Agents &amp; MCP Architecture</a> <sub><code>Focus</code></sub></h4>
      <p>
        <strong>Problem:</strong> Moving LLM agents from prototypes to production exposes unbounded tool access, fragile orchestration, and unsecured MCP servers.<br/><br/>
        <strong>Approach:</strong> Built reference architectures—including <a href="https://github.com/manekinekko/azure-community-mcp-servers">Azure Community MCP Servers</a> and <a href="https://techcommunity.microsoft.com/blog/azuredevcommunityblog/introducing-azure-ai-travel-agents-a-flagship-mcp-powered-sample-for-ai-travel-s/4416683">Azure AI Travel Agents</a>—and defined governance and reliability patterns with LlamaIndex.TS and LangChain.js.<br/><br/>
        <strong>Outcome:</strong> Production-ready guidance on MCP security, tool boundaries, and multi-agent reliability.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/manekinekko/awesome-devcontainers">Awesome Dev Containers</a> <sub><code>Maintainer</code></sub></h4>
      <p>
        <strong>Problem:</strong> Polyglot cloud repositories often stall onboarding due to local environment drift and undocumented toolchains.<br/><br/>
        <strong>Outcome:</strong> Actively maintained community reference for VS Code Dev Container specs, templates, and reproducible remote environments.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/xlayers/xlayers">xLayers</a> <sub><code>Historical · Archived</code></sub></h4>
      <p>
        <strong>Problem:</strong> Bridging designer handoff and component scaffolding across frontend frameworks before generative UI tooling existed.<br/><br/>
        <strong>Outcome:</strong> Built a community-driven design-to-code platform translating UI design sketches into Angular, React, and Vue components.
      </p>
    </td>
  </tr>
</table>

---

### Upstream & Runtime Contributions

| Ecosystem | Evidence | Engineering Scope |
|---|---|---|
| **Node.js Core** | [`nodejs/node#43525`](https://github.com/nodejs/node/pull/43525) | Handwritten LL(1) TAP (Test Anything Protocol) stream parser for Node.js's built-in `node:test` runner |
| **Bytecode Alliance (`jco`)** | [`#214`](https://github.com/bytecodealliance/jco/pull/214) · [`#306`](https://github.com/bytecodealliance/jco/pull/306) · [`#314`](https://github.com/bytecodealliance/jco/pull/314) · [`#321`](https://github.com/bytecodealliance/jco/pull/321) | Node.js WASI Preview 2 socket implementation, worker-thread UDP socket architecture, and TCP conformance tests |
| **Standards & Community** | [W3C](https://www.w3.org/) · [Bytecode Alliance](https://bytecodealliance.org/) · [Angular](https://github.com/angular/angular) | W3C Member · Bytecode Alliance & Node.js Contributor · Former GDE *(2015–2026)* & Auth0 Ambassador *(2020–2023)* · Google OSS Peer Bonus *(2019)* |

---

### Selected Writing & Talks

| Date | Type | Title |
|---|---|---|
| **Apr 2026** | `Article` | [**4 Design Patterns That Make AI Agents Actually Reliable**](https://dev.to/wassimchegham/4-design-patterns-that-make-ai-agents-actually-reliable-lgc) — Router, Specialist, Plan-Execute-Summarize, and Supervisor Loop patterns |
| **Apr 2026** | `Article` | [**How MCP Turns Your Messy Agents Into Governed Systems**](https://dev.to/wassimchegham/how-mcp-turns-your-messy-agents-into-governed-systems-2ofo) — Structuring tool boundaries and governance for agentic systems |
| **Mar 2026** | `Talk` | [**Build, Scale & Govern AI Agents**](https://www.youtube.com/watch?v=kBVsqJbM7Vc) — Architectural tradeoffs for scaling and governing enterprise AI agents |
| **Sep 2025** | `Article` | [**It's time to secure your MCP servers. Here's how.**](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/its-time-to-secure-your-mcp-servers-heres-how-/4434308) — Practical security controls for moving MCP servers to production |

---

<details>
  <summary><strong>Beyond Developer Tooling</strong> — <sub>Hardware experiments, sketchnotes &amp; side projects</sub></summary>
  <br/>
  <ul>
    <li><a href="https://www.youtube.com/watch?v=bd159jmJfGE"><strong>Controlling a Coffee Machine with My Brain</strong></a> — EEG / neurotechnology proof of concept exploring hands-free IoT control.</li>
    <li><a href="https://x.com/manekinekko/status/1281704000572858375"><strong>What Happens When You Type a URL</strong></a> — Visual sketchnote breaking down the browser request lifecycle.</li>
    <li><a href="https://github.com/manekinekko/angular-web-bluetooth"><strong>Web Bluetooth for Angular</strong></a> — Bringing Web Bluetooth hardware APIs to Angular applications.</li>
    <li><a href="https://marketplace.visualstudio.com/items?itemName=wassimdev.windows-nt-vscode-theme"><strong>Windows NT/2000 Theme for VS Code</strong></a> — A nostalgic classic theme for Visual Studio Code.</li>
  </ul>
</details>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/manekinekko/manekinekko/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/manekinekko/manekinekko/output/github-snake.svg" />
    <img alt="GitHub contribution grid animation" src="https://raw.githubusercontent.com/manekinekko/manekinekko/output/github-snake.svg" width="100%" />
  </picture>
  <br/>
  <sub>Don't dream about success, work hard for it.</sub>
</div>

