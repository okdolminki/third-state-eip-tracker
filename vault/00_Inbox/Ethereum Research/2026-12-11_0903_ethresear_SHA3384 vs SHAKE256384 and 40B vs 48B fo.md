---
source: "Ethereum Research"
source_type: research
title: "SHA3-384 vs. SHAKE256-384 and 40B vs. 48B for 100-Year Ethereum State Trees: Sponge Cliffs, EVM Spill, and Benchmarks"
author: ""
pub_date: "Thu, 10 Dec 2026 22:24:46 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-11
sources:
  - "https://ethresear.ch/t/sha3-384-vs-shake256-384-and-40b-vs-48b-for-100-year-ethereum-state-trees-sponge-cliffs-evm-spill-and-benchmarks/26397"
---
# SHA3-384 vs. SHAKE256-384 and 40B vs. 48B for 100-Year Ethereum State Trees: Sponge Cliffs, EVM Spill, and Benchmarks

> 출처: [Ethereum Research](https://ethresear.ch/t/sha3-384-vs-shake256-384-and-40b-vs-48b-for-100-year-ethereum-state-trees-sponge-cliffs-evm-spill-and-benchmarks/26397)  |  Thu, 10 Dec 2026 22:24:46 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** Vitalik이 제안한 100년 지속 이더리움 상태 트리 하드닝을 위해 EL과 CL의 해시 함수를 SHA3-384로 마이그레이션하는 방안과 40B 대 48B 다이제스트 선택에 따른 EVM 및 저장소 영향 분석

**리서치 앵글:** 이더리움 상태 트리 구조 변경과 계정 주소(160-bit) 개편은 L2 확장성 및 계정 추상화(EIP-7702) 전반에 중대한 영향을 미치는 아키텍처 리서치 주제입니다.

## 원문 미리보기
<p>In <a href="https://x.com/VitalikButerin/status/2130830849767829834" rel="noopener nofollow ugc">his Dec 10 post on 100-year block and state-tree hardening</a>, Vitalik proposed migrating both the EL (Keccak + RLP + MPT) and CL (SHA-256 + SSZ) state trees to <strong>SHA3-384</strong> (48-byte or at least 40-byte digests) so state structures can ossify long-term, and explicitly flagged <strong>48B vs. 40B</strong>, <strong>storage-key hashing</strong>, <strong>EVM impact</strong>, and <strong>160-bit addresses</strong> as choices to evaluate carefully.</p>
<p>I built a small reproducible har