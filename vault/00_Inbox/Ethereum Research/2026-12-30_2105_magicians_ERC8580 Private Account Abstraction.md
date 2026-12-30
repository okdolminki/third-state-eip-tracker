---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8580: Private Account Abstraction"
author: ""
pub_date: "Wed, 30 Dec 2026 03:32:56 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-30
sources:
  - "https://ethereum-magicians.org/t/erc-8580-private-account-abstraction/31031"
---
# ERC-8580: Private Account Abstraction

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8580-private-account-abstraction/31031)  |  Wed, 30 Dec 2026 03:32:56 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 계정 정책과 계정 자체를 공개적으로 연결하지 않고 분리하여 제어할 수 있는 프라이버시 중심의 ERC-8580 프라이빗 계정 추상화 초안이 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 시 프라이버시 강화와 컴플라이언스 충족을 위한 핵심 인프라로 작용할 수 있습니다.

## 원문 미리보기
<p>Private account abstraction is the idea that the policy controlling an account (or a note in a privacy protocol, or…) can live somewhere different from the account itself, in a way where the two are not publicly linked to each other. We introduce this draft ERC for a private policy keystore design that allows to do that</p>
<aside class="onebox githubpullrequest" data-onebox-src="https://github.com/ethereum/ERCs/pull/2413/files">
  <header class="source">

      <a href="https://github.com/ethereum/ERCs/pull/2413/files" target="_blank" rel="noopener nofollow ugc">github.com/ethereum/ERCs</a