# paperclip-agent-runtime
arm64 builds of the upstream Paperclip agent-runtime images for the highland k3s cluster

Builds linux/arm64 copies of the upstream Paperclip agent-runtime images (ULF-1416). Run the "Build arm64 agent-runtime images" workflow manually; images land at `ghcr.io/ulfhedinn-dev/agent-runtime-<harness>:v1`.

The only local change is `Dockerfile.claude-acp`: a thin layer that adds `claude-agent-acp` (needed by Paperclip's ACP engine) on top of the claude image. The unmodified build of that image is kept at `agent-runtime-claude:<version>-upstream`.
