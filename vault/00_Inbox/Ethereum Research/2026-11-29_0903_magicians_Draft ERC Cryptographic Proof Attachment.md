---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Draft ERC: Cryptographic Proof Attachment Standard"
author: ""
pub_date: "Sat, 28 Nov 2026 14:31:51 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-11-29
sources:
  - "https://ethereum-magicians.org/t/draft-erc-cryptographic-proof-attachment-standard/30541"
---
# Draft ERC: Cryptographic Proof Attachment Standard

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/draft-erc-cryptographic-proof-attachment-standard/30541)  |  Sat, 28 Nov 2026 14:31:51 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 임의의 bytes32 자산에 암호화 증명 아티팩트를 첨부하고 이를 의존성 DAG로 구성하기 위한 온체인 인터페이스 ERC-XXXX가 제안되었습니다.

**리서치 앵글:** RWA 온체인 증명 및 L2 확장성 개선을 위한 핵심 인프라 표준으로 활용될 수 있습니다.

## 원문 미리보기
<p>Hello everyone,</p>
<p>I am proposing <strong>ERC-XXXX (Cryptographic Proof Attachment Standard)</strong> — a minimal, vendor-neutral on-chain interface (<code>IERCXXXX</code>) for attaching cryptographic proof artifacts to arbitrary <code>bytes32</code> assets and composing them into bounded dependency DAGs.</p>
<h3><a name="p-77427-motivation-1" class="anchor" href="https://ethereum-magicians.org#p-77427-motivation-1" aria-label="Heading link"></a>Motivation</h3>
<p>Attestation standards (EAS, Verax, Sign Protocol) model <em>who said what about whom</em>, while cross-chain messaging/stora