# Roadmap

Where Lodestar is heading. The work itself is tracked in [GitHub issues](https://github.com/Julio-Guerra/lodestar/issues): every bug, feature, docs change and open question has one, so this page only gives the direction. A backlog item kept at the end of a task becomes an issue, opened with the maintainer's OK (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## Where the work is

- [Next release: 0.2.1](https://github.com/Julio-Guerra/lodestar/milestone/1)
- [Bugs](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Abug)
- [Features and improvements](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)
- [Docs](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Adocumentation)
- [Open questions for the maintainer](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Aquestion)
- [Checks that need a real Claude Code session](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3A%22real-session+check%22)
- [What only the maintainer can do](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Amaintainer)
- [Worth it, later](https://github.com/Julio-Guerra/lodestar/milestone/2)
- [Decided against for now](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+reason%3A%22not+planned%22)

## Enforcement you can trust

Lodestar is only worth running if nothing gets past a gate by accident. Hooks fail safe on what they can't read, never block a session because of their own bug, and every gap found is closed, such as paths spelled in another case ([#16](https://github.com/Julio-Guerra/lodestar/issues/16)). [Bugs](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Abug) come first, starting with the [0.2.1 milestone](https://github.com/Julio-Guerra/lodestar/milestone/1).

## Measured behaviour flow

The behaviour-first flow is the default. Its next steps are decided from local metrics and real-Claude evals: when the criteria flow goes ([#38](https://github.com/Julio-Guerra/lodestar/issues/38)), where requirements only a paid run can check fit ([#39](https://github.com/Julio-Guerra/lodestar/issues/39)), and the research harness behind those answers ([#40](https://github.com/Julio-Guerra/lodestar/issues/40)). The decisions waiting on the maintainer are the [open questions](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Aquestion).

## Works with other tools

Lodestar sits alongside the tools people already use instead of replacing them: Superpowers design docs as intents ([#42](https://github.com/Julio-Guerra/lodestar/issues/42)), agents other than Claude Code ([#43](https://github.com/Julio-Guerra/lodestar/issues/43)), mutation testing beyond Python ([#44](https://github.com/Julio-Guerra/lodestar/issues/44)). These are among the [features and improvements](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement).

## Easy to install and adopt

Installing and trying Lodestar should take minutes and look finished: a plugin icon ([#51](https://github.com/Julio-Guerra/lodestar/issues/51)), a social preview card ([#52](https://github.com/Julio-Guerra/lodestar/issues/52)), a wordmark ([#53](https://github.com/Julio-Guerra/lodestar/issues/53)), and docs that link straight to what you need ([#50](https://github.com/Julio-Guerra/lodestar/issues/50)). See the [docs issues](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Adocumentation) and [what only the maintainer can do](https://github.com/Julio-Guerra/lodestar/issues?q=is%3Aissue+is%3Aopen+label%3Amaintainer).
