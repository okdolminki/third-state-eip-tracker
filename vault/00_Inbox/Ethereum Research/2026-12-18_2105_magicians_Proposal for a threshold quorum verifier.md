---
source: "Ethereum Magicians"
source_type: eip_discussion
title: "Proposal for a threshold quorum verifier interface (IQuorumVerifier)"
author: ""
pub_date: "Fri, 18 Dec 2026 10:46:59 +0000"

importance: medium
action: weekly_review
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-18
sources:
  - "https://ethereum-magicians.org/t/proposal-for-a-threshold-quorum-verifier-interface-iquorumverifier/30833"
---
# Proposal for a threshold quorum verifier interface (IQuorumVerifier)

> 출처: [Ethereum Magicians](https://ethereum-magicians.org/t/proposal-for-a-threshold-quorum-verifier-interface-iquorumverifier/30833)  |  Fri, 18 Dec 2026 10:46:59 +0000

## AI 분석
**중요도:** medium | **액션:** weekly_review
🔔 **Pre-EIP 시그널 감지**

**요약:** 지갑이나 컨실러가 다중 서명 검증을 표준화된 방식으로 수행할 수 있도록 지원하는 IQuorumVerifier 인터페이스 제안입니다.

**리서치 앵글:** 계정 추상화(EIP-7702) 및 기관 DeFi 도입 과정에서 다중 서명 및 권한 관리 구조 표준화에 기여할 수 있습니다.

## 원문 미리보기
<p>I want a wallet or council executor to be able to ask one question. Did enough distinct members of this roster approve this exact action under this policy?</p>
<p>I propose one function on top of ERC-165.</p>
<pre data-code-wrap="solidity"><code class="lang-solidity">interface IQuorumVerifier is IERC165 {
    function verifyQuorum(bytes32 rosterRoot, bytes32 actionDigest, uint256 policy, bytes calldata proof)
        external
        view
        returns (bool);
}
</code></pre>
<p>The selector and interface ID are both <code>0xcf61b5e4</code>. I keep the roster and policy visible so I can c