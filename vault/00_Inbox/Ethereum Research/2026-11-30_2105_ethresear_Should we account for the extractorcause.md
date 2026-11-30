---
source: "Ethereum Research"
source_type: research
title: "Should we account for the extractor-caused security loss?"
author: ""
pub_date: "Mon, 30 Nov 2026 10:09:05 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-11-30
sources:
  - "https://ethresear.ch/t/should-we-account-for-the-extractor-caused-security-loss/26314"
---
# Should we account for the extractor-caused security loss?

> 출처: [Ethereum Research](https://ethresear.ch/t/should-we-account-for-the-extractor-caused-security-loss/26314)  |  Mon, 30 Nov 2026 10:09:05 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 프로토콜에서 추출자(extractor)로 인해 발생하는 보안 손실을 어떻게 고려하고 해결해야 하는지에 대한 연구.

**리서치 앵글:** MEV 테마와 직접적으로 연관되며, 추출자로 인한 보안 손실이 DeFi 프로토콜 및 L2에 미칠 영향 분석에 중요.

## 원문 미리보기
<h1><a name="p-63168-should-we-account-for-the-extractor-caused-security-loss-1" class="anchor" href="https://ethresear.ch#p-63168-should-we-account-for-the-extractor-caused-security-loss-1" aria-label="Heading link"></a>Should we account for the extractor-caused security loss?</h1>
<p><em>Authors. Benedikt Wagner, Eylon Yogev.</em></p>
<p><em>Acknowledgements.</em> Thanks to Ron Rothblum, Mikhail Kudinov, Justin Drake, and the EF cryptography team for discussions on this topic.</p>
<h2><a name="p-63168-i-introduction-and-context-2" class="anchor" href="https://ethresear.ch#p-63168-i-introduct