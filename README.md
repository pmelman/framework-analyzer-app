# framework-analyzer-app

Static, bring-your-own-key web app for analyzing problems through thinking
frameworks: recommend → apply → synthesize, plus discovery and building of new
frameworks. No backend — plain buildless JS served from GitHub Pages, LLM calls
go browser → OpenRouter with the user's own key.

Skills are loaded at runtime from the public dataset repo:
[`pmelman/framework-skills`](https://github.com/pmelman/framework-skills)
(pinned via jsDelivr).

**Status: not yet implemented.** Per the skills-first plan, this app is Phase 5 —
it ports the *improved* (Phase 3) synthesis prompts, not the current prototype's.
The full design is in [SPEC.md](SPEC.md).
