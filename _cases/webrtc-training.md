---
title: "AI 롤플레잉 소통 훈련: 음성 응답 지연 7초 → 2초"
summary: "AI 인물과 실시간 음성으로 대화하는 소통 훈련에서, 발화 종료 후 응답까지 5~7초가 걸려 대화 몰입이 깨졌습니다. 백엔드의 스트리밍 STT 도입에 맞춰 일괄 업로드 구조를 WebSocket 실시간 스트리밍으로 바꿔 약 2초로 줄였고, 이 과정에서 생긴 무음 구간 STT 환각 문제도 함께 해결했습니다."
hook: "발화 후 5~7초의 침묵을, 녹음 전송 구조를 바꿔 약 2초로 줄인 과정"
tags: ["WebSocket", "스트리밍 STT", "Web Audio API"]
project: newrrow
order: 1
default_open: true
rank: 1
short: "AI 롤플레잉 소통 훈련"
highlight: "응답 지연 7초 → 2초"
project_label: "LLM 기반 역량 교육 플랫폼"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>소통이 중요한 업무 상황을 실제 사람과 대화하듯 미리 연습해 볼 수 있도록, 브라우저의 카메라·마이크로 AI 인물과 대화하는 <strong>화상 통화 형태의 음성 대화</strong> 기능을 구현해야 했습니다. 그런데 구현하고 나니 사용자가 말을 마친 뒤 AI의 대답이 돌아오기까지 <strong>5~7초</strong>가 걸리는 현상이 발생했습니다. 실제 대화처럼 느껴지는 것이 핵심인 훈련에서, 이 침묵은 몰입을 가장 크게 깨뜨리는 문제였습니다.</p>
  <p>구간별로 지연을 측정해 보니 <strong>STT(약 4초) → LLM(약 1초) → TTS(약 1초)</strong>가 발화 종료 후에야 순차적으로 시작되는 구조였습니다. 특히 녹음이 끝난 뒤 오디오 파일 전체를 업로드해 변환하는 STT 구간이 가장 큰 병목이었습니다.</p>
</div>

<div class="case-diagram">
  <div class="cap">개선 전: 발화 종료 후 순차 처리</div>
  <div class="row">
    <div class="box"><b>발화 종료</b><span>녹음 파일 전체 업로드</span></div>
    <div class="box"><b>STT 약 4초</b><span>파일 단위 일괄 변환</span></div>
    <div class="box"><b>LLM 약 1초</b><span>응답 생성</span></div>
    <div class="box"><b>TTS 약 1초</b><span>음성 합성 후 재생</span></div>
  </div>
  <div class="cap">개선 후: 발화 중 스트리밍 처리</div>
  <div class="row">
    <div class="box"><b>발화 중</b><span>오디오를 WebSocket으로 실시간 스트리밍</span></div>
    <div class="box"><b>스트리밍 STT</b><span>500ms 단위로 변환, 발화 종료 시점에 대부분 완료</span></div>
    <div class="box"><b>LLM · TTS</b><span>응답 생성과 음성 합성</span></div>
    <div class="box"><b>약 2초</b><span>발화 종료 후 AI 응답 재생까지</span></div>
  </div>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 1. 일괄 업로드에서 실시간 스트리밍 전송으로</h4>
  <p>백엔드가 WebSocket 기반 스트리밍 STT를 도입하는 데 맞춰, 프론트엔드의 녹음 파이프라인을 다시 설계했습니다. 발화가 끝난 뒤 파일 하나로 업로드하던 방식에서, <strong>녹음 중인 오디오를 WebSocket으로 실시간 스트리밍 전송</strong>하는 방식으로 바꿨습니다. STT가 발화와 병렬로 진행되면서, 발화가 끝나는 시점에는 변환이 대부분 완료된 상태가 됐습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 2. 지연과 인식률 사이에서 처리 단위 결정</h4>
  <p>처음에는 지연을 최소화하려고 100ms 단위로 처리했지만, 단위가 짧을수록 음절이 잘려 한국어 인식률이 떨어졌습니다. 백엔드와 함께 여러 크기로 테스트해, 지연과 인식률이 모두 허용 범위에 들어오는 <strong>500ms</strong>를 STT 처리 단위로 정했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li>발화 후 응답까지 <strong>약 7초 → 약 2초, 지연 시간 약 70% 단축</strong> (백엔드와 함께 달성)</li>
    <li>응답 대기가 사람 간 대화에 가까운 수준으로 줄어 훈련의 몰입도가 높아졌습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">함께 해결한 문제. 무음 구간의 STT 환각</h4>
  <p><strong>문제.</strong> 스트리밍 전송 이후, 사용자가 말하지 않은 구간에서도 STT 결과에 <strong>"아 아 아 아" 같은 의미 없는 텍스트</strong>가 생성됐습니다. 무음 구간의 배경 잡음까지 그대로 전송되면서, STT가 이를 발화로 인식한 환각(hallucination)이었습니다.</p>
  <p><strong>해결.</strong> Web Audio API의 <strong>AnalyserNode로 마이크 입력 레벨을 실시간 측정</strong>하고, 임계값 이하 구간은 무음으로 판단해 전송하지 않는 <strong>노이즈 게이트</strong>를 적용했습니다. 그 결과 무음 구간에서 의미 없는 텍스트가 생성되는 현상이 크게 줄었습니다.</p>
</div>
