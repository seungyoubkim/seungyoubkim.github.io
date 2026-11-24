---
title: "(구)뉴로우: 앱 기술 선정과 0에서 1까지"
layout: Post
content-type: "static"
permalink: /portfolio/old-newrrow
custom_css: case
noindex: true
---

<a class="case-back" href="/portfolio">포트폴리오로 돌아가기</a>

<p class="case-lead">웹 프론트엔드 개발자들이 짧은 기간 안에 iOS와 Android 앱을 함께 만들어야 하는 상황이었습니다. 어떤 기술로 만들지 정하는 것부터 출시 후 빠르게 고칠 수 있는 배포 체계, 새로 온 팀원의 온보딩까지 맡았습니다.</p>

<dl class="case-meta">
  <dt>기간</dt><dd>2022.08 – 2023.08</dd>
  <dt>역할</dt><dd>FE 파트 리드, 기술 선정과 앱 설계, 핵심 기능 대부분 구현</dd>
  <dt>기술</dt><dd>React Native, TypeScript, TanStack Query, styled-components, CodePush, Nest.js</dd>
</dl>

<div class="case-images phones">
  <img src="/assets/img/portfolio/old-newrrow-1.png" alt="미션 목록 화면">
  <img src="/assets/img/portfolio/old-newrrow-2.png" alt="미션 상세 화면">
  <img src="/assets/img/portfolio/old-newrrow-3.png" alt="미션 인증 화면">
</div>

<div class="case-section">
  <h2 class="section-title">기술 선정: 왜 React Native였나</h2>
  <p>팀은 모두 JavaScript와 React에 익숙한 웹 프론트엔드 개발자였고, 두 플랫폼을 짧은 기간에 함께 만들어야 했습니다. 그래서 하나의 코드로 iOS와 Android를 만드는 크로스 플랫폼 기술을 전제로 React Native, Ionic, Flutter를 검토했습니다. Flutter는 Dart라는 새 언어를 익혀야 해서 일정상 먼저 제외했고, 남은 두 기술을 비교했습니다.</p>

  <table class="case-table">
    <tr><th>기준</th><th>Ionic (웹뷰)</th><th>React Native (네이티브 UI)</th></tr>
    <tr><td>호환성</td><td>웹 코드 그대로 웹·앱·데스크톱까지 사용 가능</td><td>iOS·Android 중심</td></tr>
    <tr><td>웹 개발자의 진입</td><td>웹 개발과 거의 같음</td><td>React 기반이라 차이가 크지 않음</td></tr>
    <tr class="pick"><td>사용자 경험</td><td>웹뷰의 한계로 성능과 반응성이 떨어짐</td><td>네이티브 UI 컴포넌트로 그려져 앱다운 경험</td></tr>
    <tr class="pick"><td>커뮤니티</td><td>상대적으로 작음</td><td>빠르게 성장, 자료와 라이브러리가 많음</td></tr>
  </table>

  <p>앱만 계획된 서비스라 호환성은 결정적이지 않았고, React 기반인 만큼 학습 부담도 크게 다르지 않다고 봤습니다. 대신 <strong>개발자의 편의보다 사용자 경험이 먼저</strong>라고 판단했고, 무엇보다 커뮤니티가 큰 기술일수록 오래 유지되고 문제를 만났을 때 해결 방법을 찾기 쉽다는 점을 가장 중요하게 봤습니다. 그래서 React Native를 선택했습니다.</p>
</div>

<div class="case-section">
  <h2 class="section-title">빠르게 만들고, 빠르게 고칠 수 있게</h2>
  <ul class="simple-list">
    <li><strong>디자인 시스템 우선 구축:</strong> 화면을 만들기 전에 공통 컴포넌트부터 정리해, 여러 명이 동시에 화면을 만들어도 같은 결과가 나오게 했습니다.</li>
    <li><strong>CodePush 배포 체계:</strong> 스토어 심사를 기다리지 않고 JS 영역의 핫픽스를 당일 배포할 수 있는 체계를 만들었습니다.</li>
    <li><strong>네이티브 기능 연동:</strong> 미션 인증을 위한 사진·영상 촬영과 업로드, 푸시 알림을 연동했습니다.</li>
    <li><strong>서버 상태 분리:</strong> TanStack Query로 서버 상태를 맡기고, 남은 전역 상태는 Context API로 관리했습니다. 이후 이어진 변화는 <a href="/portfolio/state-management">상태 관리 구조의 변화</a>에 정리했습니다.</li>
    <li><strong>백엔드까지 직접:</strong> 간단한 API는 Nest.js로 직접 만들고, 프론트엔드와 백엔드가 데이터 모델을 공유하는 구조를 만들어 개발 병목과 타입 불일치를 줄였습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h2 class="section-title">팀을 위한 온보딩</h2>
  <p>새로 합류하는 FE 개발자를 위해 온보딩 과제를 만들었습니다. 회원가입·로그인과 토큰 갱신, 게시글과 댓글의 CRUD, 좋아요, 페이지네이션 같은 요구사항과 API를 제공하고, 팀에서 실제로 쓰는 기술 스택(TanStack Query, Context API, 사내 디자인 시스템, ESLint·Prettier 규칙)으로 직접 구현해 보게 했습니다. 결과물은 코드 리뷰로 피드백해, 합류 초기에 팀의 구조와 컨벤션을 자연스럽게 익히도록 했습니다.</p>
</div>

<div class="case-note">
  <p>1년 뒤 뉴로우에서는 반대로 웹뷰 기반의 하이브리드 구조를 택했습니다. 이번에는 웹과 앱을 모두 운영해야 했고, 스토어 배포 없이 화면을 고칠 수 있는 점이 더 중요했기 때문입니다. 같은 기준표라도 서비스의 조건이 바뀌면 답이 달라진다는 것을 이 두 번의 선택에서 배웠습니다. 뉴로우의 구조는 <a href="/portfolio/newrrow">웹·앱 하이브리드 구조와 AI 롤플레잉</a>에 정리했습니다.</p>
</div>

<div class="case-next">
  <a href="/portfolio/newrrow">뉴로우: 웹·앱 하이브리드 구조와 AI 롤플레잉</a>
  <a href="/portfolio/state-management">상태 관리 구조의 변화</a>
</div>
