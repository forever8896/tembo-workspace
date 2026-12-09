# tembo-workspace

Instructions for a Tembo agent that maintains releases of [forever8896/tembo-release-demo](https://github.com/forever8896/tembo-release-demo) through [1Claw](https://1claw.co). See `AGENTS.md`.

## What it shows

A Tembo agent cut [release 2.4.0](https://github.com/forever8896/tembo-release-demo/pull/1) of `tembo-release-demo` with no GitHub token in its sandbox. Every call went through 1Claw's `github` binding, which adds the token for the allowed paths and methods. The agent's `DELETE` on the release branch was refused by 1Claw, and the branch is still there.

## Add 1Claw to Tembo

[`tembo-docs/1claw.md`](tembo-docs/1claw.md) is an integration page in the format of Tembo's docs: one custom MCP server with two headers.
