---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "New EIP: Frame-Scoped SSTORE Write Firewall (SPROTECT)"
author: ""
pub_date: "Tue, 29 Dec 2026 08:16:06 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-29
sources:
  - "https://ethereum-magicians.org/t/new-eip-frame-scoped-sstore-write-firewall-sprotect/31016"
---
# New EIP: Frame-Scoped SSTORE Write Firewall (SPROTECT)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/new-eip-frame-scoped-sstore-write-firewall-sprotect/31016)  |  Tue, 29 Dec 2026 08:16:06 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 특정 실행 프레임의 영구 스토리지 슬롯 범위를 하위 호출 프레임에 대해 읽기 전용으로 만드는 새로운 코어 오피코드 SPROTECT 제안.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트컨트랙트 지갑의 보안성과 상태 무결성 강화를 위한 기반 기술로 검토 필요.

## 원문 미리보기
<p><code>SPROTECT(first, last)</code> is a proposed Core opcode that makes an inclusive range of the executing account’s persistent storage slots read-only for every call frame below the current one. It applies across <code>DELEGATECALL</code>, <code>CALLCODE</code>, and re-entrant <code>CALL</code>, and expires automatically when the declaring frame exits. Transient storage (<code>TSTORE</code> / <code>TLOAD</code>) is untouched.</p>
<ul>
<li>Draft spec: <a href="https://github.com/bernalli/eip-sprotect-bench/blob/main/EIP-SPROTECT.md" rel="noopener nofollow ugc">EIP-SPROTECT.md</a></li>
<li>