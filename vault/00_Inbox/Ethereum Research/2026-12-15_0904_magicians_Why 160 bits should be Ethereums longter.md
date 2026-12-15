---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Why 160 bits should be Ethereum's long-term security level"
author: ""
pub_date: "Mon, 14 Dec 2026 13:30:59 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-15
sources:
  - "https://ethereum-magicians.org/t/why-160-bits-should-be-ethereums-long-term-security-level/30775"
---
# Why 160 bits should be Ethereum's long-term security level

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/why-160-bits-should-be-ethereums-long-term-security-level/30775)  |  Mon, 14 Dec 2026 13:30:59 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 최신 leanSPHINCS 및 leanXMSS 파라미터 변경으로 인해 이더리움의 장기 보안 수준을 기존 144비트에서 160비트로 상향 조정하는 방안이 제기되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 양자 저항성 보안 업그레이드는 향후 이더리움 기반 DeFi 및 L2 인프라의 장기 보안 아키텍처에 근본적인 영향을 미칩니다.

## 원문 미리보기
<p><em>Special thanks to Kev, Nico, Barnabe, Emile, Antonio for discussion.</em></p>
<p>Today, the latest proposed leanSPHINCS and leanXMSS parameters increase security level from the 144 bits that were proposed last week, to 160 bits.</p>
<p>I think that we should treat this decision very seriously, because it is not just an isolated choice of one single parameter in one subsystem. Rather, <strong>if we take this path, we are effectively committing to eventually - not soon, but eventually - upgrade all of Ethereum’s security to 160 bits. I will argue that this is the right decision, and now i