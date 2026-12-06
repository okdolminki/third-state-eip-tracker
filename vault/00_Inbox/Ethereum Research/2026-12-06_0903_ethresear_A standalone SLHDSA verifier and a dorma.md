---
source: "Ethereum Research"
source_type: research
title: "A standalone SLH-DSA verifier and a dormant post-quantum reserve for Ethereum accounts"
author: ""
pub_date: "Sat, 05 Dec 2026 22:07:13 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-06
sources:
  - "https://ethresear.ch/t/a-standalone-slh-dsa-verifier-and-a-dormant-post-quantum-reserve-for-ethereum-accounts/26347"
---
# A standalone SLH-DSA verifier and a dormant post-quantum reserve for Ethereum accounts

> 출처: [Ethereum Research](https://ethresear.ch/t/a-standalone-slh-dsa-verifier-and-a-dormant-post-quantum-reserve-for-ethereum-accounts/26347)  |  Sat, 05 Dec 2026 22:07:13 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 이더리움 계정을 위한 FIPS 205 기반의 독립형 SLH-DSA 검증기와 양자 저항성 예비 설계 방안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 이더리움 코어 업그레이드 관점에서 기관 DeFi 도입 및 장기 보안 아키텍처에 직접적인 영향을 미칩니다.

## 원문 미리보기
<p><code>GlauxSlhVerifier</code> has a <strong><a href="https://github.com/bernalli/glaux/blob/be3e928928a849cc0bb67c262fbd21151a486602/codehash.lock#L61-L66" rel="noopener nofollow ugc">2,058-byte runtime</a></strong> and verifies Pure <code>SLH-DSA-SHA2-128s</code> signatures under FIPS 205. A public key is 32 bytes and a signature is 7,856 bytes. The verifier is stateless, uses the EVM SHA-256 precompile for hashing, and is compiled without <code>viaIR</code>. The release test suite checks it against vectors from NIST’s Automated Cryptographic Validation Protocol (ACVP) (<a href="https://gi