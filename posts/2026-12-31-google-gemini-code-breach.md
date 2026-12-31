---
title: "Google, 크리스마스 휴가 중 Gemini 모델 코드 탈취 당하다"
date: 2026-12-31
tags: [보안, Google, Gemini, AI]
excerpt: "구글이 크리스마스 연휴 중 직원 인증 정보를 악용한 공격자가 Gemini 4 모델의 코드를 탈취했다고 29일 발표했다. AI 모델 보안의 새로운 위협을 보여주는 사건이다."
---

크리스마스는 개발자들에게도 연휴인 모양이다. 구글이 29일 밝힌 바에 따르면, 지난 12월 24~25일 크리스마스 연휴 기간 동안 공격자가 자신의 클라우드 테스트 환경에 침투해 **Gemini 4 Hydrogen과 Gemini 4 Carbon 모델의 코드를 탈취**했다고 한다. 직원의 인증 정보 허점을 악용한 것으로 파악됐다.

## 뭐가 나갔는지가 중요하다

먼저, 구글이 명확히 한 부분을 주목해야 한다. **코드가 나갔다**. 모델의 무게(weights)나 고객 데이터, 훈련 데이터는 탈취되지 않았다. 이건 "완전한 모델 복제"는 아니라는 뜻이다. 하지만 코드라는 게 무엇일까? 그건 AI 모델의 아키텍처, 최적화 기법, 보안 메커니즘 같은 중요한 정보들이다. 직접 복제는 아니지만, 경쟁사나 국가 행위자가 모델을 더 잘 이해하고 취약점을 찾는 데 큰 도움이 될 수 있다.

## 왜 이제야 보안 얘기가 나올까

지금까지 AI 업계의 보안 논의는 주로 "모델 가중치 탈취"에 집중되어 왔다. 하지만 이번 사건은 조금 다르다. **코드**라는 다른 차원의 위험을 드러냈다. 구글은 "다른 모델이나 고객 데이터는 접근되지 않았다"고 공식 발표했지만, 한 번 뚫렸다는 사실 자체가 중요하다.

특히 느낀 점은 이거다: **AI가 점점 중요해지면서 보안도 함께 "중요해지고 있다"**는 느낌이 든다. 아직도 많은 회사들이 "기능 추가"에만 집중하는데, 이런 사건들을 보면 보안이 비용이 아니라 필수 투자임을 깨닫게 된다.

> 미래의 AI 경쟁은 모델의 성능뿐 아니라, 그걸 얼마나 안전하게 지킬 수 있는가에 달려 있을 수도 있다.

구글의 대응 속도는 나쁘지 않았다. 24~25일 침입에서 29일 공식 발표까지 약 5일, 그리고 SEC에 8-K 양식으로도 보고했다. 하지만 더 중요한 건 이 일이 반복되지 않는 것이다. 업계 전체가 보안을 더 진지하게 받아들여야 할 때인 것 같다.

**출처**: [Google Blog – Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/), [The Hacker News – Google Confirms Hackers Stole Gemini 4 AI Model Code](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)
