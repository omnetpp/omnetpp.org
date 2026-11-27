---
layout: post
title: VS Code Support for OMNeT++
category: Software
excerpt: |
    Many OMNeT++ users write their models in Visual Studio Code instead of the
    Eclipse-based OMNeT++ IDE, but so far VS Code has given them little help with
    NED, MSG and INI files. The new OMNeT++ Development Environment extension
    changes that. It brings full NED, MSG and INI editing to VS Code, together with
    cross-language navigation and refactoring, a graphical NED preview, and the
    Sequence Chart and Event Log tools. It does not replace the OMNeT++ IDE, which
    continues to ship with OMNeT++. It gives users who prefer VS Code proper support
    in the editor they already use. To install it, search for "OMNeT++" in the
    Extensions view of VS Code.
---
Over the past years, more and more OMNeT++ users have moved their model
development to Visual Studio Code. Some already use it for the rest of their
work, some prefer its lightweight editing and remote development features, and
some want to use the AI coding assistants that are built around it. Until now,
they had good C++ support there but little or no help with NED, MSG and INI
files, which are what actually make up an OMNeT++ model.

We want to support these users, so we are releasing the first stable version of
the **OMNeT++ Development Environment**, a VS Code extension for the NED, MSG
and INI languages.

The extension is not a replacement for the Eclipse-based OMNeT++ IDE. The IDE
continues to ship with OMNeT++ and is still the place for the graphical NED
editor, launching and debugging simulations, and the Analysis Tool. The extension
is an additional option, so that you get first-class OMNeT++ support whichever
editor you choose.

The extension does not need an OMNeT++ installation: the built-in NED types and
the configuration options are bundled, so you can open and check a model on any
machine.

To install it, open the Extensions view in VS Code (Ctrl+Shift+X, or Cmd+Shift+X
on macOS), search for "OMNeT++", and click Install. The same works in VSCodium,
Cursor and other VS Code-compatible editors. These get their extensions from the
[Open VSX Registry](https://open-vsx.org/extension/opensim/omnetpp-vscode) instead
of Microsoft's [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=opensim.omnetpp-vscode),
and the extension is published on both. For offline installation, download the
`.vsix` file from the [GitHub releases page](https://github.com/omnetpp/omnetpp-vscode/releases/latest).

Highlights:

* **Editing support** for NED, MSG and INI files: syntax highlighting, context-aware
  content assist, formatting, snippets, and diagnostics with quick fixes, including
  full validation of INI configuration options.
* **Cross-language navigation and refactoring** (NED, MSG, INI and C++): go-to-definition,
  find references, rename, and type hierarchy, including jumps from a NED type to its
  C++ class and from a NED parameter to the C++ code that reads it. `Alt+O` switches
  between a module's `.cc`, `.h` and `.ned` files. INI keys are resolved against the
  module tree of the selected network, and dead keys and type conflicts are flagged.
* **Module Parameters view**: pick a configuration and see every parameter of the
  network with the value the simulation will actually use, and which ones are
  still unassigned.
* **Impact analysis**: a "Used By" view, reference counts, and "Show Impact" to see
  what breaks if you change a type.
* **Graphical NED preview** with the same icons, display strings and auto-layout as
  the Eclipse-based IDE. It follows the cursor, updates as you type, and clicking a
  submodule takes you to its declaration. The preview is read-only, which matches how
  NED is mostly written in practice: as text, with the graphical view serving to check
  structure and layout.
* **Sequence Chart and Event Log** for `.elog` files, ported from the Eclipse-based
  IDE. They handle multi-gigabyte event logs and can follow a running simulation.
* **NED documentation generation** in HTML, Markdown or reStructuredText format.
* **Command-line tools**: `opp_lint` (linter for CI and pre-commit hooks), `opp_docgen`
  (documentation generator), `opp_lsp` (the language server, for Neovim, Helix, Emacs
  and other LSP editors), and `opp_ide_mcp` (MCP server). Install them from the
  extension, or with `npm install -g @omnetpp/opp-tools`.
* **AI agent support**: MCP tools that let an AI agent query and safely refactor your
  model, and an "OMNeT++: Set Up AI Agents…" command that installs OMNeT++ skills,
  the MCP server and a lint hook into Claude Code, Codex and Devin, and the skills
  into GitHub Copilot. Copilot in VS Code gets the MCP tools without any setup.

The extension is free for noncommercial use, on the same conditions as the OMNeT++
simulation kernel's Academic Public License. Commercial use requires an
[OMNEST](https://omnest.com) license.

Read the [User Guide](https://github.com/omnetpp/omnetpp-vscode/blob/main/docs/USER_GUIDE.md)
for details on every feature.
