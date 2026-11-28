# TUVEE Advertisement

Video-production workspace for TUVEE tea campaigns.

## HyperFrames setup

This repository is prepared for use with HyperFrames, an HTML-to-video framework.

### Requirements
- Node.js 22 or newer
- FFmpeg
- A terminal in the repository root

### Install the HyperFrames agent skills

From this repository's root, run:

```bash
npx skills add heygen-com/hyperframes
```

Choose **Core Skills** in the installer. The core set includes the main HyperFrames workflow, CLI, registry and media-use guidance. Start a fresh coding-agent session after installation.

For a non-interactive core-skill refresh, use:

```bash
npx hyperframes skills update
```

### Create a first video project

```bash
npx hyperframes init tuvee-video --skip-skills --skill=hyperframes
cd tuvee-video
npx hyperframes preview
```

Before rendering, validate with `npx hyperframes check --json`. Render only after reviewing the preview.

Official project: https://github.com/heygen-com/hyperframes
Skill installation guide: https://github.com/heygen-com/hyperframes/blob/main/docs/guides/skills.mdx
