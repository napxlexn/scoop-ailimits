# Scoop bucket for AI Limits

[AI Limits](https://github.com/napxlexn/ailimits) is a native Windows 11
floating overlay that shows AI provider usage limits: Claude, OpenAI Codex,
GitHub Copilot, Google Antigravity, xAI Grok and Cursor.

## Install

```powershell
scoop bucket add ailimits https://github.com/napxlexn/scoop-ailimits
scoop install ailimits
```

## Update

```powershell
scoop update ailimits
```

The manifest points at the portable zip attached to every
[release](https://github.com/napxlexn/ailimits/releases); the hash is the
digest GitHub publishes for the asset. A Scoop-installed copy does not
self-update - the app detects a copy it does not manage and leaves updating
to Scoop.

## Uninstall

```powershell
scoop uninstall ailimits
```

The keys and tokens AI Limits stored in Windows Credential Manager (service
`ailimits`: a pasted key or usage token, its own Cursor sign-in) stay after
`scoop uninstall`. Remove them first under each provider's Sign-in in
Settings, or delete the `ailimits` entries in Credential Manager.
