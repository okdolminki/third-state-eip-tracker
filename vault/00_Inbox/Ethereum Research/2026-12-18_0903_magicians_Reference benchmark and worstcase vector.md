---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Reference benchmark and worst-case vectors for PQ signature precompiles (EIP-8051, EIP-8355, EIP-8538)"
author: ""
pub_date: "Thu, 17 Dec 2026 18:06:43 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-18
sources:
  - "https://ethereum-magicians.org/t/reference-benchmark-and-worst-case-vectors-for-pq-signature-precompiles-eip-8051-eip-8355-eip-8538/30829"
---
# Reference benchmark and worst-case vectors for PQ signature precompiles (EIP-8051, EIP-8355, EIP-8538)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/reference-benchmark-and-worst-case-vectors-for-pq-signature-precompiles-eip-8051-eip-8355-eip-8538/30829)  |  Thu, 17 Dec 2026 18:06:43 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** NIST 포스트 퀀텀 서명 사전 컴파일(EIP-8051, 8355, 8538)에 대한 가스 벤치마크와 최악의 시나리오 벡터를 분석한 연구입니다.

**리서치 앵글:** 양자 저항성 도입은 장기적으로 이더리움 기반 DeFi 및 계정 추상화(EIP-7702)의 보안 인프라에 중요한 영향을 미칩니다.

## 원문 미리보기
<p>Three EIPs propose precompiles for NIST post-quantum signatures, and each sets its gas from a ratio to ECRECOVER. I have been posting measurements in each thread. This topic puts the method, the numbers and the test vectors in one place, so the EIP threads can stay about the EIPs.</p>
<p>Repo (MIT, everything reproducible): <a href="https://github.com/andreolf/mldsa-gas-bench" class="inline-onebox" rel="noopener nofollow ugc">GitHub - andreolf/mldsa-gas-bench: Gas benchmark for the EIP-8051 ML-DSA verification precompile: Go and Rust libraries vs ECRECOVER, on x86-64 and Apple Silicon · Git