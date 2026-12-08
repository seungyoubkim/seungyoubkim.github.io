---
title: "앱 개발자 없는 조직의 첫 앱: React Native를 선택한 이유와 효과"
summary: "사내에 앱 개발자가 없는 상황에서 웹 프론트엔드 개발자 2명이 회사의 첫 앱을 iOS·Android로 동시에 만들어야 했습니다. Flutter, Ionic, React Native를 비교해 React Native를 선택했고, React 역량 재사용, 네이티브 UI, CodePush 배포의 이점을 살려 사내 신규 입사자 온보딩 프로그램에 도입했습니다."
hook: "웹 프론트엔드 개발자 2명이 회사의 첫 iOS·Android 앱을 만들기까지"
tags: ["React Native", "CodePush", "기술 선정"]
project: old-newrrow
order: 1
rank: 3
short: "React Native 선정과 사내 도입"
highlight: "앱 개발자 없는 조직의 첫 앱"
project_label: "신규 입사자 온보딩 앱"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>입사 교육을 따로 운영하기 어려운 규모의 기업을 위해, 뇌과학 기반으로 설계한 <strong>역량 강화 미션을 반복 수행하며 습관을 형성하도록 돕는 신규 입사자 온보딩 앱</strong>을 만들게 됐습니다. 회사의 <strong>첫 앱 프로젝트</strong>였고, 그때까지 사내 제품은 모두 웹이라 <strong>사내에 앱 개발자가 없었습니다.</strong> 시작 당시 프론트엔드 개발자는 2명이었고, 짧은 기간 안에 iOS와 Android 앱을 함께 만들어야 했습니다.</p>
  <p>그래서 화면을 만들기 전에, 웹 개발자 조직이 앱을 만들고 운영하려면 어떤 기술이 맞는지부터 정해야 했습니다. 기준은 네 가지였습니다.</p>
  <ul class="simple-list">
    <li><strong>하나의 코드로 두 플랫폼:</strong> 적은 인원으로 iOS와 Android를 동시에 개발할 수 있어야 했습니다.</li>
    <li><strong>웹 개발자의 학습 비용:</strong> 일정이 짧아, 팀이 가진 JavaScript·React 역량을 최대한 그대로 쓸 수 있어야 했습니다.</li>
    <li><strong>앱다운 사용자 경험:</strong> 매일 쓰는 습관 형성 앱이라, 웹을 감싼 듯한 사용감은 제품 품질에 직접 영향을 준다고 봤습니다.</li>
    <li><strong>앱 운영 부담:</strong> 웹과 달리 앱은 수정할 때마다 스토어 심사를 거쳐야 해서, 앱 운영 경험이 없는 팀도 빠르게 대응할 방법이 필요했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 1. Flutter, Ionic, React Native 비교와 선정</h4>
  <p>크로스 플랫폼 기술인 Flutter, Ionic, React Native를 후보로 두었습니다. Flutter는 Dart라는 새 언어를 익혀야 해 짧은 일정에서 학습 비용이 크다고 보고 먼저 제외했고, 남은 두 기술을 비교했습니다. 가장 큰 차이는 렌더링 방식이었습니다. <strong>Ionic은 웹 화면을 웹뷰로 띄우는 방식</strong>이고, <strong>React Native는 JavaScript로 작성한 컴포넌트를 플랫폼의 네이티브 UI로 렌더링</strong>하는 방식입니다.</p>

  <table class="case-table">
    <tr><th>기준</th><th>Ionic (웹뷰)</th><th>React Native (네이티브 UI)</th></tr>
    <tr><td>호환성</td><td>웹 코드 그대로 웹·앱·데스크톱까지 사용 가능</td><td>iOS·Android 중심</td></tr>
    <tr><td>웹 개발자의 진입</td><td>웹 개발과 거의 같음</td><td>React 기반이라 차이가 크지 않음</td></tr>
    <tr class="pick"><td>사용자 경험</td><td>웹뷰 렌더링이라 스크롤·애니메이션 반응성에서 네이티브보다 불리</td><td>네이티브 UI 컴포넌트로 그려져 앱다운 경험</td></tr>
    <tr class="pick"><td>커뮤니티</td><td>상대적으로 작음</td><td>빠르게 성장, 자료와 라이브러리가 많음</td></tr>
  </table>

  <p>앱만 계획된 서비스라 호환성은 결정적이지 않았고, React 기반인 만큼 학습 비용도 크게 다르지 않다고 판단했습니다. 대신 <strong>개발자 경험보다 사용자 경험이 우선</strong>이라고 봤고, 앱 개발자가 없는 조직에서는 막혔을 때 참고할 자료와 검증된 라이브러리가 많은 것이 특히 중요했기 때문에 <strong>React Native</strong>를 선택했습니다. 검토 내용은 기술 검토 문서로 정리해 팀과 공유하고 결정했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 2. 웹 개발자 조직에 맞춘 React Native의 이점 활용</h4>
  <ul class="simple-list">
    <li><strong>React 역량과 JS 생태계 재사용:</strong> 컴포넌트와 훅 중심의 설계 방식, TypeScript, ESLint·Prettier 같은 도구를 웹과 똑같이 썼고, TanStack Query처럼 UI에 의존하지 않는 라이브러리도 그대로 활용했습니다. Fast Refresh로 저장 즉시 화면에 반영되는 개발 흐름도 웹과 비슷해, 앱 개발 경험 없이도 짧은 기간에 적응할 수 있었습니다.</li>
    <li><strong>네이티브 UI 렌더링:</strong> 코드는 JavaScript로 작성하지만 화면은 플랫폼의 네이티브 컴포넌트로 그려져, 스크롤과 제스처, 화면 전환에서 웹뷰보다 앱다운 사용감을 낼 수 있었습니다.</li>
    <li><strong>CodePush로 스토어 심사 없는 배포:</strong> JS 번들만 교체하는 OTA(Over-the-Air) 업데이트로, 네이티브 코드를 바꾸지 않는 수정은 스토어 심사 없이 배포했습니다. 앱 운영 경험이 없는 팀도 웹처럼 빠르게 대응할 수 있는 체계였습니다.</li>
    <li><strong>필요한 네이티브 기능 연동:</strong> 미션 인증을 위한 사진·영상 촬영과 업로드, 푸시 알림처럼 웹에는 없던 기능은 React Native 라이브러리를 활용해 연동하고, 권한 설정이나 푸시 인증 같은 플랫폼별 네이티브 설정은 직접 구성했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li>앱 개발자 없이 웹 프론트엔드 개발자 2명으로 시작해, <strong>iOS·Android 앱을 하나의 코드베이스로 개발</strong>했습니다.</li>
    <li>마이다스그룹 <strong>사내 신규 입사자 온보딩 프로그램에 도입</strong>되어, 총 100여 명이 온보딩 기간 동안 매일 사용했습니다.</li>
    <li>CodePush로 JS 영역의 수정을 <strong>스토어 심사 없이 실시간으로 배포</strong>해, 하루에도 여러 번 핫픽스를 반영하며 웹과 비슷한 속도로 대응했습니다.</li>
  </ul>
</div>
