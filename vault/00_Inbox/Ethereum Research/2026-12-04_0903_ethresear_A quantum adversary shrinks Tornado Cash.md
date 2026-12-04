---
source: "Ethereum Research"
source_type: research
title: "A quantum adversary shrinks Tornado Cash anonymity set by 7x"
author: ""
pub_date: "Thu, 03 Dec 2026 13:54:33 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-04
sources:
  - "https://ethresear.ch/t/a-quantum-adversary-shrinks-tornado-cash-anonymity-set-by-7x/26329"
---
# A quantum adversary shrinks Tornado Cash anonymity set by 7x

> 출처: [Ethereum Research](https://ethresear.ch/t/a-quantum-adversary-shrinks-tornado-cash-anonymity-set-by-7x/26329)  |  Thu, 03 Dec 2026 13:54:33 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** 양자 컴퓨터가 토네이도 캐시의 Groth16 증명을 무력화하여 익명성 세트를 7배 축소시키고 과거 트랜잭션의 추적 가능성을 높인다는 연구 분석입니다.

**리서치 앵글:** 기관 DeFi 도입 및 프라이버시 프로토콜 보안 측면에서 양자 컴퓨팅 위협이더리움 생태계에 미치는 시사점을 분석할 수 있습니다.

## 원문 미리보기
<p><em>with <a class="mention" href="https://ethresear.ch/u/keewoolee">@keewoolee</a> and <a class="mention" href="https://ethresear.ch/u/donnoh">@donnoh</a></em></p>
<p>It is well understood that a cryptographically relevant quantum computer would break the soundness of Groth16, and with it <a href="https://berkeley-defi.github.io/assets/material/Tornado%20Cash%20Whitepaper.pdf" rel="noopener nofollow ugc">Tornado Cash</a>. What seems less clear is the extent to which privacy would be impacted, i.e. whether an attacker could retroactively link nullifier hashes to commitments. The common answe