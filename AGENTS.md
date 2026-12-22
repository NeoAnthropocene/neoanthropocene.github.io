# Maintain the NeoAnthropocene website

| What to update | Where to edit |
| --- | --- |
| Homepage and article listing | [`index.html`](https://github.com/NeoAnthropocene/neoanthropocene.github.io/edit/main/index.html) |
| ComfyUI agent comparison | [`Articles/ComfyUI/agentic-comfyui-mcp/index.html`](https://github.com/NeoAnthropocene/neoanthropocene.github.io/edit/main/Articles/ComfyUI/agentic-comfyui-mcp/index.html) |
| Article images, videos, workflows, and evidence | [`Articles/ComfyUI/agentic-comfyui-mcp/evidence/`](Articles/ComfyUI/agentic-comfyui-mcp/evidence/) |

Put new articles under `Articles/` and link to them from the homepage. Keep
each article's assets beside it and use article-relative links.

The [Pages workflow](.github/workflows/pages.yml) publishes the homepage and
`Articles/` on every push to `main`. Check the workflow run and the live site
after updating content.

During deployment, the workflow creates the old `/ComfyUI/agentic-comfyui-mcp/`
forwarding page and copies evidence to the old URL. Update the source article
and evidence under `Articles/`. The
[ImageGeneration project site](https://neoanthropocene.github.io/ImageGeneration/)
also forwards its old page URLs and serves its frozen evidence URLs. Its
[offline snapshot](https://github.com/NeoAnthropocene/ImageGeneration/tree/main/ComfyUI/agent-comparison)
stays with the original project.
