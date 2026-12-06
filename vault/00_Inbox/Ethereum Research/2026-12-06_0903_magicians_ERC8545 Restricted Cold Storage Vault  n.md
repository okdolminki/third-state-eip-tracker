---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "ERC-8545: Restricted Cold Storage Vault — non-transferable claims, one signature per lifecycle"
author: ""
pub_date: "Sat, 05 Dec 2026 18:34:00 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-06
sources:
  - "https://ethereum-magicians.org/t/erc-8545-restricted-cold-storage-vault-non-transferable-claims-one-signature-per-lifecycle/30631"
---
# ERC-8545: Restricted Cold Storage Vault — non-transferable claims, one signature per lifecycle

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/erc-8545-restricted-cold-storage-vault-non-transferable-claims-one-signature-per-lifecycle/30631)  |  Sat, 05 Dec 2026 18:34:00 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** 입금자 외 양도가 불가능하고 라이프사이클 당 단 한 번의 서명만 요구하는 제한된 콜드 스토리지 볼트 표준인 ERC-8545가 제안되었습니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 측면에서 커버리지 프로토콜의 자산 보안과 콜드 스토리지 운용 효율성에 직접적인 영향을 줄 수 있습니다.

## 원문 미리보기
<p>Hi all,</p>
<p>I’d like feedback on a draft ERC before I open the PR: a <strong>Restricted Cold Storage Vault</strong> — a singleton, non-upgradeable vault that holds ETH and standard ERC-20s as non-transferable claims bound to a storage address.</p>
<p><strong>Core invariant:</strong> only the depositor is credited, only the depositor can exit, and only to itself. The storage address signs zero transactions at entry, zero while held, and exactly one at exit.</p>
<h2><a name="p-77950-motivation-1" class="anchor" href="https://ethereum-magicians.org#p-77950-motivation-1" aria-label="Heading 