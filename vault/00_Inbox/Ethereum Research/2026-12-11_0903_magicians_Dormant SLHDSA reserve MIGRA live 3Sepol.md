---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Dormant SLH-DSA reserve, MIGRA, live 3-Sepolia candidate, and ERC-4337/ERC-7562 limits in glaux v0.4.0"
author: ""
pub_date: "Thu, 10 Dec 2026 17:58:12 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-11
sources:
  - "https://ethereum-magicians.org/t/dormant-slh-dsa-reserve-migra-live-3-sepolia-candidate-and-erc-4337-erc-7562-limits-in-glaux-v0-4-0/30722"
---
# Dormant SLH-DSA reserve, MIGRA, live 3-Sepolia candidate, and ERC-4337/ERC-7562 limits in glaux v0.4.0

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/dormant-slh-dsa-reserve-migra-live-3-sepolia-candidate-and-erc-4337-erc-7562-limits-in-glaux-v0-4-0/30722)  |  Thu, 10 Dec 2026 17:58:12 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** glaux v0.4.0 프리릴리즈에서 휴면 SLH-DSA 리저브, MIGRA, 3-Sepolia 후보 및 ERC-4337/ERC-7562 제한 사항이 업데이트되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 스마트 컨트랙트 지갑 보안 제한과 직결되는 프로토콜 업그레이드 모니터링에 활용됩니다.

## 원문 미리보기
<p><a href="https://github.com/glaux-eth/glaux/releases/tag/v0.4.0" rel="noopener nofollow ugc">glaux v0.4.0</a> (pre-release, 2026-12-10; <a href="https://github.com/glaux-eth/glaux/commit/31c7c21c5573c1304bd74658db0ccfb484132edc" rel="noopener nofollow ugc"><code>31c7c21</code></a>, <a href="https://github.com/glaux-eth/glaux/pull/32" rel="noopener nofollow ugc">PR #32</a>; MIT; <strong>unaudited reference implementation; <code>codehash.lock</code> records <code>canonical: false</code> (<code>local test bench only</code> for test-world literals), the 3-Sepolia deployment below is a separate 