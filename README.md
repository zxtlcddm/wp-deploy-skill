# wp-deploy-skill

An AI-agent skill for deploying WordPress sites to a fixed house standard on
Hestia-fork panel nodes — fast, repeatable, and verified end to end.

**For AI agents:** read [`SKILL.md`](SKILL.md) and follow it. It contains the
house rules (one site / one database with a strict naming rule, exactly 10
standard plugins, Blocksy parent + child theme discipline), the one-shot and
step-by-step deploy procedures, and the verification gates a deploy must pass
before it may be reported as done.

**Contents**

- `SKILL.md` — the deploy playbook
- `references/standard-package.md` — the 12-item standard package
  (8 plugins + Blocksy + Blocksy Child; chatbot separate) and its rules
- `references/verify-checklist.md` — acceptance checklist

**Use it:** clone this repo into your agent's skills directory as
`wp-deploy/`, or just hand the agent this repo's URL and tell it to follow
`SKILL.md`.

**Companion repos**

- Standard plugin package (CI-built from wp.org, weekly):
  https://github.com/z-dm826/wp-standard-package
- The panel is a HestiaCP fork; deployment targets nodes running it with the
  fork's `v-*` commands, `fork-scripts/add-wp-site.sh`, and the panel plugin
  manager.

License: the procedures and documents in this repo are MIT. The software it
deploys (WordPress, the plugins, Blocksy, Hestia) is GPL and remains under
its own licenses.
