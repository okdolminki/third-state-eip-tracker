---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "EIP Draft: Post-Quantum Validator Key Rotation"
author: ""
pub_date: "Wed, 23 Dec 2026 23:59:35 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-24
sources:
  - "https://ethereum-magicians.org/t/eip-draft-post-quantum-validator-key-rotation/30932"
---
# EIP Draft: Post-Quantum Validator Key Rotation

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/eip-draft-post-quantum-validator-key-rotation/30932)  |  Wed, 23 Dec 2026 23:59:35 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 포스트 퀀텀 마이그레이션(EIP-8530) 이후 XMSS 키를 사용하는 이더리움 밸리데이터가 스테이킹 이탈이나 이동 없이 키를 안전하게 교체할 수 있는 새로운 EIP 초안이 제안되었습니다.

**리서치 앵글:** LST/LRT 구조 및 이더리움 코어 업그레이드가 Lido, Ether.fi 등 리스테이킹 및 스테이킹 프로토콜의 보안 모델에 미치는 영향 분석과 직결됩니다.

## 원문 미리보기
<p>Draft: <a href="https://github.com/satushh/EIPs/blob/validator-key-rotation/EIPS/eip-draft_validator_key_rotation.md" class="inline-onebox" rel="noopener nofollow ugc">EIPs/EIPS/eip-draft_validator_key_rotation.md at validator-key-rotation · satushh/EIPs · GitHub</a></p>
<p><strong>**Problem.**</strong> After the post-quantum migration (EIP-8530), every validator signs with an XMSS key, a fixed set of one-time leaves. A key can run out of leaves, lose its record of used leaves, or be weakened by a reused leaf, and today the only way to replace it is to exit or move the stake. EIP-8558 lists