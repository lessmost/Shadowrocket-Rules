# Selective upstream synchronization

## Intent

Port the upstream improvements recommended in the repository comparison and approved by the user on 2026-12-05. Apply configuration changes consistently to `Shadowrocket.conf`, `Shadowrocket-no-hijack-dns.conf`, and `Shadowrocket-alidns.conf`.

## Approach

Selectively port upstream changes rather than merging the entire upstream branch. A full merge also changes HSBC defaults, removes Grok AI routing, and adds optional Apple Intelligence, WebRTC, and direct-routing policies. Those changes are outside this synchronization. The user approved the recommended selective scope; continuing in the existing `kiro-aws-ai-routing` branch is the implementation choice.

## Scope

- Port the WeChat rules from `aa772bb` and `8b51c77`: exact DNS and multimedia domains, `qlogo.cn`, `qpic.cn`, `weixin.com`, `119.29.29.98/31`, and the upstream `always-real-ip` list.
- Port the four Tiger Brokers suffixes from `f6b1652` into `HK_Broker.list`.
- Port the exact Datadog intake domain from `099ff98` into `AI.list`.
- Port the exact `dm.wo.com.cn` rejection from `091d94e` before remote rule sets.
- Translate `always-real-ip` into Mihomo `dns.fake-ip-filter` without adding DIRECT routes or forcing system DNS. Preserve existing filtering entries and deduplicate.
- Regenerate `Clash-Verge-Rev.yaml` and document the imported changes and upstream commit references.

## Constraints

Preserve the three variants' update URLs, DNS servers, DNS hijacking differences, Google/AI Singapore defaults, Kiro/AWS and Grok AI rules, Fastmail direct routing, Bilibili workarounds, and HSBC Hong Kong default. Keep the current remote sources for other rule sets. Do not introduce dependencies. Leave unrelated `.claude/` files untouched. No commit or push is part of this implementation request.

## Validation

Use the existing Ruby test runner for converter behavior and variant consistency. Add regression cases that prove real-IP filtering does not force direct routing or system DNS, that exact rejection precedes rule sets, and that variant-specific DNS behavior survives. Run the complete suite, generation freshness check, Ruby syntax checks, and `git diff --check`. Device traffic validation is unavailable in this workspace.
