---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP: Application Code for Keyed Accounts"
author: ""
pub_date: "Sat, 26 Dec 2026 04:52:03 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-26
sources:
  - "https://ethereum-magicians.org/t/eip-application-code-for-keyed-accounts/30970"
---
# EIP: Application Code for Keyed Accounts

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-application-code-for-keyed-accounts/30970)  |  Sat, 26 Dec 2026 04:52:03 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8141 기반 키 계정(Keyed Accounts)은 트랜잭션 인증과 애플리케이션 레벨의 권한 부여 로직을 분리하여 호출 시 애플리케이션 코드를 실행할 수 있게 합니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 테마와 직접 연관되어 향후 DeFi 프로토콜의 사용자 인증 및 스마트 컨트랙트 지갑 구조에 혁신적 변화를 줄 수 있습니다.

## 원문 미리보기
<p>Discussion topic for the EIP draft <strong>Application Code for Keyed Accounts</strong>, which separates transaction authentication from application-level authorization logic. EIP-8141 keyed accounts run application code when called, while the default code keeps authenticating them.</p>
<p>Related: EIP-8141, EIP-7702, EIP-7851, <a href="https://ethereum-magicians.org/t/eip-8585-codeless-post-quantum-eoas/30949">EIP-8585</a></p>
<h4><a name="p-79620-summary-1" class="anchor" href="https://ethereum-magicians.org#p-79620-summary-1" aria-label="Heading link"></a>Summary</h4>
<ul>
<li>A new dele