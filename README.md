 <div align="center">

# AZRA Programming Language

### An Independent Programming Language Research Project

**<span style="color:#FFD500">Structure First.</span> <span style="color:#800080">Built to Evolve.</span>**

[![GitHub Stars](https://img.shields.io/github/stars/AzraProject/Azralang?style=for-the-badge&color=FFD500&label=STARS)](https://github.com/AzraProject/Azralang/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/AzraProject/Azralang?style=for-the-badge&color=800080&label=ISSUES)](https://github.com/AzraProject/Azralang/issues)
[![Website](https://img.shields.io/badge/WEBSITE-azralang.online-111111?style=for-the-badge&logo=googlechrome&logoColor=FFD500)](https://azralang.online)

[Website](https://azralang.online) · [Playground](https://azralang.online/main) · [Specification](https://azralang.online/en-vers1) · [Research Blog](https://azralang.online/blog/) · [Community](https://azralang.online/community.html)

</div>

---


---

## Table of Contents

- [Introduction](#introduction)
- [Vision and Objectives](#vision-and-objectives)
- [Design Concepts](#design-concepts)
- [Language Architecture](#language-architecture)
- [Syntax Overview](#syntax-overview)
- [DBS](#dbs)
- [Target System](#target-system)
- [Development Status](#development-status)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Research Directions](#research-directions)
- [Community and Contributions](#community-and-contributions)
- [Project Information](#project-information)
- [License](#license)

## Introduction

**AZRA** is an independent programming language research and development project. It explores explicit source-code structure, distinctive language constructs, and alternative approaches to programming language architecture.

The project includes a published language specification, a browser-based playground, research articles, and a public GitHub repository.

Its compiler and broader execution infrastructure remain development goals. A concept described in the documentation should not automatically be interpreted as a feature implemented in a production-ready compiler.

## Vision and Objectives

AZRA investigates a central question:

> How can programming language design make source structure, language rules, and execution assumptions more explicit and easier to analyze?

The project's objectives include:

- Developing and documenting a distinct programming language.
- Defining consistent syntax and structural rules.
- Exploring alternative variable and control-flow models.
- Investigating compiler architecture and language tooling.
- Building an accessible environment for experimenting with AZRA.
- Creating an open project where developers and researchers can collaborate.

## Design Concepts

| Concept                        | Description                                               |
| ------------------------------ | --------------------------------------------------------- |
| Sequentially indexed variables | A distinctive indexed variable declaration model          |
| Dash-delimited declarations    | Variable definitions with explicit dash boundaries        |
| DBS                            | A dash-based structural separator concept                 |
| `Imvoke`                       | An execution-context declaration                          |
| `World-type`                   | An environment declaration                                |
| Explicit control flow          | Constructs including `is`, `reply`, `shoot`, and `wall()` |
| Classes and methods            | Custom object-oriented language constructs                |
| `Extract` and `Submit`         | Documented output and source-file processing constructs   |

These descriptions are an overview. The [official specification](https://azralang.online/en-vers1) is the primary reference for exact syntax and normative language rules.

## Language Architecture

AZRA's language design explores several related areas:

1. **Source structure:** How a source file is organized and delimited.
2. **Declarations:** How variables, classes, methods, and functions are expressed.
3. **Control flow:** How conditional branches are represented.
4. **Execution context:** How the source describes its intended environment.
5. **Structural validation:** How documented source rules can be checked mechanically.

The architecture is evolving. Proposed mechanisms and research directions must be distinguished from implemented behavior.

## Syntax Overview

The following is a short illustrative excerpt based on the project's documented syntax:

```azra
Imvoke(:"system/64/user")
World-type(:Azra | [ip=127.0.0.1])

-0value = 42-

Extract(:@0)

Submit(:1.azr)
```

For exact grammar, valid examples, restrictions, and current language rules, consult the [official AZRA specification](https://azralang.online/en-vers1).

### Documented Language Elements

| Element           | Documented Role                      |
| ----------------- | ------------------------------------ |
| `Imvoke(...)`     | Declares system or execution context |
| `World-type(...)` | Describes an execution environment   |
| `Class(...)`      | Declares a class                     |
| `Method(...)`     | Declares a method                    |
| `Func(...)`       | Declares a function                  |
| `is(...)`         | Starts a conditional branch          |
| `reply(...)`      | Adds a conditional branch            |
| `shoot()`         | Defines a fallback branch            |
| `wall()`          | Terminates a conditional structure   |
| `Extract(...)`    | Handles output                       |
| `Submit(...)`     | Marks source-file submission         |

The official specification takes precedence if an example or summary here differs from the current language rules.

## DBS

DBS is documented as a dash-based structural separator associated with code blocks.

The project should maintain one canonical expansion, definition, and validation rule for DBS across the website, specification, and repository.

Until that terminology is reconciled everywhere, this README intentionally avoids asserting competing expansions.

DBS is a structural language concept. It should not be described as a cryptographic signature, proof of program correctness, or guarantee of security.

See the [research blog](https://azralang.online/blog/) and the official specification for current documentation.

## Target System

The Target System is a documented AZRA design direction involving explicit execution-environment declarations.

The project describes constructs such as `Imvoke` and `World-type` as part of this direction.

Their actual enforcement, runtime behavior, and security properties must be evaluated against the current implementation rather than inferred from syntax alone.

Further reading: [Target System Research Article](https://azralang.online/blog/azra-target-system-explained).

## Development Status

AZRA is an evolving research and development project.

| Area                           | Publicly Documented Status |
| ------------------------------ | -------------------------- |
| Language vision                | Established                |
| Initial language specification | Published                  |
| Official website               | Available                  |
| Research blog                  | Available                  |
| Browser playground             | Available                  |
| Public GitHub repository       | Available                  |
| Lexer and parser               | Development direction      |
| Abstract Syntax Tree           | Development direction      |
| Standalone compiler            | Development direction      |
| Formal verification tools      | Research direction         |

This table is deliberately conservative. Update it when implementation evidence is available in the repository.

Do not mark a component complete solely because it appears in a proposal or specification.

## Roadmap

The following roadmap describes broad development directions, not guaranteed release dates:

1. **Language Foundations:** Refine syntax, terminology, grammar, and specification.
2. **Public Infrastructure:** Maintain the website, playground, and technical documentation.
3. **Open Development:** Improve tests, repository organization, and contribution workflows.
4. **Compiler Foundations:** Investigate and implement lexer, parser, and AST components.
5. **Execution Infrastructure:** Explore compiler or interpreter architecture.
6. **Developer Ecosystem:** Improve diagnostics, editor support, testing, and learning resources.

## Documentation

| Resource                                                   | Purpose                              |
| ---------------------------------------------------------- | ------------------------------------ |
| [Official Specification](https://azralang.online/en-vers1) | Canonical language rules             |
| [Interactive Playground](https://azralang.online/main)     | Browser-based experimentation        |
| [FAQ](https://azralang.online/FAQ)                         | Frequently asked questions           |
| [About AZRA](https://azralang.online/About)                | Project introduction                 |
| [Research Blog](https://azralang.online/blog/)             | Articles and research                |
| [Community](https://azralang.online/community.html)        | Community resources                  |
| [Team](https://azralang.online/team)                       | Project leadership and collaboration |

### Repository Documentation

- [Project Overview](docs/PROJECT_OVERVIEW.md)
- [Research Directions](docs/RESEARCH_DIRECTIONS.md)
- [Contributing Guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)

## Research Directions

AZRA's longer-term research interests include:

- Programming language theory.
- Compiler engineering.
- Grammar and semantic design.
- Structural validation.
- Type systems.
- Formal methods.
- Execution models.
- Developer tooling and language ergonomics.

These are areas of investigation, not claims that all corresponding capabilities are already implemented.

## Community and Contributions

AZRA welcomes thoughtful contributions from developers, students, researchers, technical writers, and people interested in programming language design.

Potential contribution areas include:

- Language syntax and grammar.
- Compiler architecture.
- Lexer, parser, and AST development.
- Testing and validation.
- Documentation and tutorials.
- Research and technical review.
- Website and playground improvements.
- Developer tools and editor support.

### How to Get Involved

1. Read the [official specification](https://azralang.online/en-vers1).
2. Explore the repository and existing [issues](https://github.com/AzraProject/Azralang/issues).
3. Review [CONTRIBUTING.md](CONTRIBUTING.md).
4. Open an issue to discuss a proposal or report a reproducible problem.
5. Submit a focused pull request when ready.

**Interested in helping shape a programming language from its foundations? Contributions and constructive technical discussion are welcome.**

## Project Information

| Field            | Information                                                                        |
| ---------------- | ---------------------------------------------------------------------------------- |
| Project          | AZRA Programming Language                                                          |
| Organization     | AzraProject                                                                        |
| Category         | Programming Language Research and Development                                      |
| Project Origin   | Spring 2025                                                                        |
| Official Website | [https://azralang.online](https://azralang.online)                                 |
| Repository       | [https://github.com/AzraProject/Azralang](https://github.com/AzraProject/Azralang) |
| Contact          | [info@azralang.online](mailto\:info@azralang.online)                               |

## License

No license is currently declared by this README.

Until an approved license is added to the repository as a `LICENSE` file, do not assume that the project is distributed under MIT or another open-source license.

---

\<p align="center">   \<strong>AZRA — Structure First. Built to Evolve.\</strong>\<br>   An independent effort to explore new possibilities in programming language design.   \<br>\<br>   \<a href="[https://azralang.online](https://azralang.online)">Website\</a> ·   \<a href="[https://github.com/AzraProject/Azralang](https://github.com/AzraProject/Azralang)">GitHub\</a> ·   \<a href="[https://azralang.online/main](https://azralang.online/main)">Playground\</a> \</p>
