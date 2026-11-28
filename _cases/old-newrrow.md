---
title: "앱 개발 경험 없는 팀의 첫 앱, 기술 선정부터 사내 도입까지"
summary: "사내 첫 앱 프로젝트였고, 팀에 앱 개발 경험자가 없었습니다. 어떤 기술로 만들지부터 정해야 했던 상황에서 React Native를 선택하고, 웹 개발자들만으로 iOS·Android 앱을 만들어 사내 공채 신규 입사자 온보딩에 도입했습니다."
project: old-newrrow
order: 1
rank: 3
short: "첫 앱의 기술 선정과 사내 도입"
highlight: "앱 경험 없는 팀의 첫 앱"
project_label: "SNS형 습관 형성 앱"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>이 앱은 입사 교육을 따로 운영하기 어려운 규모의 기업을 위해, <strong>미션과 올바른 습관화로 신규 입사자의 온보딩을 돕는 서비스</strong>로 준비한 제품이었습니다. 동시에 <strong>회사의 첫 앱 프로젝트</strong>였습니다. 그때까지 사내 제품은 모두 웹이었고, 프론트엔드 파트를 포함해 <strong>앱을 만들어 본 개발자가 한 명도 없었습니다.</strong> 그런데도 짧은 기간 안에 iOS와 Android 앱을 함께 만들어야 했습니다.</p>
  <p>그래서 화면을 만들기 전에 풀어야 할 문제가 세 가지 있었습니다.</p>
  <ul class="simple-list">
    <li><strong>무엇으로 만들 것인가:</strong> 웹 개발자 4명이 두 플랫폼을 동시에 만들 수 있는 기술을 골라야 했습니다. 이 선택이 틀리면 프로젝트 전체가 흔들립니다.</li>
    <li><strong>배포 후 어떻게 고칠 것인가:</strong> 웹은 배포하면 바로 반영되지만, 앱은 스토어 심사를 거쳐야 합니다. 앱 운영 경험이 없는 팀이 장애에 빠르게 대응할 방법이 필요했습니다.</li>
    <li><strong>팀이 어떻게 같은 방식으로 일할 것인가:</strong> 모두에게 처음인 기술이라, 사람마다 다른 방식으로 코드를 짜면 금방 유지보수가 어려워질 상황이었습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 1. 팀의 조건에 맞는 기술 선정</h4>
  <p>팀이 가진 것은 JavaScript와 React 경험이었고, 필요한 것은 하나의 코드로 두 플랫폼을 만드는 것이었습니다. 이 조건으로 크로스 플랫폼 기술인 React Native, Ionic, Flutter를 검토했습니다. Flutter는 Dart라는 새 언어를 익혀야 해서 일정상 먼저 제외했고, 남은 두 기술을 비교했습니다.</p>

  <table class="case-table">
    <tr><th>기준</th><th>Ionic (웹뷰)</th><th>React Native (네이티브 UI)</th></tr>
    <tr><td>호환성</td><td>웹 코드 그대로 웹·앱·데스크톱까지 사용 가능</td><td>iOS·Android 중심</td></tr>
    <tr><td>웹 개발자의 진입</td><td>웹 개발과 거의 같음</td><td>React 기반이라 차이가 크지 않음</td></tr>
    <tr class="pick"><td>사용자 경험</td><td>웹뷰의 한계로 성능과 반응성이 떨어짐</td><td>네이티브 UI 컴포넌트로 그려져 앱다운 경험</td></tr>
    <tr class="pick"><td>커뮤니티</td><td>상대적으로 작음</td><td>빠르게 성장, 자료와 라이브러리가 많음</td></tr>
  </table>

  <p>앱만 계획된 서비스라 호환성은 결정적이지 않았고, React 기반인 만큼 학습 부담도 크게 다르지 않다고 봤습니다. 대신 <strong>개발자의 편의보다 사용자 경험이 먼저</strong>라고 판단했습니다. 또 앱 경험자가 없는 팀에게는 막혔을 때 참고할 자료가 많은 것이 특히 중요했기 때문에, 커뮤니티가 크고 오래 유지될 가능성이 높은 <strong>React Native</strong>를 선택했습니다. 이 검토 내용은 기술 검토 문서로 정리해 팀과 공유하고 결정했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 2. 빠르게 만들고, 빠르게 고칠 수 있는 체계</h4>
  <ul class="simple-list">
    <li><strong>디자인 시스템 우선 구축:</strong> 화면을 만들기 전에 공통 컴포넌트부터 정리해, 처음 앱을 만드는 여러 명이 동시에 작업해도 같은 결과가 나오게 했습니다.</li>
    <li><strong>CodePush 배포 체계:</strong> JS 영역의 수정은 스토어 심사 없이 바로 배포할 수 있게 해, 앱에서도 웹처럼 빠르게 대응할 수 있도록 했습니다.</li>
    <li><strong>서버 상태 분리:</strong> 서버 데이터는 TanStack Query로, 남은 전역 상태는 Context API로 관리하는 구조를 잡았습니다. (자세한 판단 과정은 <a href="#case-state-management">상태 관리 구조의 변화</a>에 정리했습니다.)</li>
    <li><strong>네이티브 기능 연동:</strong> 미션 인증을 위한 사진·영상 촬영과 업로드, 푸시 알림처럼 웹에는 없던 영역을 직접 연동했습니다.</li>
    <li><strong>백엔드 병목 해소:</strong> 간단한 API는 Nest.js로 직접 만들고, 프론트엔드와 백엔드가 데이터 모델을 공유하게 해 기다림과 타입 불일치를 줄였습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 3. 같은 방식으로 일하는 팀</h4>
  <p>새로 합류하는 FE 개발자를 위해 온보딩 과제를 만들었습니다. 회원가입·로그인과 토큰 갱신, 게시글과 댓글 CRUD, 좋아요, 페이지네이션 같은 요구사항과 API를 주고, 팀이 실제로 쓰는 스택(TanStack Query, Context API, 사내 디자인 시스템, ESLint·Prettier 규칙)으로 직접 구현하게 했습니다. 결과물은 코드 리뷰로 피드백해, 합류 초기에 팀의 구조와 컨벤션을 익히도록 했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li>앱 개발 경험이 없던 웹 개발자 4명으로 <strong>iOS·Android 앱을 하나의 코드로 개발</strong>했습니다.</li>
    <li>정식 출시 전, <strong>마이다스그룹 공채 2회의 신규 입사자 온보딩 프로젝트에 도입</strong>되어 약 50명의 신규 입사자가 사용했습니다.</li>
    <li>CodePush로 JS 영역의 수정을 <strong>스토어 심사 없이 당일 배포</strong>할 수 있게 되어, 운영 중에도 빠르게 대응할 수 있었습니다.</li>
    <li>디자인 시스템과 온보딩 과제로 <strong>여러 명이 같은 구조와 컨벤션으로 개발</strong>하는 기반을 만들었습니다.</li>
    <li>이때 정리한 기술 검토 방식과 서버 상태 분리 구조는 다음 프로젝트인 역량 교육 플랫폼 설계의 출발점이 됐습니다.</li>
  </ul>
</div>

<div class="case-note">
  <p>1년 뒤 역량 교육 플랫폼에서는 반대로 웹뷰 기반의 하이브리드 구조를 택했습니다. 이번에는 웹과 앱을 모두 운영해야 했고, 스토어 배포 없이 화면을 고칠 수 있는 점이 더 중요했기 때문입니다. 같은 기준으로 비교해도 서비스의 조건이 바뀌면 답이 달라진다는 것을 두 번의 선택에서 배웠습니다.</p>
</div>
