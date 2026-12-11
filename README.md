[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextForm

> This private repository is initialized from the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextForm/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextForm)

> **Localization standard:** English is the canonical, default and fallback language; German, Turkish and Arabic are required selectable translations. Existing additional languages may be retained. See [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Repository and module dependencies

- **Independent product repository:** [NextForm](https://github.com/human-centered-computing/nextform)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.md)
- [NextVote](https://github.com/human-centered-computing/nextvote) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVote/README.md)

## Purpose

NextForm is the NextLife application workspace for forms, data collection, validation, and structured submissions.

## Design and acceptance criteria (proposed)

Specify accessible field labels, validation, consent and data minimization, multilingual form definitions and submission permissions.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextForm app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextForm). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.
