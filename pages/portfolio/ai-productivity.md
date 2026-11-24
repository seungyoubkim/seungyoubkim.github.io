---
title: "AI 개발 방식 정착과 사내 기술 교육"
layout: Post
content-type: "static"
permalink: /portfolio/ai-productivity
custom_css: case
noindex: true
---

<a class="case-back" href="/portfolio">포트폴리오로 돌아가기</a>

<p class="case-lead">AI 코딩 도구를 개인이 각자 쓰는 수준에서, 팀과 회사가 같은 기준으로 쓰는 개발 방식으로 바꿨습니다. 뉴로우 팀에 먼저 적용하고, 사내 기술 핵심인재(TPI)로서 개발·비개발 직군 모두에게 교육했습니다.</p>

<dl class="case-meta">
  <dt>기간</dt><dd>팀 적용 2023.09 – 2025.10, TPI 활동 2024.01 – 2025.10</dd>
  <dt>역할</dt><dd>도입 연구와 설계, 팀 적용, 전사 교육과 가이드 배포</dd>
  <dt>도구</dt><dd>Claude Code, Cursor, Bolt, Figma MCP, Playwright MCP</dd>
</dl>

<div class="case-section">
  <h2 class="section-title">풀려던 문제</h2>
  <p>AI 도구를 쓰는 방식이 사람마다 달라 생성된 코드의 품질이 들쭉날쭉했습니다. 도메인 지식과 코드 컨벤션이 문서와 사람 머릿속에 흩어져 있어서, AI가 만든 코드가 팀의 구조나 디자인 시스템을 따르지 않는 일이 반복됐습니다. 도구를 막기보다 <strong>AI가 팀의 규칙을 알고 일하게 만드는 것</strong>이 답이라고 봤습니다.</p>
</div>

<div class="case-flow">
  <div class="step">
    <div class="when">디자인</div>
    <div class="name">Figma MCP</div>
    <div class="desc">피그마 디자인을 읽어 디자인 시스템 컴포넌트 기반 코드로 변환</div>
  </div>
  <div class="step">
    <div class="when">규칙</div>
    <div class="name">문서 중앙화 + Cursor Rules</div>
    <div class="desc">도메인 지식과 컨벤션을 저장소 안 문서로 모으고 AI 규칙과 연결</div>
  </div>
  <div class="step">
    <div class="when">검증</div>
    <div class="name">Playwright MCP</div>
    <div class="desc">테스트 시나리오를 바탕으로 E2E 테스트 구축</div>
  </div>
</div>

<div class="case-section">
  <h2 class="section-title">팀에 만든 것</h2>
  <ul class="simple-list">
    <li><strong>문서 중앙화:</strong> 흩어져 있던 도메인 지식과 코드 컨벤션을 저장소 안의 Markdown 문서로 모으고 Cursor Rules로 연결했습니다. 누가 AI에게 일을 맡겨도 팀의 구조를 따르는 코드가 나오게 했고, 사람에게도 문서를 찾기 쉬워졌습니다.</li>
    <li><strong>디자인에서 코드로:</strong> Figma MCP로 디자인 파일을 React 코드로 빠르게 옮기는 파이프라인을 만들어 화면 개발 시간을 줄였습니다.</li>
    <li><strong>검증 자동화:</strong> Playwright MCP를 활용해 테스트 시나리오 기반의 E2E 테스트를 만들었습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h2 class="section-title">TPI로 회사 전체에</h2>
  <p>TPI는 기술 전문성으로 조직 성과와 동료의 역량 향상을 이끌 인원을 뽑는 마이다스그룹의 사내 기술 리더 제도입니다. 실무 AI 개발 도입 초기부터 Claude Code, Cursor, Bolt 등을 실무에 적용하는 방법을 연구했고, 개발 직군뿐 아니라 비개발 직군까지 대상으로 교육했습니다.</p>
  <ul class="simple-list">
    <li>사내 B2B 제품군의 UI 일관성을 위한 공통 디자인 시스템 구축에 참여</li>
    <li>전사 개발·비개발 직군 대상 AI 도구 활용 교육 진행</li>
    <li>연구 내용을 정리해 전사에 발표하고, <strong>사내 AI 활용 가이드</strong>를 만들어 배포</li>
  </ul>
</div>

<div class="case-note">
  <p>AI 도구를 잘 쓰는 사람 한 명이 있는 것보다, 팀 전체가 같은 규칙으로 쓰는 것이 결과물의 품질을 훨씬 크게 바꿨습니다. 도구보다 규칙과 문서를 먼저 정리하는 것이 핵심이었습니다.</p>
</div>

<div class="case-next">
  <a href="/portfolio/state-management">상태 관리 구조의 변화</a>
  <a href="/portfolio/newrrow">뉴로우: 웹·앱 하이브리드 구조와 AI 롤플레잉</a>
</div>
