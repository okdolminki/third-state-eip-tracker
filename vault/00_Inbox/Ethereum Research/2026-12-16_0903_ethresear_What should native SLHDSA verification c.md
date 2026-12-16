---
source: "Ethereum Research"
source_type: research
title: "What should native SLH-DSA verification cost? Timings on three CPUs and hash counts for all twelve FIPS 205 parameter sets"
author: ""
pub_date: "Tue, 15 Dec 2026 19:13:20 +0000"

importance: high
action: read_now
pre_eip_signal: true

note_type: research_post
auto_generated: true
source_date: 2026-12-16
sources:
  - "https://ethresear.ch/t/what-should-native-slh-dsa-verification-cost-timings-on-three-cpus-and-hash-counts-for-all-twelve-fips-205-parameter-sets/26443"
---
# What should native SLH-DSA verification cost? Timings on three CPUs and hash counts for all twelve FIPS 205 parameter sets

> 출처: [Ethereum Research](https://ethresear.ch/t/what-should-native-slh-dsa-verification-cost-timings-on-three-cpus-and-hash-counts-for-all-twelve-fips-205-parameter-sets/26443)  |  Tue, 15 Dec 2026 19:13:20 +0000

## AI 분석
**중요도:** high | **액션:** read_now
🔔 **Pre-EIP 시그널 감지**

**요약:** EIP-8141의 MAX_VERIFY_GAS 제한을 초과하는 양자 저항 서명 표준 SLH-DSA의 네이티브 검증 비용을 세 가지 CPU와 12개 파라미터 세트 기준으로 측정하여 분석함.

**리서치 앵글:** 계정 추상화(EIP-7702 등) 및 양자 보안 도입 과정에서 이뤄지는 네이티브 검증 가스 비용 최적화와 기관 DeFi 도입 장기 보안 전략에 직접적인 연관이 있습니다.

## 원문 미리보기
<p>On the 15 December PQAI community call, SLH-DSA was named as the option for teams that need a NIST scheme. Two things are already known. A contract verifier for SLH-DSA-SHA2-128s costs roughly 760K to 880K gas (<a href="https://ethresear.ch/t/26423">bernalli and siriusthemaster’s measurements</a>, their figures), far above the 100,000 <code>MAX_VERIFY_GAS</code> in EIP-8141. And that thread notes that native pricing is still open. This post is about the second point.</p>
<p>I measured native verification for all twelve parameter sets and priced it two ways:</p>
<ol>
<li><strong>By time</str