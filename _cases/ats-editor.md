---
title: "ATS 리치 텍스트 에디터: 작성한 그대로 다른 제품에서도 보이게"
summary: "채용담당자가 ATS에서 작성한 포지션 기술서가 사내 타 팀의 채용 플랫폼 잡다에서, 모바일까지 작성한 모습 그대로 보여야 했습니다. 저장 형식부터 다시 따져 JSON 기반 에디터를 Slate로 만들고, 다른 제품에서 설치해 쓸 수 있는 별도 패키지로 분리했습니다."
project: ats
order: 1
rank: 4
short: "리치 텍스트 에디터 패키지"
highlight: "두 제품이 쓰는 하나의 에디터"
project_label: "기업용 채용 관리 솔루션"
---

<div class="case-section">
  <h4 class="case-h">문제 정의</h4>
  <p>ATS에서 채용 포지션을 만들 때 채용담당자가 직무 기술서를 작성합니다. 담당자들은 제목, 목록, 강조, 링크를 자유롭게 써서 기술서를 꾸밀 수 있는 <strong>리치 텍스트 에디터</strong>가 필요했습니다.</p>
  <p>어려운 점은 이 기술서가 ATS 안에서만 쓰이지 않는다는 것이었습니다. 작성한 기술서는 <strong>사내 타 팀이 운영하는 채용 플랫폼 잡다</strong>에 그대로 노출돼야 했고, <strong>모바일에서도 깨지지 않고 같은 모습으로 보여야</strong> 했습니다.</p>
  <ul class="simple-list">
    <li><strong>작성한 모습 그대로:</strong> ATS에서 보이는 것과 잡다에서 보이는 것이 달라지면 안 됐습니다.</li>
    <li><strong>다른 팀, 다른 제품:</strong> 잡다는 같은 회사 안이어도 코드베이스와 배포 주기가 다른 제품이라, 렌더링 방식을 팀 간에 맞출 방법이 필요했습니다.</li>
    <li><strong>PC와 모바일 모두:</strong> 같은 내용이 화면 크기에 맞게 보여야 했고, 작성자도 모바일에서 어떻게 보일지 알 수 있어야 했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 1. 화면이 아니라 저장 형식부터 정하기</h4>
  <p>에디터들을 조사해 보니 가장 큰 차이는 UI가 아니라 <strong>작성한 내용을 어떤 형식으로 저장하느냐</strong>였습니다. 여러 제품에서 같은 결과를 보여주려면, 저장된 데이터를 어디서든 같은 방식으로 해석할 수 있어야 한다고 봤습니다.</p>

  <table class="case-table">
    <tr><th>기준</th><th>HTML로 저장 (스마트에디터류)</th><th>JSON 문서 구조로 저장 (노션·미디엄류)</th></tr>
    <tr><td>다른 제품에서 쓰기</td><td>HTML 문자열을 그대로 넣어야 해 노출 측 스타일과 충돌하기 쉬움</td><td>블록 단위 데이터라 각 제품이 원하는 마크업과 스타일로 렌더링 가능</td></tr>
    <tr><td>UI 자유도</td><td>에디터 UI가 대부분 고정</td><td>툴바, 블록 종류, 마크업을 직접 정의 가능</td></tr>
    <tr><td>보안</td><td>저장된 HTML을 그대로 렌더링해야 해 위험 요소 관리 필요</td><td>HTML을 직접 저장하지 않아 상대적으로 안전</td></tr>
    <tr><td>용량</td><td>마크업이 함께 저장돼 무거움</td><td>내용과 속성만 저장해 가벼움</td></tr>
  </table>

  <p>HTML을 직접 고칠 수 없다는 제약은 있었지만, 여러 플랫폼에 같은 결과를 보여줘야 하는 이 문제에는 <strong>JSON 기반 문서 구조</strong>가 맞다고 판단했습니다. 그중 자유도가 가장 높고 참고할 예제가 많은 <strong>Slate</strong>를 선택했습니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 2. 데이터와 렌더링을 직접 설계</h4>
  <p>기술서는 블록(Element)과 텍스트(Leaf)로 이루어진 JSON으로 저장되고, 각 블록과 텍스트를 어떤 마크업으로 그릴지는 직접 만든 렌더러가 정합니다.</p>

  <div class="case-diagram">
    <div class="cap">기술서가 화면에 그려지는 과정</div>
    <div class="row">
      <div class="box"><b>JSON 문서</b><span>블록 종류(제목, 소제목, 목록, 문단)와 텍스트 속성(굵게, 강조, 밑줄, 링크)</span></div>
      <div class="box"><b>Element · Leaf 렌더러</b><span>블록과 텍스트를 어떤 마크업과 클래스로 그릴지 정의</span></div>
      <div class="box"><b>화면</b><span>ATS 작성 화면, 잡다 기술서 화면</span></div>
    </div>
  </div>

  <ul class="simple-list">
    <li><strong>툴바:</strong> 텍스트 유형 변경, 굵게, 밑줄, 번호·글머리 목록, 강조, 하이퍼링크 버튼과 드래그한 위치에 뜨는 플로팅 툴바를 만들었습니다.</li>
    <li><strong>마크업과 스타일 통제:</strong> 렌더러를 직접 정의했기 때문에 어떤 제품에서 그려도 같은 마크업과 클래스 구조가 나오도록 맞출 수 있었습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 3. 다른 제품에서 설치해 쓰는 별도 패키지</h4>
  <p>에디터를 ATS 프로젝트 안에 두면 잡다는 같은 렌더링을 따로 구현해야 하고, 시간이 지나면 두 제품의 결과가 조금씩 어긋날 수밖에 없습니다. 그래서 에디터를 처음부터 <strong>다른 제품에서도 쓸 수 있는 별도 패키지</strong>로 분리해 배포했습니다. ATS와 잡다가 같은 패키지를 의존성으로 설치해 쓰기 때문에, 렌더링 방식이 하나로 유지되고 수정도 한 곳에서만 하면 됩니다.</p>
</div>

<div class="case-section">
  <h4 class="case-h">해결 전략 4. 모바일까지 같은 결과로</h4>
  <ul class="simple-list">
    <li>에디터 패키지 안에 <strong>모바일용 스타일</strong>을 함께 넣어, 잡다 모바일 화면에서도 별도 작업 없이 같은 기술서가 보이게 했습니다.</li>
    <li>작성 화면에 <strong>모바일 미리보기</strong>를 넣어, 채용담당자가 작성하면서 구직자의 모바일 화면에서 어떻게 보일지 바로 확인할 수 있게 했습니다.</li>
  </ul>
</div>

<div class="case-section">
  <h4 class="case-h">성과</h4>
  <ul class="simple-list">
    <li>채용담당자가 ATS에서 작성한 기술서가 <strong>잡다의 PC와 모바일 화면에 작성한 모습 그대로</strong> 노출되도록 만들었습니다.</li>
    <li>에디터를 별도 패키지로 분리해, <strong>사내 다른 팀의 제품이 의존성 설치만으로</strong> 같은 렌더링을 쓸 수 있게 했습니다.</li>
    <li>HTML 대신 JSON 문서 구조로 저장해, 렌더링 방식을 각 제품이 통제할 수 있고 HTML을 그대로 넣는 데서 오는 위험도 줄였습니다.</li>
  </ul>
</div>

<div class="case-note">
  <p>에디터를 고를 때 기능 목록보다 데이터가 어디서 어떻게 쓰일지를 먼저 봤던 것이 핵심이었습니다. 화면은 나중에 얼마든지 바꿀 수 있지만, 저장 형식은 한번 정하면 쌓인 데이터와 함께 오래 남습니다.</p>
</div>
