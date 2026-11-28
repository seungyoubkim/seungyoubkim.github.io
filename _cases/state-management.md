---
title: "상태 관리 구조의 변화: MobX에서 TanStack Query, Zustand까지"
summary: "세 번의 신규 프로젝트에서 상태 관리 구조를 매번 다시 설계했습니다. 그때마다 팀의 상황과 기술의 성숙도, 서비스 규모를 따져 구조를 정했고, 앞 프로젝트에서 드러난 한계를 다음 설계에 반영했습니다."
project: newrrow
order: 3
rank: 5
short: "상태 관리 구조의 변화"
highlight: "세 번의 상태 관리 재설계"
project_label: "세 프로젝트에 걸친 사례"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>상태 관리 구조는 프로젝트 초기에 한 번 정하면 거의 모든 화면 코드에 퍼지기 때문에, 나중에 바꾸기가 가장 어려운 결정 중 하나입니다. 그런데 세 프로젝트는 <strong>팀이 익숙한 기술, 업계에서 검증된 기술, 서비스의 규모</strong>가 모두 달랐습니다.</p>
  <p>그래서 정답 하나를 정해 두고 반복하기보다, 프로젝트마다 그 시점의 조건에서 가장 나은 구조를 고르고, 운영하면서 드러난 한계를 다음 설계에 반영하는 것을 목표로 삼았습니다.</p>
</div>

<div class="case-flow">
  <div class="step">
    <div class="when">2021 · ATS</div>
    <div class="name">MobX 계층 구조</div>
    <div class="desc">사내 표준이던 MobX로 Repository · Model · Store · Hooks 역할 분리</div>
  </div>
  <div class="step">
    <div class="when">2022 · 습관 형성 앱</div>
    <div class="name">TanStack Query + Context</div>
    <div class="desc">검증된 서버 상태 도구로 전환하고, 남은 상태는 Context로</div>
  </div>
  <div class="step">
    <div class="when">2023 · 역량 교육 플랫폼</div>
    <div class="name">TanStack Query + Zustand</div>
    <div class="desc">규모가 커지며 생긴 Context의 리렌더링 문제를 Zustand로 해결</div>
  </div>
</div>

<div class="case-section">
  <h4 class="case-h">해결 과정 1. ATS: 팀이 익숙한 MobX로, 역할을 나눠서</h4>
  <p>당시 사내에서는 <strong>MobX를 주력 상태 관리 기술</strong>로 쓰고 있었고, React Query는 아직 널리 알려지고 검증되기 전이었습니다. 새 기술을 도입하는 위험보다 구성원 모두가 익숙한 MobX로 빠르고 안정적으로 만드는 쪽이 낫다고 판단했습니다.</p>
  <p>대신 채용 관리 솔루션은 포지션, 지원자, 전형, 평가처럼 다루는 데이터가 많고 화면 간 관계도 복잡했기 때문에, 로직이 컴포넌트에 흩어지지 않도록 데이터 계층을 역할별로 나눴습니다.</p>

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

  <p>대부분의 로직이 Store에 몰릴 수 있다는 점을 고려해, 화면 단위 로직은 커스텀 훅으로 분리했습니다. Store는 도메인 상태에 집중하고, 훅이 화면별 ViewModel에 가까운 역할을 하도록 했습니다.</p>
  <p><strong>남은 한계:</strong> 서버 데이터의 로딩·에러 상태, 캐시, 다시 불러오기 같은 코드를 Store마다 직접 짜야 했고, 비슷한 코드가 반복됐습니다. 여러 화면이 같은 데이터를 쓸 때 언제 다시 불러올지도 직접 관리해야 했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 과정 2. 습관 형성 앱: 서버 상태는 React Query에 맡기다</h4>
  <p>습관 형성 앱을 시작할 무렵에는 React Query(현 TanStack Query)가 업계에서 널리 쓰이며 충분히 검증된 기술이 되어 있었습니다. ATS에서 직접 짜던 서버 데이터 관리 코드를 대부분 대신해 줄 수 있었습니다.</p>

  <table class="case-table">
    <tr><th>ATS에서 직접 관리하던 것</th><th>React Query가 대신하는 것</th></tr>
    <tr><td>같은 데이터를 쓰는 화면마다 API 호출</td><td>같은 키의 요청은 한 번만 보내고, 여러 컴포넌트가 결과를 공유</td></tr>
    <tr><td>Store마다 직접 만든 캐시</td><td>키 단위 캐시. 다시 진입하면 캐시를 먼저 보여주고 뒤에서 최신화</td></tr>
    <tr><td>수정 후 관련 데이터를 수동으로 다시 불러오기</td><td>invalidate 한 줄로 관련 데이터를 자동 갱신</td></tr>
    <tr><td>화면 복귀·재연결 시 갱신 로직</td><td>포커스 복귀, 네트워크 재연결 시 자동 refetch</td></tr>
    <tr><td>로딩·에러 상태, 재시도 코드</td><td>상태 값과 재시도, 페이지네이션·무한 스크롤 기본 제공</td></tr>
  </table>

  <p>이런 장점 때문에 <strong>서버 상태는 React Query, 클라이언트 상태는 따로</strong> 관리하는 구조로 바꿔 설계했습니다. 서버 상태를 넘기고 나니 클라이언트 전역 상태는 크게 줄었고, 이유 없이 외부 라이브러리를 늘리지 않는다는 기준에 따라 남은 전역 상태는 <strong>Context API</strong>로 관리했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 과정 3. 역량 교육 플랫폼: 규모가 키운 Context의 한계</h4>
  <p>같은 원칙으로 역량 교육 플랫폼을 시작했지만, 화면과 기능이 늘어나면서 문제가 드러났습니다. Context 값 하나만 바뀌어도 그 Context를 구독하는 컴포넌트가 모두 다시 렌더링됐습니다. React.memo는 props 변화만 막기 때문에 Context 변경으로 생기는 렌더링은 막을 수 없었습니다.</p>

  <table class="case-table">
    <tr><th>검토한 방법</th><th>장점</th><th>한계</th></tr>
    <tr><td>Context를 역할별로 잘게 분할</td><td>외부 의존성 없음</td><td>Provider가 계속 늘고, 쓰는 곳이 바뀔 때마다 경계를 다시 나눠야 함</td></tr>
    <tr><td>상위에서 읽어 memo된 하위에 props로 전달</td><td>기존 구조 유지</td><td>감싸는 코드가 컴포넌트마다 늘어 관리 부담 증가</td></tr>
    <tr class="pick"><td>Zustand 셀렉터 구독</td><td>쓰는 값이 바뀔 때만 렌더링, Provider 불필요, 가벼움</td><td>의존성 하나 추가</td></tr>
  </table>

  <p>관리 부담이 가장 작은 <strong>Zustand</strong>로 도메인별 전역 상태를 옮겼습니다. 인증처럼 꼭 필요한 값만 Context에 남기고, 서버 상태는 TanStack Query, 도메인 전역 상태는 Zustand, 화면 안에서만 쓰는 상태는 컴포넌트 상태로 역할을 나눴습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li><strong>서버 데이터 관리 코드 제거:</strong> Store마다 반복되던 로딩·캐시·다시 불러오기 코드를 React Query로 대체해, 화면 코드는 데이터를 어떻게 보여줄지에만 집중하게 됐습니다.</li>
    <li><strong>중복 요청 감소:</strong> 여러 화면이 같은 데이터를 써도 요청은 한 번만 나가고, 수정 후에는 관련 데이터가 자동으로 최신화돼 화면 간 데이터 불일치가 줄었습니다.</li>
    <li><strong>불필요한 리렌더링 해소:</strong> Zustand 셀렉터 구독으로 바꾼 뒤, 상태를 실제로 쓰는 컴포넌트만 다시 렌더링되도록 바뀌었습니다.</li>
    <li><strong>역할이 분명한 구조:</strong> 상태의 종류마다 둘 곳이 정해져 있어, 새 기능을 만들 때 상태를 어디에 둘지 고민하는 시간이 줄고 코드 리뷰 기준도 명확해졌습니다.</li>
  </ul>
</div>

<div class="case-note">
  <p>라이브러리를 줄이려던 판단 자체는 틀리지 않았지만, 규모가 커졌을 때의 비용까지 처음부터 따져봤어야 했습니다. 지금은 구조를 정할 때 지금 필요한 것뿐 아니라, 화면과 상태가 두세 배로 늘었을 때를 함께 검토합니다.</p>
</div>
