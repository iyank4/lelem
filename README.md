# lelem

**A friendly fork of [LiteLLM](https://github.com/BerriAI/litellm)**

This repository maintains the core features of LiteLLM while allowing us to experiment, add custom tweaks, and keep an eye on community contributions. The primary development branch is **`lelem`**.

> **Why a fork?**
>
> - To test new ideas without waiting on upstream releases.
> - To provide a sandbox for internal tooling and integrations.
> - To stay in sync with LiteLLM's roadmap while having the freedom to diverge when needed.

---

## What is LiteLLM?

LiteLLM is an open‑source AI gateway that offers a unified OpenAI‑compatible interface to over 100 LLM providers (OpenAI, Anthropic, Azure, Gemini, Bedrock, …). It supports both a Python SDK and a proxy server (LLM Gateway) for production deployments.

---

## Contributing

We do not accept external contributions directly to this fork. If you’d like to help improve LiteLLM, please contribute to the upstream repository <https://github.com/BerriAI/litellm>. Feel free to open issues or pull requests there, and we will consider syncing useful changes back into this fork.

---

## Code Quality / Linting

LiteLLM follows the Google Python Style Guide.

Our automated checks include:
- **Black** for code formatting
- **Ruff** for linting and code quality
- **MyPy** for type checking
- **Circular import detection**
- **Import safety checks**

All checks must pass before a PR can be merged.

---


