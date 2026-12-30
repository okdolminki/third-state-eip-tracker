---
source: "Ethereum Research"
source_type: research
title: "Migration for Independently-Generated Non-BIP39 & Never Used EOAs"
author: ""
pub_date: "Wed, 30 Dec 2026 11:42:21 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-30
sources:
  - "https://ethresear.ch/t/migration-for-independently-generated-non-bip39-never-used-eoas/26580"
---
# Migration for Independently-Generated Non-BIP39 & Never Used EOAs

> 출처: [Ethereum Research](https://ethresear.ch/t/migration-for-independently-generated-non-bip39-never-used-eoas/26580)  |  Wed, 30 Dec 2026 11:42:21 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 비-BIP39 기반이며 논스가 0인 미사용 EOA를 양자 저항 주소(STARK 기반)로 마이그레이션할 수 있는지에 대한 연구 제안.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 장기적인 기관 DeFi 보안 관점에서 양자 내성 전환 시나리오와 직결됩니다.

## 원문 미리보기
<p>For addresses that are characterized with ALL the features below:</p>
<ol>
<li>Private key + public address singly generated ex-mnemonic phrases (non-BIP39).</li>
<li>Raw + independently and CSPRNG-generated.</li>
<li>Never used for outgoing transaction (nonce at 0).</li>
</ol>
<p><strong>In case of ECDSA freeze (extreme event), can such addresses be migrated to post-quantum ones?</strong></p>
<p><strong>In other words, will there be a STARK prover/circuit for such non-mnemonic addresses given that they are never used?</strong></p>
<p>If ownership is absolutely pushed to BIP39 or mnemonic-b