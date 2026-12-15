---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP-8555: State Gas Refill on SELFDESTRUCT"
author: ""
pub_date: "Mon, 14 Dec 2026 14:08:14 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-15
sources:
  - "https://ethereum-magicians.org/t/eip-8555-state-gas-refill-on-selfdestruct/30777"
---
# EIP-8555: State Gas Refill on SELFDESTRUCT

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8555-state-gas-refill-on-selfdestruct/30777)  |  Mon, 14 Dec 2026 14:08:14 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8555는 동일 트랜잭션 내에서 생성 후 파괴되는 컨트랙트에 부과되던 불필요한 상태 가스를 환급하여 효율성을 개선하는 제안입니다.

**리서치 앵글:** 계정 추상화 및 L2 확장성 테마와 연관되어 스마트컨트랙트 배포 및 가스 최적화 메커니즘에 중기적인 영향을 줄 수 있습니다.

## 원문 미리보기
<p>Discussion topic for <a href="https://github.com/ethereum/EIPs/pull/12892" rel="noopener nofollow ugc">EIP-8555</a>.</p>
<h4><a name="p-78764-summary-1" class="anchor" href="https://ethereum-magicians.org#p-78764-summary-1" aria-label="Heading link"></a>Summary</h4>
<p>A contract that is created and destroyed in the same transaction adds nothing to the state. Under EIP-8037 it still pays 183,600 state gas for an account that does not exist when the transaction ends. EIP-8555 gives that gas back.</p>
<p>EIP-8037 already does this for storage: a slot that is set and cleared in one transaction