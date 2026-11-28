---
title: "AI 회고와 제품 에이전트: 기다리는 대화에서 흐르는 대화로"
summary: "AI와 대화하며 하루를 돌아보는 회고와, 대화만으로 제품 기능을 쓰는 에이전트를 만들었습니다. 응답 전체를 기다렸다 그리던 방식을 HTTP 스트리밍으로 바꾸고, 응답 타입에 따라 마크다운, 진행 상태, 추천 질문, 기능 컴포넌트를 나눠 그리는 구조를 설계했습니다."
project: newrrow
order: 2
rank: 2
short: "AI 회고와 제품 에이전트"
highlight: "HTTP 스트리밍과 타입별 렌더링"
project_label: "LLM 기반 역량 교육 플랫폼"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>LLM과의 통신은 백엔드가 맡고, 프론트엔드는 사용자의 메시지를 보내고 내려오는 응답을 화면에 그리는 구조였습니다. 처음에는 <strong>백엔드 응답이 모두 내려올 때까지 기다렸다가</strong> 한 글자씩 그려 주는 방식으로 구현했는데, 답이 길수록 사용자가 아무것도 보지 못한 채 기다리는 시간이 길어졌습니다. 대화형 기능에서 이 공백은 "멈춘 것 같다"는 느낌으로 이어졌습니다.</p>
  <p>응답의 형태도 하나가 아니었습니다. 바로 읽는 텍스트 답변도 있지만, 링크를 버튼으로 보여주거나, 다음에 할 질문을 추천하거나, 목표 추가처럼 <strong>특정 기능 화면을 띄워야 하는 응답</strong>도 있었습니다. 텍스트만 흘려보내는 채팅으로는 담을 수 없었습니다.</p>
</div>

<div class="case-diagram">
  <div class="cap">개선 전: 다 받은 뒤에 그리기</div>
  <div class="row">
    <div class="box"><b>메시지 전송</b><span>요청 후 대기</span></div>
    <div class="box"><b>응답 전체 수신</b><span>그동안 화면은 로딩만</span></div>
    <div class="box"><b>한 글자씩 출력</b><span>받은 뒤에야 보이기 시작</span></div>
  </div>
  <div class="cap" style="margin-top:12px">개선 후: 받는 대로 판단하고 그리기</div>
  <div class="row">
    <div class="box"><b>스트림 열기</b><span>HTTP 연결을 열어 두고 데이터를 조각으로 수신</span></div>
    <div class="box"><b>타입 판단</b><span>들어온 조각의 타입을 먼저 확인</span></div>
    <div class="box"><b>즉시 렌더링</b><span>텍스트는 받는 대로 출력, 그 외는 타입별 컴포넌트</span></div>
  </div>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 1. 응답을 기다리지 않고 스트리밍으로</h4>
  <p>응답 전체를 한 번에 받는 대신, <strong>HTTP 연결을 열어 두고 데이터를 스트리밍으로 받는 방식</strong>으로 바꿨습니다. 조각이 도착할 때마다 타입을 먼저 판단하고, 텍스트라면 받는 즉시 이어 붙여 출력했습니다. 사용자는 백엔드가 답을 다 만들 때까지 기다리지 않고, 첫 문장부터 바로 읽을 수 있게 됐습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 2. 응답 타입에 따라 다르게 그리기</h4>
  <table class="case-table">
    <tr><th>응답</th><th>화면에서의 처리</th></tr>
    <tr><td>텍스트 답변</td><td>마크다운 렌더러로 받는 대로 출력</td></tr>
    <tr><td>진행 상태(trace)</td><td>본문이 오기 전, 에이전트가 지금 무엇을 처리하고 있는지 문구로 표시. 둘 다 없으면 로딩 애니메이션</td></tr>
    <tr><td>링크</td><td>답변 안의 링크를 해당 화면으로 이동하는 버튼으로 표시</td></tr>
    <tr><td>추천 질문(follow-up)</td><td>마지막 답변 아래에 다음 질문 버튼으로 표시, 누르면 바로 전송</td></tr>
    <tr><td>기능 응답</td><td>목표 추가, 회고 작성 이동처럼 응답 타입에 맞는 전용 컴포넌트 렌더링</td></tr>
  </table>
  <p>답변을 기다리는 동안에도 진행 상태가 보이고, 답변이 끝나면 다음 행동이 버튼으로 이어지도록 해, 대화가 한 번에 끝나지 않고 자연스럽게 이어지게 했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 3. 대화 로직과 화면을 나눈 구조</h4>
  <div class="case-diagram">
    <div class="row">
      <div class="box"><b>노출 조건 컴포넌트</b><span>계약 형태, 다국어 지원 여부, 테넌트 조건을 한 곳에서 검사</span></div>
      <div class="box"><b>Provider</b><span>입력값, 알림, 채팅 상태를 한 곳에서 관리</span></div>
      <div class="box"><b>useAgentStreamChat</b><span>채팅 ID, 메시지 목록, 스트리밍 여부, 진행 상태, 추천 질문과 스트림 처리 로직</span></div>
    </div>
    <div class="row">
      <div class="box"><b>플로팅 버튼</b><span>에이전트 열기와 알림 표시</span></div>
      <div class="box"><b>대시보드</b><span>대화가 없을 때 시작 질문 버튼</span></div>
      <div class="box"><b>채팅</b><span>사용자·에이전트 메시지와 입력창</span></div>
    </div>
  </div>
  <p>스트림을 열고 타입별로 상태를 갱신하는 로직은 <strong>하나의 커스텀 훅</strong>에 모으고, 화면 컴포넌트는 그 상태를 그리기만 하도록 나눴습니다. 화면에 들어가면 진행 중인 채팅을 이어서 불러오고, 없으면 새 채팅을 만들도록 해 대화가 끊기지 않게 했습니다. 노출 조건도 한 컴포넌트에 모아, 에이전트를 붙일 페이지에서는 컴포넌트 하나만 렌더하면 되도록 했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 4. 사용자가 먼저 묻지 않아도 시작되는 대화</h4>
  <ul class="simple-list">
    <li><strong>에이전트 알림:</strong> 알림은 화면 렌더링을 막지 않도록 Suspense 없이 비동기로 조회하고, 알림이 오면 플로팅 버튼 위에 표시했습니다. 알림을 누르면 그 내용에 맞는 질문이 바로 전송되며 대화가 시작됩니다.</li>
    <li><strong>시작 질문과 추천 질문:</strong> 대화가 비어 있을 때는 대시보드에 자주 쓰는 질문을 버튼으로, 답변 뒤에는 이어서 할 질문을 버튼으로 보여줘, 무엇을 물어야 할지 몰라도 기능을 쓸 수 있게 했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li>응답 전체를 기다리던 공백 없이, <strong>첫 문장부터 바로 보이는 대화 경험</strong>으로 바꿨습니다.</li>
    <li>텍스트뿐 아니라 링크, 추천 질문, 기능 화면까지 <strong>하나의 대화 흐름 안에서</strong> 다룰 수 있는 구조를 만들었습니다.</li>
    <li>대화 로직을 훅 하나로 모아, 에이전트를 노출할 페이지를 늘리거나 새 응답 타입을 추가할 때 화면 쪽 변경을 최소화했습니다.</li>
  </ul>
</div>

<div class="case-note">
  <p>지금 다시 만든다면 <strong>AG-UI</strong> 프로토콜을 활용하겠습니다. 지금 구조는 백엔드가 응답 타입을 미리 정해 내려주고 프론트가 그에 맞는 화면을 그리는 방식이라, 새 기능을 붙일 때마다 타입과 컴포넌트를 함께 늘려야 했습니다. AG-UI로 화면 이동, 목표 추가 같은 동작을 <strong>프론트엔드에서 툴로 정의</strong>해 두면, 에이전트가 상황에 맞는 툴을 스스로 골라 호출할 수 있어 훨씬 자율성 높은 에이전트를 만들 수 있습니다. 실제로 퇴사 전 이 방향을 연구하고 있었습니다.</p>
</div>
