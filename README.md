# @openclaw/extensions-netease-yunxin

NetEase Yunxin IM (NIM) plugin for OpenClaw.

## Build

```bash
npm install
npm run build
```

## Publish

```bash
# dry run
npm run publish:dry

# latest
npm run publish:latest

# beta
npm run publish:beta
```

## Verify

```bash
npm view @openclaw/extensions-netease-yunxin version
```

## Install In OpenClaw

```bash
openclaw plugins install @openclaw/extensions-netease-yunxin
```

Then run:

```bash
openclaw plugins list
```

## One-Page Install Manual

1. Install/upgrade OpenClaw first.
2. Install plugin from npm: `openclaw plugins install @openclaw/extensions-netease-yunxin`.
3. Configure channel account fields (`appKey`, `accountId`, `token`).
4. Restart gateway or run onboarding again.

### Troubleshooting

- `unsafe plugin manifest path`: do not use `Use local plugin path` pointing to pnpm global store directories.
- network timeout: check access to npm registry and GitHub codeload endpoints.
