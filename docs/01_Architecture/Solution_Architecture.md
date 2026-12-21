# Solution Architecture

CalradiaForge is a layered desktop solution:

```text
CalradiaForge.UI ───────► CalradiaForge.Core
       │                         ▲
       └──────► CalradiaForge.Nexus ─┘

CalradiaForge.Tests ─────► Core and UI
CalradiaForge.Benchmarks ─► Core
CalradiaForge.ConsoleUtils ─► Core
```

The solution contains six projects under `source/`: UI, Core, Nexus,
ConsoleUtils, Tests, and Benchmarks. `source/CalradiaForge.slnx` is the solution
entry point. The project-reference graph is documented in
[Dependency Direction](Dependency_Direction.md).

## Interactive Architecture Diagram

[![CalradiaForge Architecture Diagram](https://gitdiagram.com/theliantech/calradiaforge/diagram.png)](https://gitdiagram.com/theliantech/calradiaforge)

[Open the interactive diagram on GitDiagram](https://gitdiagram.com/theliantech/calradiaforge).

> This supplementary visualization is based on a documentation-only snapshot
> of the default branch (`master_docs`) and does not reflect the v0.14 refactor
> on `dev-release`. The maintained architecture documentation and accepted
> source code remain authoritative.

## Ownership

- UI is the WPF host and composition/lifecycle owner.
- Core owns runtime infrastructure and shared models without WPF references.
- Nexus is a reserved/optional project that references Core but currently does
  not provide a shipped feature implementation.
- ConsoleUtils provides a developer-facing language-resource utility.
- Tests exercise Core and UI contracts.
- Benchmarks exercise Core parsing, scanning, modpack, and real-installation
  read-only inputs.

The detailed mechanism for each system belongs in
[02_Systems](../02_Systems/README.md), and user-visible behavior belongs in
[04_Application](../04_Application/README.md).
