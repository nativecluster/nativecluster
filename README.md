# NativeCluster

**Share local AI models with your whole team, on the Macs you already own.**

NativeCluster is a free Mac app that turns your team's Macs into one private AI server. People sign in with
their own account and a role, every request from every person, app and agent waits in one fair queue, and
everything talks to one OpenAI-compatible API. Prompts never leave your computers.

[Download for Mac](https://updates.nativecluster.com/NativeCluster.dmg) ·
[Quickstart](https://www.nativecluster.com/docs/quickstart?ref=github-home) ·
[Docs](https://www.nativecluster.com/docs?ref=github-home) ·
[nativecluster.com](https://www.nativecluster.com/?ref=github-home)

```sh
curl -fsSL https://nativecluster.com/install.sh | sh
```

or with Homebrew:

```sh
brew install --cask nativecluster/tap/nativecluster
```

Macs with Apple silicon (M1 or later), macOS 13 Ventura or later. The install line checks the download's
SHA-256, our signature and Apple's notarization before it copies anything, and never uses sudo.

## What it solves

- **One local LLM for many users.** Run a model on a Mac Studio or a Mac mini and let the whole office use
  it. Everyone signs in with their own NativeCluster account. Roles (Owner, Admin, Developer, User) come
  from NativeCluster's servers, and admins invite people and decide who gets which app.
  [Members and roles](https://www.nativecluster.com/docs/members?ref=github-home)
- **Many apps and agents sharing the same Macs, fairly.** Every model call, from every person, app, API key
  and scheduled job, waits in one queue on the main Mac, which routes it to a Mac that has the model. The app
  or key that has used the least lately goes next. Admins give each app Less, Equal or More of a Mac's time,
  and each API key Low, Normal or High priority.
  [Usage and the queue](https://www.nativecluster.com/docs/usage?ref=github-home)
- **Several Macs, one cluster.** Add the office's Macs and the cluster has more room. A model too big for
  one Mac can run split across two Macs joined by a Thunderbolt cable.
  [Connecting Macs](https://www.nativecluster.com/docs/cluster?ref=github-home)
- **One OpenAI-compatible API.** On a Mac running NativeCluster, the base URL is `http://localhost:8487/v1`
  (chat, embeddings, speech, pictures). From another computer on the office network: the main Mac's `.local`
  name, port 8485, over TLS, with a Developer key. Point existing OpenAI clients, scripts and coding agents
  at it. [The API](https://www.nativecluster.com/docs/api?ref=github-home)
- **Private.** Every model call runs on your group's own computers. Nothing goes to a hosted model or to
  NativeCluster's servers, and nothing on the internet calls into your Macs: every connection starts at
  one of your computers. [Privacy](https://www.nativecluster.com/docs/privacy?ref=github-home)

## For coding agents

Paste this into your coding agent:

```text
Set up NativeCluster so my team can use private AI on our own Macs. Before you do anything, read
https://www.nativecluster.com/llms.txt and https://www.nativecluster.com/docs/quickstart.md
```

An agent can start NativeCluster on a Mac by itself, with nobody there, and its person claims the cluster
later:

```sh
nativecluster setup --accept-terms --email <your person's email>
nativecluster run gemma4:26b-a4b "hi"
```

Before NativeCluster is on a Mac, an agent can ask its public MCP server, `https://www.nativecluster.com/mcp`
(read-only, no sign-in; in the official MCP Registry as `com.nativecluster/nativecluster`), what it is, which
models fit a Mac and how to install it.

[![mcptry](https://mcptry.com/badge/com.nativecluster/nativecluster)](https://mcptry.com/servers/com.nativecluster/nativecluster)

The [`nativecluster/skills`](https://github.com/nativecluster/skills) repository has the skills that teach
an agent to set up NativeCluster and to build apps for it. NativeCluster installs them in
`~/.claude/skills` too. All the commands: [the nativecluster command](https://www.nativecluster.com/docs/cli?ref=github-home).

## Not available today

- Windows and Linux. NativeCluster runs on Macs with Apple silicon.
- Reaching the cluster from the internet or from a cloud server. It serves its office network.

## About this repository

NativeCluster is free, and its source code isn't public. This repository is its home on GitHub, with no
code of its own. NativeCluster updates itself, and its help is at
[nativecluster.com/docs](https://www.nativecluster.com/docs?ref=github-home).

Questions: hello@nativecluster.com or [Discord](https://discord.gg/wpuRp3y8j).
NativeCluster by Ederworks, Vancouver, Canada.
