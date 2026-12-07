<p align="center">
  <img src="assets/logo.png" alt="Metal Bones" width="64" height="64">
</p>

<h1 align="center">Metal Bones</h1>

<p align="center"><strong>Context as code to solve semantic alignment for agents.</strong></p>

You have written down what done means: specs, policies, conventions. Your agents' work still drifts
from it. Metal Bones turns those documents into a model and asks its checks of each change an agent
makes, recording every answer. You write it as `.bones` compositions: `bones plan` shows what will
run, `bones apply` runs it.

| Part | What it is |
| --- | --- |
| [The bones language](https://docs.metalbones.com/latest/start/bones-language) | `.bones` files declare your intent as compositions: stages, modules and the models they call, at versions you name. The `bones` program plans and applies them. |
| [The registry](https://docs.metalbones.com/latest/concepts/packages-and-registry) | Holds packages at exact, permanent versions: Metal Bones' models and providers, and your organization's modules. |
| [Metal Bones Cloud](https://docs.metalbones.com/latest/concepts/local-and-hosted) | Runs compositions for your organization, keeps their state, and calls models on your behalf. |

### Start here

- [Quickstart](https://docs.metalbones.com/latest/get-started/quickstart): install `bones` and sign in, or hand the setup to your coding agent.
- [Your first model](https://docs.metalbones.com/latest/learn/build-a-model): turn three short documents into a model, then check your own code against it.
- [Status](https://docs.metalbones.com/latest/preview/status): what the preview does today and what it does not.

Metal Bones is a preview. Versions are release candidates (`1.0.0-rc`), and the interface may still
change between them. See [Open source](https://docs.metalbones.com/latest/project/open-source) for
what is open and under which licence.

<p align="center">
  <a href="https://docs.metalbones.com/latest">Docs</a> ·
  <a href="https://metalbones.com">Website</a>
</p>
