<h1 align="center">Nova Code Editor Pro - Full-Stack Source Code Editor on Windows 10/11</h1>

<p align="center"><i>Nova Code Editor Pro is a multi-language code editor for Windows with syntax highlighting, an integrated debugger, git diff views, and an extension marketplace. It is aimed at full-stack developers who write across several languages in a single workday and want one window for editing, debugging, and reviewing changes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-23a5d5?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Nova Code Editor Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://vladimirchauhan.github.io/nova-code-editor-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nova Code Editor Pro

Nova Code Editor Pro is a desktop source code editor published by Nova Software for Windows 10 and Windows 11. It belongs to the same category as general-purpose editors such as Visual Studio Code and Sublime Text, and it differs from them by shipping the debugger and the git diff view as parts of the core install rather than as add-ons you assemble yourself. The editor is built around a project folder rather than open files alone, so indexing, search, and source control always read the same working tree.

It was written for people whose repositories mix front-end and back-end code: a React or Vue client next to a Node, Python, or Go service, with config and database files in between. Nova opens all of those in one workspace with highlighting and bracket matching per language, and it sits beside a terminal, a browser, and a database client without asking for exclusive control of any of them. Files edited elsewhere on disk are picked up when the window regains focus.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 version 22H2 or later |
| CPU | Dual-core x64 at 1.6 GHz | Quad-core x64 at 2.5 GHz or higher |
| RAM | 4 GB | 8 GB or more for large repositories |
| GPU or network | DirectX 10 capable display adapter | DirectX 11 adapter, network access for the extension marketplace |
| Storage | 500 MB free for the application | 2 GB free for application, extensions, and search indexes |
| Workspace size | Single folder up to 50,000 files | Repositories up to 500,000 files with indexing enabled |

## What It Does

* Highlights source code in more than forty languages and switches grammars automatically based on the file extension or the first line of the file.
* Debugs running programs through an integrated debugger that attaches to Node, Python, .NET, and Go processes with breakpoints, call stacks, and variable watches.
* Shows git changes side by side in a diff view that marks added, removed, and modified lines before you commit.
* Installs extensions from a built-in marketplace, including language servers, linters, formatters, and themes.
* Indexes the open project folder so that go-to-definition, find-all-references, and project-wide search return results without leaving the editor.
* Runs build and test tasks from a task runner that reads the scripts already defined in the project's package.json, Makefile, or pyproject.toml.
* Opens very large files and log output in a read-only viewer that stays responsive beyond the limits of the normal editing buffer.

## Why It's Useful

A repository with a client folder and a server folder usually means switching between two or three tools to follow one change. Nova keeps both halves open in a single project, so when an API response changes you can edit the handler and the calling code with the same search index and the same source control panel in front of you. The git diff view is the part people notice first, because reviewing your own changes before a commit stops being a separate step you forget.

The debugger being present from the first launch removes a setup hurdle that catches many people. Setting a breakpoint in a running Node process is a matter of picking the launch configuration from the debug panel, not installing and wiring a separate tool. For someone learning a second language, that gap between writing code and seeing it execute is where most of the frustration lives.

Large generated files and logs are another common snag: most editors either refuse them or slow down badly. Nova falls back to a read-only viewer for oversized files, which means you can still scroll through a multi-gigabyte log to find the line that matters without waiting for the editor to load it into an editable buffer.

## Getting Started

1. Run the Nova Code Editor Pro installer and accept the default install location, then launch the editor from the Start menu.
2. Choose File > Open Folder and select the root of a project you already work on, so that indexing and source control have a workspace to read.
3. Open Settings > Editor and set the default font size and tab behavior to match your team's conventions, since these apply to every file you open afterward.
4. Open the Extensions panel, search for the language server or linter for your main language, and install it.
5. Press Ctrl+Shift+F, type a function name you know exists in the project, and confirm that search returns matches from more than one folder.

## Common Tasks

**Set a breakpoint in a Node service.** Open the file, click in the gutter next to the line you want to pause on, then open the Run and Debug panel and start the Node launch configuration. Execution stops at the breakpoint with the call stack and local variables visible on the left.

**Review changes before committing.** Open the Source Control panel to see every modified file in the project, then click a file to open its diff view side by side. Stage the files you want and write the commit message in the same panel.

**Follow a function into another package.** Right-click the function name and choose Go to Definition, or press F12. Nova opens the defining file even when it lives in a dependency folder outside the current directory.

**Run the project's test script.** Open Terminal > Run Task and pick the test entry that Nova read from package.json, Makefile, or pyproject.toml. Output appears in a terminal panel inside the editor window.

## FAQ

### Does Nova Code Editor Pro keep working when the network is down?

Yes for editing, debugging, and git operations. The extension marketplace needs a connection to browse and install new extensions, but anything already installed continues to work offline.

### Can I open a repository that lives on a network share or a WSL path?

You can open folders on mapped network drives and on WSL paths through the Open Folder dialog. Indexing is slower on network shares, and the editor recommends keeping the search index local when the share is high latency.

### How does the editor handle merge conflicts?

Conflicted files open in a three-way view showing your changes, the incoming changes, and the common ancestor. You resolve each hunk inline and save, and the file is marked resolved in the Source Control panel.

### Can I use my existing settings and keybindings from another editor?

Nova imports keybinding sets and theme files from Visual Studio Code and Sublime Text through Settings > Import. Language-specific settings carry over where the extension identifiers match.

## Notes

Nova Code Editor Pro is a product of Nova Software. Windows is a trademark of Microsoft Corporation. Visual Studio Code is a trademark of Microsoft Corporation, and Sublime Text is a trademark of Sublime HQ Pty Ltd. Other product names mentioned are the property of their respective owners.