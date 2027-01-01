---
source: "Ethereum Foundation Blog"
source_type: announcement
title: "0x00 Validators Are Going Away, Starting with Heze"
author: ""
pub_date: "Thu, 31 Dec 2026 00:00:00 GMT"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2027-01-01
sources:
  - "https://blog.ethereum.org/en/2026/12/31/disallow-new-0x00-validators"
---
# 0x00 Validators Are Going Away, Starting with Heze

> 출처: [Ethereum Foundation Blog](https://blog.ethereum.org/en/2026/12/31/disallow-new-0x00-validators)  |  Thu, 31 Dec 2026 00:00:00 GMT

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 이더리움은 2027년 예정된 헤제(Heze) 네트워크 업그레이드를 시작으로 0x00(BLS) 출금 자격 증명을 폐지하여 해당 자격 증명으로 생성된 신규 예치금을 복구 불가능하게 처리할 예정입니다.

**리서치 앵글:** Lido, EigenLayer, Ether.fi 등 커버리지 내 주요 리퀴드 스테이킹 및 리스테이킹 프로토콜의 검증인 자격 증명 마이그레이션 전략에 직접적인 영향을 미칩니다.

## 원문 미리보기
Ethereum is retiring 0x00 (BLS) withdrawal credentials. Starting with the Heze network upgrade on the consensus layer, expected in 2027, Ethereum will no longer create validators with 0x00 credentials. A deposit that tries to create one will be skipped, and the deposited ETH will not be recoverable. Existing 0x00 validators...