---
title: "AI 롤플레잉 소통 훈련: 7초의 침묵을 2초로"
summary: "AI 인물과 실시간 음성으로 대화하며 소통을 연습하는 훈련에서, 말을 마친 뒤 응답까지 5~7초가 걸려 몰입이 깨졌습니다. 백엔드와 함께 음성 처리 방식을 스트리밍으로 바꾸고, 프론트엔드에서는 음성을 잘게 나눠 보내는 녹음 흐름을 다시 설계해 응답 시간을 약 2초로 줄였습니다."
project: newrrow
order: 1
rank: 1
short: "AI 롤플레잉 소통 훈련"
highlight: "응답 지연 7초 → 2초"
project_label: "LLM 기반 역량 교육 플랫폼"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>팀원 면담, 협업 상황 같은 시나리오에 맞춰 AI 인물과 <strong>WebRTC 기반 화상·음성 통화</strong>로 대화하며 소통을 연습하는 기능이었습니다. 그런데 사용자가 말을 마친 뒤 AI가 대답하기까지 <strong>5~7초의 침묵</strong>이 생겼습니다. 실제 사람과 대화하는 느낌이 핵심인 훈련에서, 이 침묵은 몰입을 가장 크게 깨뜨리는 문제였습니다.</p>
  <p>원인을 나눠 보니 <strong>발화 → STT(약 4초) → LLM(약 1초) → TTS(약 1초)</strong>가 모두 순서대로 처리되고 있었습니다. 특히 사용자가 말을 다 끝낸 뒤에야 음성 전체를 올려 텍스트로 바꾸는 STT 구간이 가장 큰 병목이었습니다.</p>
</div>

<div class="case-diagram">
  <div class="cap">개선 전: 말을 다 끝낸 뒤 한 번에 처리</div>
  <div class="row">
    <div class="box"><b>발화 종료</b><span>녹음 파일 전체 업로드</span></div>
    <div class="box"><b>STT 약 4초</b><span>파일 전체를 텍스트로 변환</span></div>
    <div class="box"><b>LLM 약 1초</b><span>응답 생성</span></div>
    <div class="box"><b>TTS 약 1초</b><span>음성 합성 후 재생</span></div>
  </div>
  <div class="cap" style="margin-top:12px">개선 후: 말하는 동안 이미 처리</div>
  <div class="row">
    <div class="box"><b>발화 중</b><span>500ms 단위로 음성을 WebSocket으로 전송</span></div>
    <div class="box"><b>STT</b><span>들어오는 대로 변환해, 발화가 끝나면 거의 바로 텍스트 완성</span></div>
    <div class="box"><b>LLM · TTS</b><span>응답 생성과 음성 합성</span></div>
    <div class="box"><b>약 2초</b><span>발화 종료 후 AI 응답 재생까지</span></div>
  </div>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 1. 말하는 동안 음성을 잘게 나눠 보내기</h4>
  <p>백엔드가 WebSocket 기반 스트리밍 STT를 도입하는 데 맞춰, 프론트엔드의 녹음 흐름을 바꿨습니다. 말이 끝날 때까지 기다렸다가 파일 하나로 올리던 방식에서, <strong>녹음하는 동안 음성을 일정 단위(chunk)로 잘라 WebSocket으로 바로 전송</strong>하는 방식으로 다시 만들었습니다. 그래서 사용자가 말을 마치는 시점에는 STT가 이미 대부분 끝나 있게 됐습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 2. 연결은 필요한 순간에만</h4>
  <p>이 훈련은 쉬지 않고 말을 주고받는 채팅이 아니라, 한 사람씩 차례로 말하는 대화입니다. 그래서 WebSocket을 계속 열어 두지 않고 <strong>사용자가 말을 시작할 때 연결하고, STT 결과를 받으면 바로 닫도록</strong> 연결 생명주기를 관리했습니다. 서버의 연결 자원을 아끼는 백엔드 설계와 같은 기준으로 맞춘 것입니다. 연결이 끊기거나 실패했을 때도 사용자가 같은 발화를 다시 시도할 수 있도록 상태를 정리했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 3. 말하지 않는 구간은 보내지 않기</h4>
  <p>사용자가 아무 말도 하지 않았는데 STT 결과에 <strong>"아 아 아 아"처럼 의미 없는 텍스트</strong>가 들어오는 현상이 있었습니다. 말이 없는 구간의 작은 잡음까지 음성으로 전송되면서, STT가 이를 말소리로 잘못 인식한 것입니다. 그래서 Web Audio API의 <strong>AnalyserNode로 마이크 입력 음량을 실시간으로 측정</strong>하고, 일정 크기 이하의 구간은 말이 없는 것으로 보고 전송하지 않는 <strong>노이즈 게이트</strong>를 적용했습니다. 그 결과 말이 없을 때 의미 없는 텍스트가 인식되는 현상이 크게 줄었습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 4. 청크 크기는 측정해서 정하기</h4>
  <p>처음에는 지연을 최대한 줄이려고 100ms 단위로 나눠 보냈지만, 한국어는 음절 특성상 너무 짧게 자르면 인식률이 떨어졌습니다. 백엔드와 함께 여러 크기로 테스트해 <strong>속도와 인식률의 균형점인 500ms</strong>로 정했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li>발화 후 응답까지 <strong>약 7초 → 약 2초, 지연 시간 약 70% 단축</strong> (백엔드와 함께 달성)</li>
    <li>실제 사람과 대화하는 듯한 흐름이 만들어져 훈련의 몰입도가 높아졌습니다.</li>
    <li>말이 없는 구간에서 의미 없는 텍스트가 인식되는 현상이 크게 줄었습니다.</li>
  </ul>
</div>

<div class="case-note">
  <p>느린 원인을 한 구간씩 나눠 재 보니, 가장 큰 병목은 처리 속도가 아니라 "다 끝날 때까지 기다리는 구조"였습니다. 프론트엔드에서 데이터를 언제, 어떤 단위로 보내느냐가 체감 속도를 크게 바꿀 수 있다는 것을 배웠습니다.</p>
</div>
