---
source: "Ethereum Research"
source_type: research
title: "How much of L1 reaches the pairing precompiles? A one-week sample"
author: ""
pub_date: "Fri, 01 Jan 2027 00:09:22 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2027-01-01
sources:
  - "https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586"
---
# How much of L1 reaches the pairing precompiles? A one-week sample

> 출처: [Ethereum Research](https://ethresear.ch/t/how-much-of-l1-reaches-the-pairing-precompiles-a-one-week-sample/26586)  |  Fri, 01 Jan 2027 00:09:22 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** 최근 이더리움 재단과 미 기관의 BN254 페어링 대체 경고에 따라, 1주일간의 L1 블록 샘플을 통해 페어링 사전 컴파일(precompile) 사용량과 연관 컨트랙트를 분석한 연구입니다.

**리서치 앵글:** LST/LRT 구조 및 EigenLayer 등 ZK/페어링 기반 암호학을 활용하는 커버리지 프로토콜의 보안 및 마이그레이션 리스크 평가에 직접적인 시사점을 줍니다.

## 원문 미리보기
<p>The EF warning on BN254 of 6 December and the US agencies’ follow-up statement of 30 December both put pairing-based cryptography first in line to be replaced. Neither says how much of Ethereum L1 uses it today, and I did not find a count here or on Ethereum Magicians. This is a small one: which transactions reach the pairing precompiles, and through how many contracts.</p>
<p><strong>Method.</strong> Every 50th block of the 50,400 blocks up to 26,750,000 (about 24 to 31 December 2026), as two separate samples of 504 blocks each (offsets 0 and 50 in steps of 100). Each block is read with <c