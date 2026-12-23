---
source: "Ethereum Research"
source_type: research
title: "Spot-check proofs for LLM inference: one random token position, proven whole, checked on chain"
author: ""
pub_date: "Wed, 23 Dec 2026 06:25:44 +0000"

importance: medium
action: weekly_review
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-23
sources:
  - "https://ethresear.ch/t/spot-check-proofs-for-llm-inference-one-random-token-position-proven-whole-checked-on-chain/26523"
---
# Spot-check proofs for LLM inference: one random token position, proven whole, checked on chain

> 출처: [Ethereum Research](https://ethresear.ch/t/spot-check-proofs-for-llm-inference-one-random-token-position-proven-whole-checked-on-chain/26523)  |  Wed, 23 Dec 2026 06:25:44 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review

**요약:** 0.68초 만에 11억 개 파라미터 LLM의 무작위 토큰 위치에 대한 ZK 증명을 생성하여 온체인에서 모델 무결성을 검증하는 기법이 제안되었습니다.

**리서치 앵글:** AI와 인프라의 융합 관점에서 탈중앙화 AI 에이전트 및 검증 가능한 계산(Verifiable Computation)이 서드 스테이트의 인프라 및 L2 리서치 테마에 중장기적 영향을 미칠 수 있습니다.

## 원문 미리보기
<h2><a name="p-63613-summary-1" class="anchor" href="https://ethresear.ch#p-63613-summary-1" aria-label="Heading link"></a>Summary</h2>
<p>A zero-knowledge proof made in 0.68 seconds on two CPU cores shows that one randomly chosen token position of a 1.1B-parameter language model was computed exactly as committed. It covers that position through all 22 layers, hides the weights, and can be checked by an Ethereum contract.</p>
<p>One such proof is enough to expose a provider who swaps the model. In my tests, a different model, 4-bit weights or a single swapped layer made every position wrong, s