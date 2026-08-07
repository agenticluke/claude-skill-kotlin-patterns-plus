# claude-skill-kotlin-patterns-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Stars: welcome](https://img.shields.io/badge/stars-welcome-orange)
![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-blue)
![Skill: v1.0](https://img.shields.io/badge/skill-v1.0-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (238,341 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A repository-aware Claude Code skill for writing, reviewing, and refactoring robust Kotlin with safer coroutines, null handling, state, Gradle builds, and Java interoperability.**

## 🎯 Why

Kotlin makes concise code easy. Correct Kotlin still requires deliberate choices.

This skill helps Kotlin, JVM, and Android developers catch nullable-value mistakes, unsafe shared state, blocking coroutine calls, leaked scopes, compatibility risks, and misleading defaults.

It plugs into your existing Claude Code workflow. It inspects the repository first, follows local conventions, recommends minimal changes, tests when tools are available, and reports compatibility impacts.

The guidance is packaged as a single skill file with zero runtime dependencies.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/kotlin-patterns-plus && curl -fsSL https://raw.githubusercontent.com/claude-skill-kotlin-patterns-plus/claude-skill-kotlin-patterns-plus/main/skill/SKILL.md -o ~/.claude/skills/kotlin-patterns-plus/SKILL.md
```

Restart Claude Code after installation.

## 🧩 Usage

Ask Claude Code to apply the skill while reviewing or changing Kotlin:

```text
Review this Kotlin module using kotlin-patterns-plus. Focus on coroutine
ownership, cancellation, shared state, null safety, and public API compatibility.
Make only the smallest safe changes, run relevant tests, and report impacts.
```

Expected output:

```text
Findings:
1. A repository-owned CoroutineScope is not cancelled.
2. A Java platform type crosses the module boundary without validation.
3. MutableStateFlow is exposed publicly.

Changes:
- Attached the scope to the existing lifecycle owner.
- Validated the platform type with requireNotNull at the boundary.
- Exposed StateFlow through asStateFlow().

Verification:
- Kotlin compilation passed.
- Relevant tests passed.
- No intentional public or binary API changes.
```

The skill can also guide implementation:

```text
Use kotlin-patterns-plus to add this feature while preserving the module's
current architecture, Gradle versions, formatting, and Java API behavior.
```

## 🔧 What we changed vs upstream

- Adds prominent ECC attribution and reframes the skill as an actionable workflow rather than a broad pattern catalog.
- Introduces repository-aware guidance: inspect toolchain versions, preserve existing conventions, make minimal changes, test, and report compatibility impacts.
- Strengthens coroutine, concurrency, Gradle secret-safety, Java interoperability, and public/binary compatibility rules.
- Makes null-safety guidance more precise by distinguishing nullable returns, domain results, exceptions, and legitimate defaults while warning against misleading fallbacks.
- Expands immutability guidance with ownership-boundary copies, deep-immutability caveats, controlled mutation, and concurrent-state considerations.

## 📄 License

This repository is licensed under the [MIT License](LICENSE).

The upstream MIT license and attribution are preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).