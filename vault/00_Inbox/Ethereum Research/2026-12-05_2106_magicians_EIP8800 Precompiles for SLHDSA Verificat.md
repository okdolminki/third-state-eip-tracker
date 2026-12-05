---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8800 Precompiles for SLH-DSA Verification"
author: ""
pub_date: "Sat, 05 Dec 2026 07:54:45 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/eip-8800-precompiles-for-slh-dsa-verification/30620"
---
# EIP-8800 Precompiles for SLH-DSA Verification

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8800-precompiles-for-slh-dsa-verification/30620)  |  Sat, 05 Dec 2026 07:54:45 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8800은 FIPS 205 기반의 SLH-DSA 서명 검증을 위한 3개의 프리컴파일을 추가하여 온체인에서 효율적인 해시 기반 서명 검증을 가능하게 합니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 양자 저항성 보안 도입 관점에서 스마트 컨트랙트 지갑과 L2 확장성에 중장기적 영향을 미칠 수 있습니다.

## 원문 미리보기
<p>Ethereum has a draft verifier for the lattice signature family. EIP-8355 adds precompiles for ML-DSA under FIPS 204. It has no verifier for the hash based family. This EIP adds three precompiles for SLH-DSA under FIPS 205, the stateless hash based standard, so a contract verifies a hash based signature in a single call rather than tens of thousands of hash compressions in the EVM, which is not affordable on chain.</p>
<p>SLH-DSA rests on the security of its hash functions alone, with no number theoretic or lattice assumption, which is the most conservative basis a signature can have. It is 