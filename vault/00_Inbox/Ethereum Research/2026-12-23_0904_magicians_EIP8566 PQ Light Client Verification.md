---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8566: PQ Light Client Verification"
author: ""
pub_date: "Tue, 22 Dec 2026 14:04:10 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethereum-magicians.org/t/eip-8566-pq-light-client-verification/30895"
---
# EIP-8566: PQ Light Client Verification

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8566-pq-light-client-verification/30895)  |  Tue, 22 Dec 2026 14:04:10 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8558에 따른 싱크 위원회 폐지 이후, 집계되지 않는 XMSS 서명 환경에서 라이트 클라이언트가 비콘 체인을 검증하는 방안을 다루는 EIP-8566 논의입니다.

**리서치 앵글:** 계정 추상화 및 L2 확장성 테마와 연계하여, 양자 보안(PQ) 전환에 따른 브리지와 라이트 클라이언트 인프라 변화가 DeFi 생태계에 미치는 중장기적 영향을 분석해야 합니다.

## 원문 미리보기
<p>Hi all,</p>
<p>this is the discussion thread for <a href="https://github.com/ethereum/EIPs/pull/13007" rel="noopener nofollow ugc">EIP-8566</a>, which defines how light clients follow the beacon chain once PQ Orbit (<a href="https://eips.ethereum.org/EIPS/eip-8558" rel="noopener nofollow ugc">EIP-8558</a>) has removed the sync committee.</p>
<p><strong>The problem.</strong> Every light client, bridge and wallet that verifies beacon data today does so through the sync committee: 512 BLS signatures aggregated into one. XMSS signatures do not aggregate, so EIP-8558 removes the committee, and t