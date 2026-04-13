# ClawOnDuty Overview

ClawOnDuty is a local workspace duty runtime that coordinates OpenClaw, Codex, and the VS Code companion.

Its core responsibilities are:

- start and stop a detached workspace runtime
- maintain runtime and round state
- provide operator-facing control actions such as pause, resume, redirect, and stop
- expose browser-chat adapter entrypoints for OpenClaw
- coordinate visible-duty and background-duty workflows

Supported working modes:

- `visible_duty`
- `background_duty`

Current public publication posture:

- this repository publishes public documentation only
- no runtime or companion binaries are currently published here
- binary publication is deferred until a compliant closed-source packaging chain is ready
- the project is distributed as closed-source proprietary software

Recommended next reading:

- [Usage Guide](usage-guide.md)
- [Release Guide](release-guide.md)
- [ClawOnDuty Introduction](clawonduty-introduction.en.md)
