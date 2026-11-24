---
title: "상태 관리 구조의 변화: MobX에서 Zustand까지"
layout: Post
content-type: "static"
permalink: /portfolio/state-management
custom_css: case
noindex: true
---

<a class="case-back" href="/portfolio">포트폴리오로 돌아가기</a>

<p class="case-lead">세 번의 신규 프로젝트에서 상태 관리 구조를 매번 다시 설계했습니다. 도구를 바꿔 본 기록이 아니라, 앞 프로젝트에서 드러난 한계를 다음 프로젝트의 설계에 반영해 온 과정입니다.</p>

<dl class="case-meta">
  <dt>프로젝트</dt><dd>ATS(2021) → (구)뉴로우(2022) → 뉴로우(2023~2025)</dd>
  <dt>역할</dt><dd>세 프로젝트 모두 프론트엔드 초기 아키텍처 설계, (구)뉴로우부터 FE 파트 리드</dd>
  <dt>기술</dt><dd>MobX, TanStack Query, React Context API, Zustand</dd>
</dl>

<div class="case-flow">
  <div class="step">
    <div class="when">2021 · ATS</div>
    <div class="name">MobX 계층 구조</div>
    <div class="desc">Repository · Model · Store · Hooks로 역할을 나눈 구조</div>
  </div>
  <div class="step">
    <div class="when">2022 · (구)뉴로우</div>
    <div class="name">TanStack Query + Context</div>
    <div class="desc">서버 상태를 TanStack Query로 넘기고, 남은 상태는 Context로</div>
  </div>
  <div class="step">
    <div class="when">2023 · 뉴로우</div>
    <div class="name">TanStack Query + Zustand</div>
    <div class="desc">Context의 리렌더링 한계를 Zustand 셀렉터 구독으로 재설계</div>
  </div>
</div>

<div class="case-section">
  <h2 class="section-title">1. ATS: 역할을 나눈 MobX 구조</h2>
  <p>채용 관리 솔루션은 포지션, 지원자, 전형, 평가처럼 다루는 데이터가 많고 화면 간 관계도 복잡했습니다. 로직이 컴포넌트에 흩어지지 않도록 데이터 계층을 역할별로 나눴습니다.</p>

  <div class="case-diagram">
    <div class="cap">데이터 흐름</div>
    <div class="row">
      <div class="box"><b>Repository</b><span>API 호출</span></div>
      <div class="box"><b>Model</b><span>요청·응답 타입, VO</span></div>
      <div class="box"><b>Store</b><span>응답을 VO로 가공, 도메인 상태와 로직</span></div>
      <div class="box"><b>Hooks</b><span>화면 단위 로직</span></div>
      <div class="box"><b>View</b><span>그리기만 담당</span></div>
    </div>
  </div>

  <p>설계 당시에도 <strong>대부분의 로직이 Store에 몰릴 수 있다</strong>는 점이 보였습니다. 그래서 화면 단위 로직은 커스텀 훅으로 분리해, Store는 도메인 상태에 집중하고 훅이 화면별 ViewModel에 가까운 역할을 하도록 했습니다.</p>
  <p>그래도 서버 데이터의 로딩 상태, 캐시, 다시 불러오기 같은 코드는 Store마다 비슷하게 반복됐습니다. 이 경험이 다음 프로젝트의 출발점이 됐습니다.</p>
</div>

<div class="case-section">
  <h2 class="section-title">2. (구)뉴로우: 서버 상태를 분리하다</h2>
  <p>React Native 앱을 새로 만들면서 서버 상태와 클라이언트 상태를 처음부터 나눴습니다. 서버에서 온 데이터의 캐시와 동기화는 <strong>TanStack Query</strong>에 맡기고, 직접 짜던 반복 코드를 없앴습니다.</p>
  <p>서버 상태를 넘기고 나니 클라이언트 전역 상태는 크게 줄었습니다. 저는 이유 없이 외부 라이브러리를 늘리지 않는 것을 기준으로 삼고 있어서, 남은 전역 상태는 별도 라이브러리 없이 <strong>Context API</strong>로 관리하는 구조를 택했습니다.</p>
</div>

<div class="case-section">
  <h2 class="section-title">3. 뉴로우: 규모가 키운 Context의 한계</h2>
  <p>같은 원칙으로 뉴로우를 시작했지만, 화면과 기능이 늘어나면서 문제가 드러났습니다. Context 값 하나만 바뀌어도 그 Context를 구독하는 컴포넌트가 모두 다시 렌더링됐습니다. React.memo는 props 변화만 막기 때문에 Context 변경으로 생기는 렌더링은 막을 수 없었습니다.</p>

  <table class="case-table">
    <tr><th>검토한 방법</th><th>장점</th><th>한계</th></tr>
    <tr><td>Context를 역할별로 잘게 분할</td><td>외부 의존성 없음</td><td>Provider가 계속 늘고, 쓰는 곳이 바뀔 때마다 경계를 다시 나눠야 함</td></tr>
    <tr><td>상위에서 읽어 memo된 하위에 props로 전달</td><td>기존 구조 유지</td><td>감싸는 코드가 컴포넌트마다 늘어 관리 부담 증가</td></tr>
    <tr class="pick"><td>Zustand 셀렉터 구독</td><td>쓰는 값이 바뀔 때만 렌더링, Provider 불필요, 가벼움</td><td>의존성 하나 추가</td></tr>
  </table>

  <p>관리 부담이 가장 작은 <strong>Zustand</strong>로 도메인별 전역 상태를 옮겼습니다. 인증처럼 꼭 필요한 전역 값만 Context에 남기고, 서버 상태는 TanStack Query, 도메인 전역 상태는 Zustand, 화면 안에서만 쓰는 상태는 컴포넌트 상태로 역할을 나눴습니다. 그 결과 상태를 실제로 쓰는 컴포넌트만 다시 렌더링되도록 바뀌었습니다.</p>
</div>

<div class="case-note">
  <p>라이브러리를 줄이려던 판단 자체는 틀리지 않았지만, 규모가 커졌을 때의 비용까지 처음부터 따져봤어야 했습니다. 지금은 구조를 정할 때 지금 필요한 것뿐 아니라, 화면과 상태가 두세 배로 늘었을 때를 함께 검토합니다.</p>
</div>

<div class="case-next">
  <a href="/portfolio/newrrow">뉴로우: 웹·앱 하이브리드 구조와 AI 롤플레잉</a>
  <a href="/portfolio/ai-productivity">AI 개발 방식 정착과 사내 기술 교육</a>
</div>
