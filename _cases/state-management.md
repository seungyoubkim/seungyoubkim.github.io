---
title: "상황에 맞춘 상태 관리 설계: MobX에서 TanStack Query, Zustand까지"
summary: "세 번의 신규 프로젝트에서 팀 상황, 기술 생태계, 서비스 구조에 맞춰 상태 관리 구조를 다시 설계했습니다. MobX 계층 구조에서 서버 상태를 TanStack Query로 분리했고, 이후 드러난 Context 리렌더링 문제는 Zustand 셀렉터 구독으로 해결하며 앞선 구조의 한계를 다음 설계에 반영했습니다."
hook: "세 프로젝트에서 팀 상황에 맞춰 고르고, 한계는 다음 설계에 반영한 기록"
tags: ["MobX", "TanStack Query", "Zustand"]
project: old-newrrow
order: 2
rank: 5
short: "상태 관리 구조의 변화"
highlight: "세 번의 상태 관리 재설계"
project_label: "세 프로젝트에 걸친 사례"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>상태 관리 구조는 처음 잡아 두면 나중에 고치기 까다로운 부분 중 하나입니다. 그런데 세 프로젝트는 <strong>팀의 기술 숙련도와 일정, 당시의 기술 생태계, 상태가 쓰이는 구조</strong>가 모두 달랐습니다. 그래서 프로젝트마다 그 시점의 조건에 맞는 구조를 고르고, 운영하며 드러난 한계를 다음 설계에 반영했습니다.</p>
</div>

<div class="case-flow">
  <div class="step">
    <div class="when">2021 · ATS</div>
    <div class="name">MobX 계층 구조</div>
    <div class="desc">팀 숙련도와 일정을 고려해 사내 주력 MobX를 택하고, 계층별 역할 분리</div>
  </div>
  <div class="step">
    <div class="when">2022 · 온보딩 앱</div>
    <div class="name">TanStack Query + Context</div>
    <div class="desc">서버 상태를 분리하고, 줄어든 클라이언트 상태는 Context로</div>
  </div>
  <div class="step">
    <div class="when">2023 · 역량 교육 플랫폼</div>
    <div class="name">TanStack Query + Zustand</div>
    <div class="desc">Context 리렌더링 문제를 셀렉터 구독으로 해결</div>
  </div>
</div>

<div class="case-section">
  <h4 class="case-h">해결 과정 1. ATS: 팀 상황에 맞춘 MobX, 대신 역할은 엄격하게</h4>
  <p>당시는 React Query, SWR 같은 서버 상태 관리 라이브러리가 개발 커뮤니티에서 막 주목받기 시작하던 시기였습니다. 저는 서버 상태를 별도로 관리하는 구조를 도입하고 싶었고, ATS가 Next.js 기반이었기 때문에 Next.js를 만든 Vercel의 <strong>SWR 도입을 먼저 제안</strong>했습니다. 하지만 동료들이 MobX에 익숙했고, 빠르게 개발해야 하는 일정이었으며, 이후 인원 충원까지 고려하면 사내 주력 기술로 구현하는 편이 팀 전체 생산성에 유리하다고 판단해 <strong>MobX 패턴으로 구현하기로 결정</strong>했습니다.</p>
  <p>MobX는 자유도가 높아, 역할을 명확히 나누지 않으면 개발자마다 구현 방식이 달라지고 코드 복잡도가 빠르게 높아질 수 있습니다. 그래서 유지보수성을 위해 <strong>데이터 계층별 역할을 명확히 나누는 구조</strong>로 구현했습니다.</p>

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

  <p>로직이 Store에 몰리지 않도록 화면 단위 로직은 커스텀 훅으로 분리했습니다. Store는 도메인 상태에 집중하고, 훅은 화면별 ViewModel에 가까운 역할을 맡아 각 계층에 무엇을 둘지 기준이 분명해졌습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 과정 2. 온보딩 앱: 서버 상태를 TanStack Query로 분리</h4>
  <p>ATS 구조에서는 서버 데이터도 Store에 담아 관리했기 때문에, <strong>로딩·에러 상태, 캐시, 다시 불러올 시점 같은 서버 동기화 로직을 Store마다 직접 구현</strong>해야 했고 비슷한 코드가 반복됐습니다. 온보딩 앱을 시작할 무렵에는 React Query(현 TanStack Query)가 널리 쓰이며 레퍼런스도 충분히 쌓여 있어, 이 문제를 개선할 수 있는 방법이라고 판단해 도입했습니다.</p>

  <table class="case-table nowrap-key">
    <tr><th>구분</th><th>MobX Store에서 직접 구현</th><th>TanStack Query로 대체</th></tr>
    <tr><td>중복 요청</td><td>같은 데이터를 쓰는 화면마다 각각 API 호출</td><td>같은 쿼리 키 요청은 하나로 합치고, staleTime 동안 캐시를 재사용해 결과 공유</td></tr>
    <tr><td>캐시</td><td>Store마다 캐시를 직접 구현</td><td>쿼리 키 단위 캐시로, 재진입 시 캐시를 먼저 보여주고 백그라운드에서 최신화</td></tr>
    <tr><td>수정 후 갱신</td><td>관련 데이터를 수동으로 다시 불러오기</td><td>mutation 이후 관련 쿼리를 invalidate해 자동 갱신</td></tr>
    <tr><td>요청 상태</td><td>로딩·에러 상태와 재시도 코드를 Store마다 작성</td><td>로딩·에러 상태 값과 자동 재시도 기본 제공</td></tr>
  </table>

  <p>서버 상태를 분리하고 나니 클라이언트 전역 상태는 크게 줄었습니다. 남은 상태만을 위해 외부 라이브러리를 늘릴 이유는 없다고 판단해, 클라이언트 전역 상태는 <strong>Context API</strong>로 관리했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 과정 3. 역량 교육 플랫폼: Context 리렌더링 문제와 Zustand 도입</h4>
  <p>같은 구조로 역량 교육 플랫폼을 시작했지만, Context로 관리하던 클라이언트 상태를 특정 도메인 안에서 여러 계층의 컴포넌트가 함께 쓰게 되면서 문제가 드러났습니다. <strong>Context 값 하나만 바뀌어도 그 Context를 구독하는 컴포넌트가 모두 다시 렌더링</strong>됐습니다.</p>
  <p>처음에는 React.memo로 제어할 수 있다고 생각했지만, memo는 부모가 다시 렌더링될 때 props가 같으면 렌더링을 건너뛰는 기능이라, <code>useContext</code>로 구독한 컴포넌트가 Context 변경으로 다시 렌더링되는 것은 막을 수 없었습니다. Context를 사용 단위로 더 잘게 나눠 엄격하게 관리하면 렌더링 문제는 막을 수 있지만, Provider와 경계 관리 부담이 늘고 개발자 경험이 떨어져 결국 개발 리소스 증가로 이어진다고 판단했습니다.</p>

  <table class="case-table">
    <tr><th>검토한 방법</th><th>장점</th><th>한계</th></tr>
    <tr><td>Context + React.memo</td><td>기존 구조 유지</td><td>구독 컴포넌트 자체의 리렌더링은 막을 수 없고, 값을 골라 memo된 하위로 넘기는 래퍼가 컴포넌트마다 늘어남</td></tr>
    <tr><td>Context를 사용 단위로 분할</td><td>외부 의존성 없음</td><td>Provider가 계속 늘고, 쓰는 곳이 바뀔 때마다 경계를 다시 나눠야 함</td></tr>
    <tr class="pick"><td>Zustand 셀렉터 구독</td><td>쓰는 값이 바뀔 때만 렌더링, Provider 불필요</td><td>의존성 하나 추가</td></tr>
  </table>

  <p>그래서 관리 부담이 적으면서 필요한 부분만 렌더링을 최적화할 수 있는 <strong>Zustand</strong>를 검토했고, 충분히 대중적이고 검증된 라이브러리라 도입에 적합하다고 판단했습니다.</p>
  <ul class="simple-list">
    <li><strong>셀렉터 단위 구독:</strong> Zustand는 스토어를 React 트리 밖에 두고 <code>useSyncExternalStore</code>로 구독합니다. 컴포넌트는 셀렉터로 고른 값이 바뀔 때만 다시 렌더링되므로, Context처럼 같은 상태를 쓰는 컴포넌트 전체가 렌더링되지 않습니다.</li>
    <li><strong>Provider 없는 구조:</strong> 스토어가 모듈 단위로 존재해 Provider 중첩이나 경계 설계가 필요 없고, <code>getState()</code>로 이벤트 핸들러나 유틸 함수처럼 컴포넌트 밖에서도 상태를 읽고 바꿀 수 있습니다.</li>
    <li><strong>낮은 도입 비용:</strong> API가 작고 보일러플레이트가 적어, 도메인별 스토어로 나눠 옮기는 작업과 팀의 학습 부담이 크지 않았습니다.</li>
  </ul>

  <div class="case-diagram">
    <div class="cap">최종 역할 분담</div>
    <div class="row">
      <div class="box"><b>TanStack Query</b><span>서버 상태</span></div>
      <div class="box"><b>Zustand</b><span>도메인별 클라이언트 전역 상태</span></div>
      <div class="box"><b>Context</b><span>인증처럼 앱 전체에 필요한 값</span></div>
      <div class="box"><b>컴포넌트 상태</b><span>화면 안에서만 쓰는 상태</span></div>
    </div>
  </div>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li><strong>서버 동기화 코드 제거:</strong> Store마다 반복되던 로딩·캐시·재요청 코드를 TanStack Query로 대체해, 화면 코드는 데이터를 어떻게 보여줄지에 집중하게 됐습니다.</li>
    <li><strong>중복 요청과 데이터 불일치 감소:</strong> 여러 화면이 같은 데이터를 쓸 때 요청과 캐시를 쿼리 키 단위로 공유하고, 수정 후에는 관련 쿼리가 자동으로 갱신됐습니다.</li>
    <li><strong>불필요한 리렌더링 해소:</strong> Zustand 셀렉터 구독으로 바꾼 뒤, 상태를 실제로 쓰는 컴포넌트만 다시 렌더링되도록 바뀌었습니다.</li>
    <li><strong>상태 종류별로 둘 곳이 정해진 구조:</strong> 새 기능을 만들 때 상태를 어디에 둘지 고민하는 시간이 줄고, 코드 리뷰 기준도 명확해졌습니다.</li>
  </ul>
</div>

<div class="case-note">
  <p>현업에서 언제나 통하는 정답, 이른바 실버 불릿은 없다고 생각합니다. 그 시점의 팀 상황과 프로젝트 조건에서 가장 적합한 방안을 고르고, 운영하며 드러난 문제에는 빠르게 대응하면서 더 나은 방향을 계속 찾아가는 노력이 중요하다는 것을 다시 한번 체감했습니다.</p>
</div>
