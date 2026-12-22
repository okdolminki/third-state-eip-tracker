---
source: "Ethereum Research"
source_type: research
title: "Post-quantum codeless EOAs and a simple, clean migration path for existing accounts"
author: ""
pub_date: "Mon, 21 Dec 2026 22:17:31 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-22
sources:
  - "https://ethresear.ch/t/post-quantum-codeless-eoas-and-a-simple-clean-migration-path-for-existing-accounts/26508"
---
# Post-quantum codeless EOAs and a simple, clean migration path for existing accounts

> 출처: [Ethereum Research](https://ethresear.ch/t/post-quantum-codeless-eoas-and-a-simple-clean-migration-path-for-existing-accounts/26508)  |  Mon, 21 Dec 2026 22:17:31 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-7702와 같은 스마트 컨트랙트 위임 방식의 복잡성과 취약점을 우회하여, 기존 EOA를 코드 배포 없이 양자컴퓨터 내성(Post-quantum) 서명 체계로 직접 마이그레이션하는 단순한 메커니즘을 제안합니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 관점에서 지갑 보안의 패러다임 전환을 가져올 수 있는 핵심 암호학적 개선안입니다.

## 원문 미리보기
<p><em>Dec 20, 2026 · Authors: Kushal Babel and Jan Camenisch (Category Labs)</em></p>
<p>It seems that the currently favored approach to move Ethereum accounts to PQAI-secure is to require them to delegate to contract code. This is problematic for two reasons. Firstly, it breaks popular mechanisms such as <a href="https://eips.ethereum.org/EIPS/eip-7702" rel="noopener nofollow ugc">EIP-7702</a> and, secondly, it is overly complex and requires trust in the code to which authentication is delegated. We propose a simpler mechanism that essentially replaces ECDSA with a new signature scheme.</p>
