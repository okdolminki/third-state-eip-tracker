---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8803 Post-Quantum Encryption to an Account"
author: ""
pub_date: "Sat, 05 Dec 2026 08:19:49 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-05
sources:
  - "https://ethereum-magicians.org/t/erc-8803-post-quantum-encryption-to-an-account/30623"
---
# ERC-8803 Post-Quantum Encryption to an Account

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8803-post-quantum-encryption-to-an-account/30623)  |  Sat, 05 Dec 2026 08:19:49 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 계정 암호화를 양자 컴퓨터 공격으로부터 보호하기 위해 포스트 퀀텀(Post-Quantum) 암호화 표준을 도입하는 ERC-8803 제안이 이스피어(Ethereum Magicians)에 게시되었습니다.

**리서치 앵글:** 계정 추상화 및 지갑 보안 측면에서 기관 DeFi 도입과 향후 프로토콜 아키텍처에 직접적인 영향을 미칠 수 있습니다.

## 원문 미리보기
<p>ERC-5630 standardises encryption to an account over the x25519 elliptic curve exchange, so a sender delivers a sealed bid, a private message or a confidential record that only the recipient can open, with the recipient named by a public key.</p>
<p>The harvest now and decrypt later attack is the reason this needs a post quantum form. An adversary records a ciphertext today and decrypts it once an exchange like x25519 is broken, so the data is exposed in retrospect and the capture happens before the break. Signatures have a post quantum path in progress and confidentiality has none. This ERC