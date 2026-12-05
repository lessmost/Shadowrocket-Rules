# Selective Upstream Sync Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Import the four approved upstream improvements into every maintained configuration without changing the fork's existing policies.

**Architecture:** Selectively port rule changes into existing lists and three Shadowrocket configurations. Extend the existing Mihomo converter to preserve real-IP DNS behavior without changing routing, then regenerate its YAML.

**Tech Stack:** Shadowrocket rule syntax, Ruby standard library, Mihomo YAML.

**Spec:** `docs/superpowers/specs/2026-12-05-selective-upstream-sync-design.md`

## Global Constraints

Preserve variant-specific DNS and update URLs, Singapore defaults, Kiro/AWS, Grok, Fastmail, Bilibili, and HSBC Hong Kong routing. Keep other remote rule sources. No new dependencies, unrelated `.claude/` edits, commits, or pushes.

## Review Focus

- Real-IP filtering must not add DIRECT rules or force system DNS.
- Exact and wildcard real-IP entries must coexist with existing filter entries without duplicates.
- All three variants must have identical routing and proxy groups while retaining their DNS differences.
- The exact `dm.wo.com.cn` rejection must precede remote rule sets without blocking other `wo.com.cn` hosts.
- Imported domains must not remove AWS/Grok policies or change the fork's preferred exits.

### Task 1: Preserve real-IP DNS behavior in Mihomo

**Files:** Modify `scripts/build-mihomo-config.rb` and `scripts/test_build_mihomo_config.rb`.

**Interfaces:** `MihomoConfig.dns(general, hosts, fake_ip_filter)` continues returning the DNS mapping; consume `general['always-real-ip']` with existing `list` and `mihomo_domain` helpers.

- [x] Add a converter test using exact `dns.weixin.qq.com`, wildcard `*.qpic.cn`, and duplicate entries. Assert the DNS filter contains each normalized value once, routing still uses the source policy, and no system-DNS override is created for the entries.
- [x] Run `ruby scripts/test_build_mihomo_config.rb`; expect the new case to fail because the filter ignores `always-real-ip`.
- [x] Append normalized real-IP entries to the existing DNS filter before its final deduplication.
- [x] Run the full test suite; expect all tests to pass.

### Task 2: Port approved rules to all configurations

**Files:** Modify `AI.list`, `HK_Broker.list`, all three `Shadowrocket*.conf` files, `README.md`, `Clash-Verge-Rev.yaml`, and existing Ruby tests.

**Interfaces:** Consume the converter from Task 1. Preserve all three configurations' `[Rule]` and `[Proxy Group]` equivalence; only their existing DNS settings and update URLs differ.

- [x] Add regression coverage for each variant's WeChat routing, real-IP filtering, early exact rejection, preserved defaults and DNS differences; check the selected Datadog/Tiger domains match the corresponding list and avoid suffix overmatching.
- [x] Run the suite and confirm failures name the absent upstream rules.
- [x] Port the approved changes from `aa772bb`, `8b51c77`, `f6b1652`, `091d94e`, and `099ff98`. Retain current remote list sources and document the selected scope and provenance in README.
- [x] Run `ruby scripts/build-mihomo-config.rb`, then the complete test suite, `ruby scripts/build-mihomo-config.rb --check`, Ruby syntax checks, and `git diff --check`. Expect valid, current output and zero failures.
- [x] Review the resulting diff for policy preservation and variant consistency. Obtain one independent read-only review of the finished changes and resolve concrete findings before reporting completion.
