---
source: "Ethereum Foundation Blog"
source_type: announcement
title: "A security warning about the BN254 curve"
author: ""
pub_date: "Sun, 06 Dec 2026 00:00:00 GMT"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://blog.ethereum.org/en/2026/12/06/bn254-security-warning"
---
# A security warning about the BN254 curve

> 출처: [Ethereum Foundation Blog](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning)  |  Sun, 06 Dec 2026 00:00:00 GMT

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** 토네이도 캐시 및 SNARK 기반 시스템이 의존하는 BN254 타원 곡선이 고전적 공격자에게도 취약하므로 보안에 주의해야 한다는 이더리움 재단(EF)의 경고가 발표되었습니다.

**리서치 앵글:** LST/LRT 구조 및 영지증명(ZKP) 기반 프로토콜(EigenLayer, Ether.fi 등)의 보안 리스크와 직접 연관됩니다.

## 원문 미리보기
This is a security warning about BN254, a curve relied upon by Tornado Cash and other SNARK-based systems across Ethereum and other networks. BN254 should now be treated as insecure, including against classical, non-quantum attackers.  Ethereum L1 is not at risk. ETH and tokens held in ordinary wallets are...