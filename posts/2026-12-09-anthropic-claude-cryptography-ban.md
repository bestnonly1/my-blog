---
title: "Anthropic이 Claude로 암호화 공격 연구하는 것을 금지했다 — AI 안전과 자율 규제의 갈림길"
date: 2026-12-09
tags: [Anthropic, 보안, AI안전, 암호화, 정책]
excerpt: "Anthropic이 Claude를 이용해 광범위하게 사용되는 암호화 방식의 취약점을 찾는 행위를 금지했다. 보안 연구자와 베테랑 개발자도 예외가 아니다. AI 안전과 보안 연구 사이의 긴장 관계가 점점 선명해지고 있다."
---

## 갑자기 왜 이런 결정을?

**어제(12월 8일), Anthropic이 한 가지 중요한 결정을 내렸다.**

이제부터 Claude를 사용해서 "광범위하게 사용되는 암호화 방식에 대한 새로운 공격이나 개선된 공격을 개발하는 데" 쓸 수 없다는 것이다. 이건 일반 사용자만의 제약이 아니다. **Anthropic의 Cyber Verification Program에 속한 검증된 보안 연구자들도 같은 제약을 받는다.**

구체적으로 금지되는 것:
- 현재 암호화 표준에 대한 새로운 공격 연구
- 양자 내성 암호화(post-quantum cryptography) 연구에서도 취약점 찾기
- 보안 통신 프로토콜 설계 중 암호화 관련 부분

기술적으로는 Opus 5.5, Fable 5.2, Mythos 5.2에 필터가 적용됐다. Anthropic 추정으로 이 조치가 Opus 사용의 0.006% 미만에만 영향을 미친다고 했으니, 그렇게 광범위하진 않지만, 보안 연구자들 입장에선 꽤 답답할 수 있는 결정이다.

## 근데 왜? NSA가 압박했나?

여기가 흥미로운 부분이다.

Anthropic은 공식적으로 **"NSA의 직접적인 요청은 없었다"**고 말했다. 그런데 다른 보도는 NSA가 Anthropic, Google, OpenAI에 암호화 연구를 중단하도록 요청했다고 한다. 뭐가 맞는 걸까?

전체 맥락을 보면 이렇다:
- 12월 2일: NSA가 경고를 내렸다 — AI 모델이 암호화 약점을 찾을 수 있다는 위험에 대해
- 12월 5일: Anthropic과 OpenAI가 공동 성명을 발표했다 — 이 문제에 대해 생각하고 있다는 내용
- 12월 8일: Anthropic이 Claude 필터 적용을 발표

직접적인 명령이 아니라도, 정책 환경과 압박이 작용했다는 흔적이 보인다.

## 그럼 뭐는 괜찮은 거야?

Anthropic이 "아직 괜찮다"고 한 것들:
- 암호화 **교육** 목적
- 현존하는 암호화 **구현** 개선하기
- 방어적 코드 작업

예를 들어, 암호화 알고리즘이 어떻게 작동하는지 배우는 걸 도와달라고 하면 OK. 근데 "RC4의 새로운 약점을 찾아줄 수 있나?"라고 하면 안 되는 식이다.

## 개인적으로 생각하는 것

이 결정은 세 가지 긴장을 보여준다.

**첫째: 보안 연구 vs. 기술 안전**

암호화는 모든 디지털 보안의 기초다. 기존 취약점을 찾고 고치는 건 중요한 보안 작업이다. 근데 AI가 이 일을 "너무 잘" 할 수 있게 되면, 악의적 목적으로도 쓰일 가능성이 생긴다. 그 사이에서 Anthropic이 "포기"를 택한 것처럼 보인다.

**둘째: 자율 규제의 한계**

Anthropic이 먼저 나서서 제약을 뒀다는 건 좋은 신호다. 근데 이게 정말 필요한 조치였나, 아니면 NSA의 압박을 피하기 위한 선제 조치였나? 완전히 명확하지 않다.

**셋째: 연구자들의 불편함**

보안 연구 커뮤니티는 이미 Claude 같은 도구의 가능성에 눈을 떴다. 이제 그 도구를 쓸 수 없게 되니, "다른 모델을 쓸 수밖에 없나" 하는 생각이 들 것 같다.

---

이 움직임은 Anthropic이 얼마나 조심스러운 위치에 있는지 보여준다. IPO 이후 공개 기업이 된 Anthropic은 이제 규제 압박, 보안 community의 기대, 그리고 사용자의 편의 사이에서 균형을 잡아야 한다. 이번 결정이 그 균형을 어느 쪽으로 틀었는지는, 앞으로의 암호화 연구 커뮤니티 반응을 보면 알 수 있을 것 같다.

**Sources:**
- [Anthropic bans use of Claude to research vulnerabilities in widely used encryption - TechCrunch](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)
- [Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography - The Hacker News](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html)
- [AI is 'slipping beyond our control', top Microsoft executive warns - Al Jazeera](https://www.aljazeera.com/economy/2026/12/9/ai-is-slipping-beyond-our-control-top-microsoft-executive-warns)
