---
title: "뉴로우: 웹·앱 하이브리드 구조와 AI 롤플레잉"
layout: Post
content-type: "static"
permalink: /portfolio/newrrow
custom_css: case
noindex: true
---

<a class="case-back" href="/portfolio">포트폴리오로 돌아가기</a>

<p class="case-lead">구성원 역량 강화를 위한 B2B 코칭 서비스를 웹과 앱으로 새로 만들었습니다. 하나의 화면 코드로 웹과 앱을 함께 운영하는 구조를 설계하고, AI와 실시간으로 대화하며 소통을 연습하는 훈련 기능을 만들었습니다.</p>

<dl class="case-meta">
  <dt>기간</dt><dd>2023.09 – 2025.10</dd>
  <dt>역할</dt><dd>FE 파트 리드(8명), 초기 아키텍처 설계, 핵심 기능 개발</dd>
  <dt>기술</dt><dd>React, React Native, TypeScript, TanStack Query, Zustand, Vite, WebRTC, Sentry, Playwright</dd>
</dl>

<div class="case-images">
  <img src="/assets/img/portfolio/newrrow-communication-training.jpg" alt="AI 롤플레잉 소통 훈련 화면">
  <img src="/assets/img/portfolio/newrrow-retrospect.jpg" alt="AI 채팅형 회고 화면">
</div>

<div class="case-section">
  <h2 class="section-title">하나의 화면 코드로 웹과 앱을</h2>
  <p>기능 대부분이 웹과 앱에서 똑같이 동작해야 하는 서비스였습니다. 화면을 두 벌 만들면 개발 인력이 나뉘고, 기능이 추가될 때마다 웹과 앱이 어긋날 위험이 컸습니다. 앱 스토어 심사를 거쳐야 하는 배포 리스크도 줄이고 싶었습니다.</p>
  <p>그래서 웹은 React로 만들고, 모바일은 <strong>React Native 셸 앱이 같은 웹을 웹뷰로 띄우는 하이브리드 구조</strong>를 택했습니다. 화면 수정은 웹 배포만으로 앱에 반영되고, 카메라·마이크 권한이나 푸시처럼 네이티브가 꼭 필요한 기능만 셸 앱이 맡습니다.</p>

  <div class="case-diagram">
    <div class="row">
      <div class="box"><b>웹 (React, Vite)</b><span>모든 화면과 기능</span></div>
      <div class="box"><b>셸 앱 (React Native)</b><span>웹뷰로 웹을 띄우고, 권한·푸시 등 네이티브 기능 담당</span></div>
    </div>
    <div class="row">
      <div class="box"><b>공통 패키지</b><span>디자인 시스템, API 모델, 유틸. 모노레포로 웹과 셸 앱이 함께 사용</span></div>
    </div>
  </div>

  <p>웹, 셸 앱, 공통 모듈은 <strong>모노레포</strong>로 묶었습니다. 저장소가 나뉘어 있으면 API 모델이나 웹과 앱 사이의 메시지 형식 같은 약속이 쉽게 어긋납니다. 한 저장소에서 같은 정의를 함께 쓰게 해 한 번의 수정이 웹과 앱에 같이 반영되도록 했습니다.</p>
</div>

<div class="case-section">
  <h2 class="section-title">AI 롤플레잉 소통 훈련</h2>
  <p>팀원 면담, 협업 상황 같은 시나리오에 맞춰 AI 인물과 실시간 음성으로 대화하며 소통을 연습하는 기능입니다. <strong>WebRTC</strong>로 웹캠과 마이크 기반의 실시간 통화 환경을 만들고, 훈련이 끝나면 대화 내용을 바탕으로 피드백 리포트를 보여줍니다.</p>
  <ul class="simple-list">
    <li>준비, 실전 훈련, 리뷰, 정리로 이어지는 단계형 흐름을 설계했습니다.</li>
    <li>웹뷰 안에서도 카메라·마이크 권한이 자연스럽게 이어지도록 셸 앱의 권한 처리와 연결했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h2 class="section-title">상태 관리와 운영 품질</h2>
  <ul class="simple-list">
    <li>Context 기반 전역 상태의 리렌더링 문제를 Zustand 셀렉터 구독으로 재설계했습니다. 과정은 <a href="/portfolio/state-management">상태 관리 구조의 변화</a>에 정리했습니다.</li>
    <li><strong>Sentry</strong>로 운영 환경의 에러를 수집하고 추적하는 모니터링 체계를 만들었습니다.</li>
    <li><strong>Playwright MCP</strong>를 활용해 테스트 시나리오를 바탕으로 한 E2E 테스트를 구축했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h2 class="section-title">파트 리드로서</h2>
  <p>8명 규모 FE 파트의 업무를 나누고 기술 의사결정을 맡았으며, 코드 리뷰를 팀의 기본 흐름으로 정착시켰습니다. AI 도구를 팀의 개발 방식에 녹인 과정은 <a href="/portfolio/ai-productivity">AI 개발 방식 정착과 사내 기술 교육</a>에 정리했습니다.</p>
</div>

<div class="case-next">
  <a href="/portfolio/old-newrrow">(구)뉴로우: 앱 기술 선정과 0에서 1까지</a>
  <a href="/portfolio/state-management">상태 관리 구조의 변화</a>
  <a href="/portfolio/ai-productivity">AI 개발 방식 정착과 사내 기술 교육</a>
</div>
