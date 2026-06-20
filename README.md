# GCM

Generate commit messages from staged Git changes using local AI.

GCM analyzes your staged Git diff, generates multiple commit message suggestions, and commits using the option you choose.

Everything runs locally.

No cloud APIs.

No subscriptions.

No telemetry.

## Example

Stage your changes:

```bash
git add .
```

Run GCM:

```bash
gcm
```

Choose a commit message:

```text
1. feat(auth): add JWT validation middleware
2. refactor(auth): simplify token verification
3. test(auth): add authentication coverage

Select [1-3]:
```

GCM commits the selected message automatically:

```bash
git commit -m "feat(auth): add JWT validation middleware"
```

## Goals

* Local-first
* Git-native
* Fast
* Privacy-focused
* Simple developer experience

## Features

### Commit Generation

* Multiple commit suggestions
* Conventional Commit support
* Interactive selection
* Commit message regeneration

### Local AI

* GGUF model support
* Embedded inference
* Offline operation
* Automatic model management

## Architecture

```text
Git Diff
    ↓
Prompt Builder
    ↓
Local LLM
    ↓
Commit Suggestions
    ↓
Interactive Selection
    ↓
Git Commit
```

## License

MIT
