 <div align="center">

# AZRA Programming Language

### A Research-Driven Deterministic Programming Language

**Formal Language Design · Structural Validation · Security-Oriented Computing**

[![GitHub Stars](https://img.shields.io/github/stars/AzraProject/Azralang?style=for-the-badge&color=800080&labelColor=111111)](https://github.com/AzraProject/Azralang)
[![License](https://img.shields.io/badge/License-MIT-D4AF37?style=for-the-badge&labelColor=111111)](https://opensource.org/licenses/MIT)
[![Website](https://img.shields.io/badge/Website-azralang.online-800080?style=for-the-badge&labelColor=111111)](https://azralang.online)
[![Development](https://img.shields.io/badge/Status-Active_Research-00BFA6?style=for-the-badge&labelColor=111111)](https://github.com/AzraProject/Azralang)

**Designed to Make Program Structure Explicit, Deterministic, and Verifiable.**

[Official Website](https://azralang.online) ·
[Interactive Playground](https://azralang.online/main) ·
[Language Specification](https://azralang.online/en-vers1) ·
[Research Blog](https://azralang.online/blog/) ·
[GitHub Organization](https://github.com/AzraProject)

</div>

---

## Table of Contents

- [Introduction](#introduction)
- [Project Vision](#project-vision)
- [Core Design Principles](#core-design-principles)
- [Language Architecture](#language-architecture)
- [Quick Start](#quick-start)
- [AZRA Syntax](#azra-syntax)
- [Core Language Features](#core-language-features)
- [DBS Structural Validation](#dbs-structural-validation)
- [Target System](#target-system)
- [AZRA and Other Programming Languages](#azra-and-other-programming-languages)
- [Current Development Status](#current-development-status)
- [Roadmap](#roadmap)
- [Documentation and Research](#documentation-and-research)
- [AI and Machine-Readable Resources](#ai-and-machine-readable-resources)
- [Contributing](#contributing)
- [Project Information](#project-information)
- [License](#license)

---

## Introduction

**AZRA** is an independent, research-driven programming language project focused on deterministic language design, explicit program structure, and security-oriented computing.

AZRA explores an alternative approach to conventional programming syntax through a collection of original language concepts, including:

- Sequentially indexed variables.
- Dash-delimited variable definitions.
- Dash Block Separator (DBS).
- Explicit execution-environment declarations.
- Structured conditional chains.
- Custom classes, methods, and functions.
- Explicit file boundaries and processing declarations.

The objective is to make the structure and organization of a program more explicit and mechanically checkable.

AZRA is being developed with long-term research directions involving formal verification, cryptographic computing, distributed systems, and specialized computing environments.

> **Development notice:** AZRA is under active development. Its official language specification and browser-based playground are available, while the standalone compiler and complete execution infrastructure remain under development. The design goals described here should not be interpreted as guarantees of a released production compiler.

---

## Project Vision

AZRA began with a broader question:

**Can programming languages be designed around explicit structural rules, predictable execution models, and stronger machine-checkable constraints?**

Rather than simply introducing another syntax, AZRA explores a different relationship between source code, execution environments, and structural validation.

Its long-term research vision extends beyond conventional software development into specialized computing systems and potential Neuro-Level Language research.

The project distinguishes between:

1. **The AZRA Language:** Its syntax, grammar, structural rules, and execution model.
2. **The AZRA Project:** The broader research, infrastructure, development tools, community, and long-term technological vision.

---

## Core Design Principles

| Principle | Description |
|---|---|
| Deterministic Language Design | Explicit syntax and ordered structural rules intended to reduce ambiguity. |
| Structural Validation | DBS separators encode the expected number of lines in a code block. |
| Security-Oriented Architecture | Explicit execution-environment declarations and controlled file relationships. |
| Strict Variable Grammar | Sequential indexing and defined naming and assignment rules. |
| Explicit Control Flow | A fixed conditional sequence using `is`, `reply`, `shoot`, and `wall()`. |
| Extensible Language Architecture | Research into custom types, compiler infrastructure, and specialized execution environments. |

These principles describe AZRA's design direction. Their full enforcement depends on the implementation of the compiler and execution infrastructure.

---

## Language Architecture

AZRA introduces several distinctive language mechanisms.

### 1. Variable Structure

Variables use a numbered, dash-delimited format:

```azra
-0name = "Amir"-
-1age = 16-
-2score = 98.5-
```

Each variable has:

- A sequential numerical index.
- A valid variable name.
- An assigned value.
- A mandatory opening and closing dash.

### 2. Dash Block Separator (DBS)

DBS is a structural rule requiring a separator consisting exclusively of dashes after a code block.

The separator length corresponds to the number of lines in the preceding block.

### 3. Target System

AZRA introduces explicit execution-environment declarations through:

```azra
Imvoke(:"system/64/user")
World-type(:Azra | [ip=127.0.0.1])
```

These declarations form part of AZRA's proposed environment-identification and authorization model.

### 4. Explicit Control Flow

Conditional execution follows a defined sequence:

```azra
is(:condition) ->
    turn(:result)
reply(:another_condition) ->
    turn(:another_result)
shoot() ->
    turn(:fallback)
wall()
```

The order of these elements is part of the language specification.

---

## Quick Start

AZRA currently provides a browser-based environment for exploring its syntax and language concepts.

### Try AZRA

**[Open the Interactive AZRA Playground](https://azralang.online/main)**

### Basic Workflow

1. Open the official playground.
2. Create a source file using a numeric filename, such as `1.azr`.
3. Start with the required `Imvoke` and `World-type` declarations.
4. Define variables using sequential indices.
5. Write your language structures and logic.
6. Apply DBS separators to the required blocks.
7. Add the processing declaration and final `Submit` instruction.

For the complete language rules, consult the [official AZRA Cipher Syntax specification](https://azralang.online/en-vers1).

---

## AZRA Syntax

### A Complete Language Example

The following example demonstrates classes, methods, functions, variables, conditional logic, and output.

```azra
Imvoke(:"system/64/user")
World-type(:Azra | [ip=127.0.0.1])
--

-0p = Person("Armin", 17)-
-1res = p:category()-
--

Class(:Person | [name:str, age:int])
    Method(:category) ->str
        is(:@age >= 60) ->
            turn(:Senior)
        reply(:@age >= 30) ->
            turn(:Adult)
        reply(:check_teen(@age)) ->
            turn(:Teen)
        shoot() ->
            turn(:Child)
        wall()
-----------

Func(:check_teen, age)
    is(:age >= 13 && age < 20) ->
        turn(:true)
    shoot() ->
        turn(:false)
    wall()
------

Extract(:@1)
-
Delog{int, str}
Submit(:22.azr)
```

The example illustrates the language's current documented syntax. It is not a claim that the standalone compiler has been released.

### File Structure

| Instruction | Purpose |
|---|---|
| `Imvoke(...)` | Declares the execution system and authorization context. |
| `World-type(...)` | Defines the execution environment. |
| `Delog{...}` | Declares the data types selected for processing. |
| `Submit(...)` | Marks the end of the source file. |

`Submit` must be the final instruction.

### Variable Definitions

General structure:

```azra
-<index><name> = <value>-
```

Examples:

```azra
-0x = 100-
-1name = "AZRA"-
-2message = Hello World-
-3version = 1.0-
```

Rules:

- Indexing starts at zero.
- Indices must be sequential.
- Gaps and negative indices are prohibited.
- Variable names must begin with a letter.
- Letters, underscores, and digits after a letter are supported.
- Each definition occupies one line.
- Single quotes are not permitted.
- Double quotes are used for long strings and recommended for multi-word values.

### Classes and Methods

Class declaration:

```azra
Class(:Person | [name:str, age:int])
-
```

Method declaration:

```azra
Method(:greet) ->str
    turn(:Hello)
--
```

Methods belong to classes and can return values using `turn`.

### Functions

Functions are independent logical structures:

```azra
Func(:check_age, age)
    is(:age >= 18) ->
        turn(:true)
    shoot() ->
        turn(:false)
    wall()
------
```

### Output

AZRA uses `Extract` to output literals and supported references:

```azra
Extract(:Hello World)
```

```azra
Extract(:@1)
```

### Conditional Logic

AZRA's conditional chain uses four structural elements:

| Keyword | Purpose |
|---|---|
| `is` | Primary condition |
| `reply` | Additional conditional branch |
| `shoot` | Fallback branch |
| `wall()` | Terminates the conditional chain |

Only the first matching branch is intended to execute.

---

## DBS Structural Validation

**DBS — Dash Block Separator** is one of AZRA's defining language concepts.

A DBS separator consists only of dash characters.

Its length must equal the number of lines in the preceding block.

### Example: Two-Line Block

```azra
-0x = Hello World-
Extract(:Hello World)
--
```

The block contains two lines, so its DBS separator contains two dashes.

### Example: Three-Line Block

```azra
-0x = 10-
-1y = 20-
Extract(:@0)
---
```

The block contains three lines, so its DBS separator contains three dashes.

### DBS Error Categories

| Error | Description |
|---|---|
| `DBS-Mismatch` | Separator length does not match the block line count. |
| `DBS-Missing` | A required separator is absent. |
| `DBS-Invalid` | The separator contains invalid characters. |

DBS is a structural consistency mechanism. It should not be confused with a cryptographic signature, digital authentication, or a complete proof of program correctness.

---

## Target System

The Target System is AZRA's approach to describing the execution environment associated with a source file.

Two instructions define its current documented structure:

```azra
Imvoke(:"system/64/user.001.alpha")
World-type(:Azra | [ip=127.0.0.1])
```

The intended design includes:

- Explicit system identification.
- Environment declarations.
- Execution authorization rules.
- A future specialized AZRA execution device.

The implementation and enforcement of these concepts remain part of the project's development roadmap.

Read more:

[The Target System: How AZRA Locks Code to a Single Machine](https://azralang.online/blog/azra-target-system-explained)

---

## AZRA and Other Programming Languages

AZRA explores a different approach to language structure compared with established languages.

| Concept | Conventional Language Approach | AZRA Design |
|---|---|---|
| Variable definitions | Language-dependent naming and assignment | Sequentially indexed definitions |
| Block boundaries | Braces, indentation, or keywords | DBS structural separators |
| Conditional logic | Language-dependent branching syntax | Ordered conditional chain |
| Execution environment | Often configured externally | Explicit file declarations |
| Source filenames | Generally flexible | Numeric-only filenames |
| Language interoperability | Language-dependent imports and interfaces | Research into conversion to AZRA source |

This is a conceptual comparison of language design, not a benchmark or a claim that AZRA currently outperforms established programming languages.

---

## Current Development Status

AZRA is currently in its open-source ecosystem and specification development stage.

| Component | Status |
|---|---|
| Language philosophy | Complete |
| Initial language specification | Published |
| Official website | Available |
| Research blog | Available |
| Browser playground | Available |
| GitHub ecosystem | In progress |
| Lexer | Planned |
| Parser | Planned |
| Abstract Syntax Tree (AST) | Planned |
| Standalone compiler | Planned |
| Compiler Alpha | Planned |
| Formal verification toolkit | Planned |
| Community development tools | Planned |

**Important:** The presence of a documented language feature does not automatically mean that it is implemented in a released standalone compiler.

---

## Roadmap

```text
PHASE 1 — Language Philosophy & Formal Specifications
STATUS: COMPLETE

PHASE 2 — Official Web Infrastructure & Documentation
STATUS: COMPLETE

PHASE 3 — Open-Source Ecosystem
STATUS: IN PROGRESS

PHASE 4 — Lexer, Parser & Abstract Syntax Tree
STATUS: PLANNED

PHASE 5 — Compiler / Interpreter Core Alpha
STATUS: PLANNED

PHASE 6 — Community Development Kit & Verification Tools
STATUS: PLANNED
```

The roadmap represents the project's intended development sequence and may evolve as research progresses.

---

## Documentation and Research

Explore AZRA's official resources:

### Language Documentation

- [Official Language Specification](https://azralang.online/en-vers1)
- [Interactive Playground](https://azralang.online/main)
- [Frequently Asked Questions](https://azralang.online/FAQ)
- [About AZRA](https://azralang.online/About)

### Technical Articles

- [What Is AZRA? The Language, the Project, and the Vision](https://azralang.online/blog/what-is-azra-vision)
- [Your First AZRA Program: A Practical Walkthrough](https://azralang.online/blog/first-azra-program-python-comparison)
- [Why AZRA Files Can Only Be Named With Numbers](https://azralang.online/blog/azra-numeric-filenames)
- [The Target System Explained](https://azralang.online/blog/azra-target-system-explained)
- [The Elastic Paradox](https://azralang.online/blog/elastic-paradox-azra-consciousness)
- [Cross-Language Code Conversion](https://azralang.online/blog/azra-cross-language-conversion)

### Project Resources

- [Official Website](https://azralang.online)
- [International Website](https://global.azralang.online)
- [Official Blog](https://azralang.online/blog/)
- [Developer Community](https://azralang.online/community.html)
- [GitHub Organization](https://github.com/AzraProject)

---

## AI and Machine-Readable Resources

AZRA maintains dedicated reference documents to make its language design, terminology, specifications, and development status easier for automated systems and AI assistants to understand.

| Resource | Purpose |
|---|---|
| [llms.txt](https://azralang.online/llms.txt) | Concise project overview and primary reference links. |
| [llms-full.txt](https://azralang.online/llms-full.txt) | Extended project, language, and specification context. |
| [Official Specification](https://azralang.online/en-vers1) | Canonical language syntax reference. |
| [Research Blog](https://azralang.online/blog/) | Technical explanations and project updates. |
| [GitHub Repository](https://github.com/AzraProject/Azralang) | Public source and project development information. |

These resources are intended to improve machine-readable project documentation and help search engines, crawlers, and AI assistants identify authoritative AZRA information.

For accurate technical information, the official language specification and repository should take precedence over informal summaries.

---

## Contributing

AZRA welcomes developers, programming-language researchers, compiler engineers, and contributors interested in language architecture.

Potential areas of contribution include:

- Lexer and parser development.
- Grammar design.
- Abstract Syntax Tree architecture.
- Compiler engineering.
- Language testing.
- Documentation and tutorials.
- Formal methods research.
- Development tooling.

### How to Contribute

1. Explore the official specification.
2. Review the existing repository.
3. Open an issue describing your proposed improvement.
4. Discuss significant language changes before implementation.
5. Submit a pull request when contribution guidelines are available.

[Open an Issue](https://github.com/AzraProject/Azralang/issues)

---

## Project Information

| Field | Information |
|---|---|
| Project | AZRA Programming Language |
| Organization | AzraProject |
| Category | Programming Language / Computer Science |
| Development Model | Open Source |
| License | MIT |
| Official Website | https://azralang.online |
| Main Repository | https://github.com/AzraProject/Azralang |
| Contact | info@azralang.online |
| Initial Project Spark | Spring 2025 |

### Project Leadership

AZRA was founded by Amirreza Fakhrai Nejad, who leads the language's design, research direction, and development.

The project is based in Tehran, Iran, and is intended to grow into an international open-source research and development community.

---

## License

AZRA is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for complete licensing terms.

---

<div align="center">

### Driven by Logic. Built for Certainty.

**AZRA — Exploring a More Explicit Approach to Programming Language Design.**

[Website](https://azralang.online) · [GitHub](https://github.com/AzraProject/Azralang) · [Playground](https://azralang.online/main)

**Developed by AzraProject**

</div>
