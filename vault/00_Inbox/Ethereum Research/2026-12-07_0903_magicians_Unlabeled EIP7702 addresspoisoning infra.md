---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Unlabeled EIP-7702 address-poisoning infrastructure: 26,687 delegated look-alike accounts, two delegates"
author: ""
pub_date: "Sun, 06 Dec 2026 15:55:28 +0000"

importance: high
action: read_now
pre_eip_signal: false

note_type: research_post
auto_generated: true
source_date: 2026-12-07
sources:
  - "https://ethereum-magicians.org/t/unlabeled-eip-7702-address-poisoning-infrastructure-26-687-delegated-look-alike-accounts-two-delegates/30651"
---
# Unlabeled EIP-7702 address-poisoning infrastructure: 26,687 delegated look-alike accounts, two delegates

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/unlabeled-eip-7702-address-poisoning-infrastructure-26-687-delegated-look-alike-accounts-two-delegates/30651)  |  Sun, 06 Dec 2026 15:55:28 +0000

## AI 분석
**중요도:** high | **액션:** read_now

**요약:** EIP-7702 메인넷 도입 초기, 주소 위조 공격(address-poisoning)에 악용된 26,687개의 위임 계정과 2개의 미라벨 델리게이트 컨트랙트가 발견되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 도입에 따른 새로운 형태의 보안 위협 및 사용자 자금 탈취 인프라 분석은 당사의 주요 리서치 테마와 직결됩니다.

## 원문 미리보기
<p>While running a census of all EIP-7702 authorizations on mainnet (blocks 26,515,053–26,565,452, ~7 days ending 5 Dec 2026), I found two delegate contracts used exclusively for address poisoning. As of 6 Dec 2026 neither carries a label on Etherscan.</p>
<div class="md-table">
<table>
<thead>
<tr>
<th>Delegate</th>
<th style="text-align:right">Delegated accounts</th>
<th>Hard-coded controller</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0x7bafbC8C81159fDdF5e1b825D7BA88de0007E40a</code></td>
<td style="text-align:right">22,522</td>
<td><code>0xe23d4c395C0aC388D7CE06F3BD12EBEe0b684F9E</code></td