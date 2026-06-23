<div align="center"><pre>
███╗   ██╗ ██████╗ ██████╗ ████████╗██╗  ██╗
████╗  ██║██╔═══██╗██╔══██╗╚══██╔══╝██║  ██║
██╔██╗ ██║██║   ██║██████╔╝   ██║   ███████║
██║╚██╗██║██║   ██║██╔══██╗   ██║   ██╔══██║
██║ ╚████║╚██████╔╝██║  ██║   ██║   ██║  ██║
╚═╝  ╚═══╝ ╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝
███████╗████████╗ █████╗ ██████╗ 
██╔════╝╚══██╔══╝██╔══██╗██╔══██╗
███████╗   ██║   ███████║██████╔╝
╚════██║   ██║   ██╔══██║██╔══██╗
███████║   ██║   ██║  ██║██║  ██║
╚══════╝   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝
</pre>

<strong>A North Star Metric coach you run inside Claude Code.</strong>

<img src="https://img.shields.io/badge/python-3.9%2B-3776AB"> <img src="https://img.shields.io/badge/license-MIT-3da639"> <img src="https://img.shields.io/badge/requires-Claude%20Code-8A2BE2"> <a href="https://github.com/ai-analyst-lab/north-star/actions/workflows/tests.yml"><img src="https://github.com/ai-analyst-lab/north-star/actions/workflows/tests.yml/badge.svg"></a>

cited to the playbook · audit · drivers · inputs · no SQL · runs in Claude Code

<a href="#what-it-can-do">What it does</a> ·
<a href="#getting-started">Install</a> ·
<a href="#how-a-session-feels">How it works</a> ·
<a href="#where-the-knowledge-comes-from">Attribution</a> ·
<a href="https://join.slack.com/t/aianalystlab/shared_invite/zt-3yhcg5cit-WnENO3sWfnvro6kvDqQNgA">Slack</a> ·
<a href="https://aianalystlab.ai">Website</a> ·
<a href="#license">License</a>
</div>

---


## What it can do

You give it instructions starting with `/north-star`. There are five things it does:

**Grade a metric** — `/north-star audit "weekly active teams"`
It runs your candidate against the seven questions a real North Star has to pass
(does it capture customer value, is it a leading indicator, can your team move it, is
it free of vanity, and so on). It tells you where it passes, where it's weak, and why,
with the playbook page for each call. Hand it a vanity metric like `DAU` or `MRR` and
it refuses on the spot and tells you the reason.

**See what drove it** — `/north-star drivers "weekly completed orders"`
Point it at your data and it breaks your North Star into the levers underneath it
(how many customers, how often, how reliably, how much each) and shows which lever
actually moved the number over a period. You get a short report and a recommendation,
not just a chart.

**Build the input tree** — `/north-star inputs`
For a metric you've chosen, it lays out the small set of inputs your team can move,
and it checks against your data that each one is a real *driver* and not just your
North Star renamed (the most common mistake people make).

**Explain a concept** — `/north-star explain leading-indicator`
A plain, cited explanation of any idea in the framework: inputs, proxy metrics,
leading vs lagging, the checklist, and more.

**Quick gut check** — `/north-star triage "<your metric>"`
A fast "is this even worth a full audit?" read before you spend the time.

---

## Getting started

You need [Claude Code](https://claude.com/claude-code) and Python 3.9 or newer (the
tool uses a little Python under the hood for the deterministic checks; you never touch
it).

1. Clone this repository to your machine.
2. Open Claude Code in the folder.
3. Type `/north-star audit "<a metric you're considering>"` and go.

To use it on your own project instead, copy the `.claude/skills/north-star/` and
`helpers/` folders into your project and open Claude Code there.

---

## How a session feels

Start by handing it a metric you're unsure about:

> `/north-star audit "monthly active users"`

It comes back with a verdict and the reasoning, and usually a suggestion for a stronger
metric. Once you've landed on one you like, ask it what's driving it:

> `/north-star drivers "weekly completed orders"`

It reads your connected data, breaks the metric into its levers, and tells you the
story the headline number was hiding. From there, `/north-star inputs` turns that into
the short list of things your team should actually work on.

The whole point: the tool does the analysis in seconds, and leaves the judgment to you.
It won't pick your metric for you. It pressure-tests the one you bring and shows its
work.

---

## Where the knowledge comes from

The framework, the seven-question checklist, the examples, and the cited passages all
come from **Amplitude's *North Star Playbook***, which Amplitude publishes for free.
This project reproduces and cites that material for educational use. It is not
affiliated with or endorsed by Amplitude.

Please read [Amplitude's original playbook](https://amplitude.com/resources/north-star-playbook)
— it's free and it's the authoritative source. Full attribution and source notes are in
[`ATTRIBUTION.md`](ATTRIBUTION.md).

---

## License

The **code** in this repository is released under the MIT License (see [`LICENSE`](LICENSE)).
The **playbook-derived content** in the wiki remains © 2024 Amplitude, Inc. and is not
relicensed here. See [`ATTRIBUTION.md`](ATTRIBUTION.md).

---

<div align="center">
Built by <a href="https://aianalystlab.ai">AI Analyst Lab</a> ·
<a href="https://join.slack.com/t/aianalystlab/shared_invite/zt-3yhcg5cit-WnENO3sWfnvro6kvDqQNgA">Join the Slack</a> ·
MIT licensed
</div>
