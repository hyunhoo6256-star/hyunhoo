<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>차곡차곡 일지</title>
<style>
:root{--accent:#61745a;--accent-dark:#40563d;--accent-soft:#e8eee5;--paper:#fffefa;--bg:#f5f6f0;--ink:#263129;--muted:#768078;--line:#e4e9e1;--shadow:0 12px 36px rgba(48,67,49,.06)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,BlinkMacSystemFont,"Malgun Gothic",sans-serif;line-height:1.55}button,input,textarea,select{font:inherit}button{cursor:pointer}button:focus-visible,input:focus-visible,textarea:focus-visible,select:focus-visible{outline:3px solid #c8a15d;outline-offset:2px}.shell{max-width:1200px;margin:auto;padding:0 24px 60px}.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;padding:26px 0 24px}.brand{display:flex;align-items:center;gap:11px}.brand-mark{width:42px;height:42px;display:grid;place-items:center;border-radius:14px;background:var(--accent);color:white;font-size:22px}.brand strong{display:block;font-size:18px;letter-spacing:-.04em}.brand small{display:block;color:var(--muted);font-size:11px;letter-spacing:.1em}.topbar-actions{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.admin-toggle,.quiet-btn{border:1px solid var(--line);background:var(--paper);color:var(--ink);border-radius:10px;padding:9px 14px;font-weight:650}.admin-toggle:hover,.quiet-btn:hover{border-color:var(--accent)}.hero{display:flex;justify-content:space-between;align-items:end;gap:20px;margin:17px 0 25px}.eyebrow{color:var(--accent);font-size:12px;font-weight:800;letter-spacing:.14em}.hero h1{font-size:clamp(27px,4vw,39px);line-height:1.25;letter-spacing:-.06em;margin:9px 0}.hero p{color:var(--muted);margin:0;font-size:14px}.today-chip{white-space:nowrap;background:var(--paper);border:1px solid var(--line);border-radius:30px;padding:9px 15px;color:var(--accent-dark);font-size:13px;font-weight:700}.notice{background:#f8f2e7;border:1px solid #efe4d1;color:#79644a;border-radius:12px;padding:11px 15px;font-size:12px;margin-bottom:18px}.layout{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:20px;align-items:start}.main-col,.side-col{display:grid;gap:20px}.card{background:var(--paper);border:1px solid var(--line);border-radius:19px;box-shadow:var(--shadow)}.card-inner{padding:24px}.section-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:18px}.section-head h2,.section-head h3{margin:0;font-size:17px;letter-spacing:-.04em}.section-head p{margin:3px 0 0;color:var(--muted);font-size:12px}.tag{font-size:11px;font-weight:700;color:var(--accent);background:var(--accent-soft);border-radius:20px;padding:5px 9px}.schedule-card{padding:20px 24px;display:flex;gap:22px;align-items:flex-start}.schedule-icon{flex:none;width:42px;height:42px;border-radius:13px;background:var(--accent-soft);display:grid;place-items:center;color:var(--accent);font-size:19px}.schedule-content{min-width:0;flex:1}.schedule-content .section-head{margin-bottom:8px}.schedule-list{display:flex;flex-wrap:wrap;gap:8px}.schedule-item{background:var(--bg);border-radius:9px;padding:7px 10px;font-size:13px;overflow-wrap:anywhere}.schedule-item b{color:var(--accent-dark);margin-right:7px}.empty{color:var(--muted);font-size:13px;margin:0}.tabs{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;background:var(--bg);padding:5px;border-radius:13px;margin-bottom:24px}.tab{border:0;background:transparent;color:var(--muted);border-radius:10px;padding:11px 6px;font-weight:750}.tab[aria-selected="true"]{background:var(--paper);color:var(--accent-dark);box-shadow:0 2px 8px rgba(35,50,35,.08)}.tab span{margin-right:5px}.form-heading{display:flex;align-items:center;gap:12px;margin-bottom:20px}.form-icon{width:44px;height:44px;display:grid;place-items:center;background:var(--accent-soft);border-radius:14px;font-size:21px}.form-heading h2{font-size:19px;letter-spacing:-.04em;margin:0}.form-heading p{font-size:12px;color:var(--muted);margin:2px 0 0}.fields{display:grid;grid-template-columns:1fr 1fr;gap:17px}.field{display:flex;flex-direction:column;gap:7px;min-width:0}.field.full{grid-column:1/-1}.field label,.field-label{font-size:13px;font-weight:750}.field input,.field select,.field textarea,.admin-form input,.admin-form select{width:100%;border:1px solid var(--line);border-radius:10px;background:#fff;color:var(--ink);padding:11px 12px}.field textarea{resize:vertical;min-height:95px}.field textarea.tall{min-height:130px}.field input::placeholder,.field textarea::placeholder,.admin-form input::placeholder{color:#a6aea7}.submit-row{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:20px}.submit-row small{font-size:12px;color:var(--muted)}.primary{border:0;border-radius:10px;padding:11px 19px;background:var(--accent);color:#fff;font-weight:750}.primary:hover{background:var(--accent-dark)}.status{font-size:13px;color:var(--accent-dark);min-height:1.5em;margin:12px 0 0}.calendar-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}.calendar-top strong{font-size:15px}.calendar-nav{display:flex;gap:5px}.icon-btn{width:31px;height:31px;border:1px solid var(--line);background:var(--paper);border-radius:9px;color:var(--ink);font-size:18px;line-height:1}.calendar-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:3px;text-align:center}.weekday{font-size:11px;color:var(--muted);padding:5px 0}.day{border:0;background:transparent;border-radius:9px;min-height:35px;color:var(--ink);font-size:12px;position:relative}.day:hover{background:var(--accent-soft)}.day.selected{background:var(--accent);color:#fff;font-weight:800}.day.has-event:after{content:"";position:absolute;width:4px;height:4px;border-radius:50%;background:#c69258;bottom:3px;left:calc(50% - 2px)}.day.selected:after{background:#fff}.calendar-note{border-top:1px solid var(--line);margin-top:15px;padding-top:14px}.calendar-note strong{font-size:12px}.calendar-note p{font-size:12px;color:var(--muted);margin:5px 0 0;overflow-wrap:anywhere}.tip{padding:20px 22px;background:var(--accent-soft);border:0;color:var(--accent-dark)}.tip strong{font-size:13px}.tip p{font-size:12px;line-height:1.8;margin:7px 0 0;opacity:.85}.entry-list{display:grid;gap:10px}.entry{border:1px solid var(--line);border-radius:12px;padding:15px}.entry summary{cursor:pointer;list-style:none;display:flex;justify-content:space-between;gap:10px;align-items:center}.entry summary::-webkit-details-marker{display:none}.entry-title{font-size:14px;font-weight:750;overflow-wrap:anywhere}.entry-meta{color:var(--muted);font-size:12px;margin-top:3px}.entry-arrow{color:var(--accent);font-size:18px}.entry-body{border-top:1px solid var(--line);margin-top:12px;padding-top:12px}.entry-body div+div{margin-top:12px}.entry-body strong{font-size:12px;color:var(--accent-dark)}.entry-body p{white-space:pre-wrap;overflow-wrap:anywhere;margin:3px 0 0;font-size:13px}.admin-panel{margin-bottom:20px;padding:22px 24px}.admin-panel[hidden],.admin-content[hidden],.journal-form[hidden],.login-form[hidden]{display:none}.admin-form{display:flex;flex-wrap:wrap;gap:9px;align-items:end}.admin-form .field{flex:1 1 150px}.admin-form label{font-size:12px;font-weight:700}.admin-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}.danger{color:#a5483f}.admin-help{font-size:12px;color:var(--muted);margin:10px 0 0}.admin-divider{border:0;border-top:1px solid var(--line);margin:18px 0}.theme-label{font-size:13px;font-weight:700;margin-right:7px}.theme-button{border:1px solid var(--line);border-radius:20px;background:var(--paper);padding:7px 12px;color:var(--ink);font-size:12px}.theme-button[aria-pressed="true"]{border-color:var(--accent);background:var(--accent-soft);font-weight:750}.user-heading{font-size:14px;margin:0 0 12px}.admin-form .color-field{flex:0 0 95px}.admin-form input[type=color],.user-row input[type=color]{height:44px;padding:4px;cursor:pointer}.user-list,.device-list{display:grid;gap:8px;margin-top:14px}.user-row,.device-row{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:10px;padding:10px 12px;flex-wrap:wrap}.user-name{font-size:13px;font-weight:700;overflow-wrap:anywhere;flex:1;min-width:90px}.user-row label{font-size:12px;color:var(--muted)}.user-row input[type=color]{width:48px;border:1px solid var(--line);border-radius:8px;background:#fff}.user-row .quiet-btn{font-size:12px;padding:7px 10px}.device-info{flex:1;min-width:200px}.device-title{font-size:13px;font-weight:700}.device-meta{font-size:12px;color:var(--muted);margin-top:2px;overflow-wrap:anywhere}.writer-select{margin-bottom:20px;padding:13px;background:var(--bg);border-radius:12px}.writer-select select{max-width:320px}.writer-hint{font-size:12px;color:var(--muted);margin:0}.user-dot{display:inline-block;width:10px;height:10px;border-radius:50%;vertical-align:middle;margin-right:5px;border:1px solid rgba(0,0,0,.18)}.footer{color:var(--muted);font-size:12px;text-align:center;margin-top:28px}@media(max-width:800px){.layout{grid-template-columns:1fr}.side-col{grid-row:1;grid-template-columns:1fr 1fr}.tip{align-self:stretch}.hero{margin-top:10px}}@media(max-width:540px){.shell{padding:0 15px 35px}.topbar{padding:18px 0}.hero{align-items:start;flex-direction:column;gap:12px}.side-col{grid-template-columns:1fr}.tip{display:none}.card-inner{padding:19px}.schedule-card{padding:18px;gap:12px}.fields{grid-template-columns:1fr}.field.full{grid-column:auto}.submit-row{align-items:flex-start;flex-direction:column}.submit-row .primary{width:100%}.admin-panel{padding:19px}.today-chip{font-size:12px}}
</style>
</head>
<body>
<div class="shell">
<header class="topbar">
  <div class="brand"><div class="brand-mark" aria-hidden="true">✳</div><div><strong>차곡차곡</strong><small>MY DAILY JOURNAL</small></div></div>
  <div class="topbar-actions">
    <button class="quiet-btn" id="cloudSyncBtn" type="button">☁ 클라우드 동기화</button>
    <button class="admin-toggle" id="adminToggle" type="button" aria-expanded="false" aria-controls="adminPanel">⚙ 관리자</button>
  </div>
</header>
<section class="hero"><div><span class="eyebrow">A LITTLE EVERY DAY</span><h1>오늘의 나를 기록해요.</h1><p>작은 하루가 모여 멋진 나의 이야기가 됩니다.</p></div><div class="today-chip" id="todayLabel"></div></section>
<div class="notice" id="storageNotice">안내 · GitHub Pages 등 정적 호스팅에서도 브라우저 저장소(localStorage)에 자동 저장되며, HTTPS 클라우드 URL을 설정하면 원격 동기화할 수 있습니다.</div>

<section class="card admin-panel" id="adminPanel" hidden aria-labelledby="adminTitle">
  <div class="section-head"><div><h2 id="adminTitle">관리자 설정</h2><p>사용자, 일정, 화면, 클라우드 연동 및 접속 기기를 관리할 수 있어요.</p></div><span class="tag">관리자</span></div>
  <form id="loginForm" class="admin-form login-form">
    <div class="field"><label for="password">관리자 비밀번호</label><input id="password" type="password" autocomplete="off" placeholder="비밀번호 입력" required></div>
    <button class="primary" type="submit">확인</button>
  </form>
  <div class="admin-content" id="adminContent" hidden>
    <h3 class="user-heading">사용자 관리</h3>
    <form class="admin-form" id="userForm">
      <div class="field"><label for="userName">새 사용자 이름</label><input id="userName" maxlength="30" placeholder="이름을 입력해 주세요" required></div>
      <div class="field color-field"><label for="userColor">사용자 색상</label><input id="userColor" type="color" value="#61745a"></div>
      <button class="primary" type="submit">사용자 추가</button>
    </form>
    <div class="user-list" id="userList"></div>
    <p class="admin-help">색상을 눌러 변경할 수 있어요. 사용자를 삭제해도 작성한 일지는 남으며, 삭제된 사용자로 표시됩니다.</p>

    <hr class="admin-divider">
    <h3 class="user-heading">일정 관리</h3>
    <form class="admin-form" id="scheduleForm">
      <div class="field"><label for="scheduleDate">일정 날짜</label><input id="scheduleDate" type="date" required></div>
      <div class="field" style="flex-grow:2"><label for="scheduleText">일정 내용</label><input id="scheduleText" maxlength="100" placeholder="예: 도서관에 가기" required></div>
      <button class="primary" type="submit">일정 저장</button>
    </form>
    <p class="admin-help">같은 날짜에 다시 저장하면 해당 날짜의 일정이 바뀝니다.</p>
    <div class="admin-actions">
      <button class="quiet-btn" type="button" id="clearSchedule">선택 날짜 일정 삭제</button>
      <button class="quiet-btn danger" type="button" id="resetSchedules">일정 전체 초기화</button>
    </div>

    <hr class="admin-divider">
    <h3 class="user-heading">클라우드 서버 연동</h3>
    <form class="admin-form" id="cloudForm">
      <div class="field" style="flex-grow:2"><label for="cloudUrl">클라우드 서버 엔드포인트 URL (HTTPS 권장)</label><input id="cloudUrl" type="url" placeholder="https://example.com/api/journal"></div>
      <div class="field"><label for="cloudKey">동기화 키 (방/그룹 코드)</label><input id="cloudKey" maxlength="60" placeholder="예: github-journal"></div>
      <button class="primary" type="submit">연동 설정 저장</button>
    </form>
    <div class="admin-actions">
      <button class="quiet-btn" type="button" id="pushCloud">클라우드에 업로드</button>
      <button class="quiet-btn" type="button" id="pullCloud">클라우드에서 불러오기</button>
      <button class="quiet-btn" type="button" id="exportJson">백업 JSON 복사</button>
      <button class="quiet-btn" type="button" id="downloadJson">JSON 파일 내려받기</button>
    </div>
    <p class="admin-help" id="cloudStatusText">GitHub Pages 배포 시 HTTPS 엔드포인트를 연결해야 브라우저 혼합 콘텐츠 차단을 피할 수 있습니다.</p>

    <hr class="admin-divider">
    <h3 class="user-heading">연동 / 접속 기기 확인</h3>
    <p class="admin-help">이 브라우저 및 동기화 데이터에 기록된 기기 정보입니다. (기기 유형, OS, 브라우저, 화면 크기, 접속 시각, User-Agent)</p>
    <div class="device-list" id="deviceList"></div>
    <div class="admin-actions">
      <button class="quiet-btn" type="button" id="recordCurrentDevice">현재 기기 다시 기록</button>
      <button class="quiet-btn danger" type="button" id="clearDevices">접속 기기 기록 지우기</button>
    </div>

    <hr class="admin-divider">
    <div class="admin-actions" style="align-items:center">
      <span class="theme-label">화면 색상</span>
      <button type="button" class="theme-button" data-theme="green" aria-pressed="true">숲</button>
      <button type="button" class="theme-button" data-theme="blue" aria-pressed="false">하늘</button>
      <button type="button" class="theme-button" data-theme="rose" aria-pressed="false">살구</button>
    </div>
    <div class="admin-actions">
      <button type="button" class="quiet-btn" id="undoButton">되돌리기</button>
      <button type="button" class="quiet-btn danger" id="resetAll">전체 초기화</button>
      <button type="button" class="quiet-btn" id="logout">관리자 나가기</button>
    </div>
    <p class="admin-help">되돌리기는 마지막 변경 한 가지에 적용됩니다. 전체 초기화는 사용자, 일지, 일정, 화면 색상을 초기 상태로 되돌립니다.</p>
  </div>
  <p class="status" id="adminStatus" role="status" aria-live="polite"></p>
  <p class="admin-help">비밀번호 확인은 클라이언트 화면 시연용이므로 공개 GitHub 저장소 사용 시 비밀번호 로직을 별도로 관리하세요.</p>
</section>

<div class="layout">
<main class="main-col">
<section class="card schedule-card" aria-labelledby="scheduleHeading"><div class="schedule-icon" aria-hidden="true">✧</div><div class="schedule-content"><div class="section-head"><div><h2 id="scheduleHeading">다가오는 일정</h2><p>오늘부터 예정된 일정을 확인해요.</p></div><span class="tag">SCHEDULE</span></div><div class="schedule-list" id="upcoming"></div></div></section>
<section class="card card-inner" aria-label="일지 작성"><div class="tabs" role="tablist" aria-label="일지 종류"><button class="tab" type="button" role="tab" id="tab-study" aria-selected="true" aria-controls="form-study" data-tab="study"><span aria-hidden="true">✎</span> 공부일지</button><button class="tab" type="button" role="tab" id="tab-exercise" aria-selected="false" aria-controls="form-exercise" data-tab="exercise" tabindex="-1"><span aria-hidden="true">♧</span> 운동</button><button class="tab" type="button" role="tab" id="tab-reading" aria-selected="false" aria-controls="form-reading" data-tab="reading" tabindex="-1"><span aria-hidden="true">▤</span> 독서</button></div>
<div class="writer-select field"><label for="writer">작성자</label><select id="writer" aria-describedby="writerHint"></select><p class="writer-hint" id="writerHint">일지를 작성할 사용자를 선택해 주세요.</p></div>
<form class="journal-form" id="form-study" role="tabpanel" aria-labelledby="tab-study"><div class="form-heading"><div class="form-icon" aria-hidden="true">✏️</div><div><h2>공부일지 쓰기</h2><p>오늘 배운 것들을 천천히 정리해 봐요.</p></div></div><div class="fields"><div class="field"><label for="study-date">날짜</label><input id="study-date" name="date" type="date" required></div><div class="field"><label for="subject">과목</label><select id="subject" name="subject" required><option value="">과목을 골라주세요</option><option>국어</option><option>수학</option><option>사회</option><option>과학</option><option>영어</option></select></div><div class="field full"><label for="study-summary">어떤 공부를 했나요?</label><input id="study-summary" name="summary" maxlength="150" placeholder="예: 수학 분수의 덧셈" required></div><div class="field full"><label for="study-detail">무엇을 배우고 무엇을 했나요?</label><textarea class="tall" id="study-detail" name="detail" placeholder="배운 내용과 공부한 과정을 자세히 적어주세요." required></textarea></div></div><div class="submit-row"><small>오늘의 배움도 차곡차곡 쌓이고 있어요.</small><button class="primary" type="submit">일지 제출하기 →</button></div></form>
<form class="journal-form" id="form-exercise" role="tabpanel" aria-labelledby="tab-exercise" hidden><div class="form-heading"><div class="form-icon" aria-hidden="true">🏃</div><div><h2>운동일지 쓰기</h2><p>몸을 움직인 오늘을 기록해 봐요.</p></div></div><div class="fields"><div class="field"><label for="exercise-date">날짜</label><input id="exercise-date" name="date" type="date" required></div><div class="field"><label for="exercise-name">어떤 운동을 했나요?</label><input id="exercise-name" name="name" maxlength="150" placeholder="예: 줄넘기" required></div><div class="field full"><label for="exercise-how">어떻게 운동했나요?</label><textarea id="exercise-how" name="how" placeholder="운동한 방법과 시간을 적어주세요." required></textarea></div><div class="field"><label for="exercise-good">좋았던 점</label><textarea id="exercise-good" name="good" placeholder="잘한 점이나 즐거웠던 점" required></textarea></div><div class="field"><label for="exercise-lacking">아쉬웠던 점</label><textarea id="exercise-lacking" name="lacking" placeholder="다음에 더 해보고 싶은 점" required></textarea></div></div><div class="submit-row"><small>움직인 만큼 건강한 하루!</small><button class="primary" type="submit">일지 제출하기 →</button></div></form>
<form class="journal-form" id="form-reading" role="tabpanel" aria-labelledby="tab-reading" hidden><div class="form-heading"><div class="form-icon" aria-hidden="true">📚</div><div><h2>독서일지 쓰기</h2><p>책에서 만난 생각을 담아 봐요.</p></div></div><div class="fields"><div class="field"><label for="reading-date">날짜</label><input id="reading-date" name="date" type="date" required></div><div class="field"><label for="book">책 제목</label><input id="book" name="book" maxlength="150" placeholder="읽은 책의 제목" required></div><div class="field full"><label for="author">작가 이름</label><input id="author" name="author" maxlength="100" placeholder="책을 쓴 작가" required></div><div class="field full"><label for="reading-summary">책의 내용</label><textarea id="reading-summary" name="summary" placeholder="책의 내용을 간단히 줄여 적어주세요." required></textarea></div><div class="field full"><label for="reading-thoughts">느낀 점, 알게 된 점과 내 생각</label><textarea class="tall" id="reading-thoughts" name="thoughts" placeholder="책을 읽고 든 생각을 자유롭게 적어주세요." required></textarea></div></div><div class="submit-row"><small>한 권의 책이 새로운 생각을 열어줘요.</small><button class="primary" type="submit">일지 제출하기 →</button></div></form><p class="status" id="formStatus" role="status" aria-live="polite"></p></section>
<section class="card card-inner" aria-labelledby="entriesHeading"><div class="section-head"><div><h2 id="entriesHeading">작성한 일지</h2><p>사용자들이 남긴 기록이에요.</p></div><span class="tag" id="entryCount">0개</span></div><div id="entries" class="entry-list"></div></section>
</main><aside class="side-col"><section class="card card-inner" aria-labelledby="calendarHeading"><div class="section-head"><div><h2 id="calendarHeading">나의 달력</h2><p>날짜를 눌러 일정을 확인해요.</p></div></div><div class="calendar-top"><strong id="monthLabel"></strong><div class="calendar-nav"><button class="icon-btn" type="button" id="prevMonth" aria-label="이전 달">‹</button><button class="icon-btn" type="button" id="nextMonth" aria-label="다음 달">›</button></div></div><div class="calendar-grid" aria-hidden="true"><span class="weekday">일</span><span class="weekday">월</span><span class="weekday">화</span><span class="weekday">수</span><span class="weekday">목</span><span class="weekday">금</span><span class="weekday">토</span></div><div class="calendar-grid" id="calendarDays" aria-label="달력 날짜"></div><div class="calendar-note"><strong id="selectedLabel"></strong><p id="selectedSchedule"></p></div></section><section class="card tip"><strong>✳ &nbsp;기록하는 작은 습관</strong><p>완벽하게 쓰지 않아도 괜찮아요.<br>오늘의 생각을 한 줄씩 채워보세요.</p></section></aside></div><footer class="footer">오늘의 작은 기록이 내일의 나에게 닿기를.</footer></div>

<script>
(function(){
'use strict';
const STORAGE_KEY='chagok_journal_github_v1';
const DEVICE_ID_KEY='chagok_device_id_github_v1';
const $=id=>document.getElementById(id);
const pad=n=>String(n).padStart(2,'0');
const dateString=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const nowString=()=>{const d=new Date();return dateString(d)+' '+pad(d.getHours())+':'+pad(d.getMinutes())+':'+pad(d.getSeconds());};
const today=dateString(new Date());
let selected=today, view=new Date(new Date().getFullYear(),new Date().getMonth(),1);

function initialState(){
  return {
    entries:[],
    schedules:{},
    theme:'green',
    users:[{id:'default',name:'나',color:'#61745a'}],
    writer:'default',
    cloud:{url:'',key:'',lastSync:''},
    devices:[]
  };
}

function detectDeviceInfo(){
  const ua=navigator.userAgent||'알 수 없는 기기';
  let os='기타 OS';
  if(/android/i.test(ua))os='Android';
  else if(/iphone|ipad|ipod/i.test(ua))os='iOS / iPadOS';
  else if(/windows/i.test(ua))os='Windows';
  else if(/mac os x|macintosh/i.test(ua))os='macOS';
  else if(/linux/i.test(ua))os='Linux';

  let deviceType='데스크톱/PC';
  if(/tablet|ipad/i.test(ua)||(/android/i.test(ua)&&!/mobile/i.test(ua)))deviceType='태블릿';
  else if(/mobile|iphone|ipod|android/i.test(ua))deviceType='스마트폰';

  let browser='브라우저';
  if(/edg\//i.test(ua))browser='Edge';
  else if(/whale/i.test(ua))browser='Whale';
  else if(/samsungbrowser/i.test(ua))browser='Samsung Internet';
  else if(/chrome|crios/i.test(ua))browser='Chrome';
  else if(/firefox|fxios/i.test(ua))browser='Firefox';
  else if(/safari/i.test(ua))browser='Safari';

  const screenSize=window.screen?(window.screen.width+'×'+window.screen.height):'';
  const lang=navigator.language||'';
  const isHttps=window.location.protocol==='https:';
  let deviceId='';
  try{
    deviceId=localStorage.getItem(DEVICE_ID_KEY)||'';
    if(!deviceId){
      deviceId='gh-'+Math.random().toString(36).slice(2,10);
      localStorage.setItem(DEVICE_ID_KEY,deviceId);
    }
  }catch(_){
    deviceId='session-'+Math.random().toString(36).slice(2,8);
  }
  return {
    id:deviceId,
    label:deviceType+' · '+os+' · '+browser,
    detail:(screenSize?'화면 '+screenSize+' · ':'')+(lang?lang+' · ':'')+(isHttps?'HTTPS · ':'')+'최근 접속: '+nowString(),
    ua:ua,
    lastSeen:nowString()
  };
}

function loadFromStorage(){
  const base=initialState();
  try{
    const raw=localStorage.getItem(STORAGE_KEY);
    if(!raw)return base;
    const parsed=JSON.parse(raw);
    return {
      entries:Array.isArray(parsed.entries)?parsed.entries:[],
      schedules:parsed.schedules&&typeof parsed.schedules==='object'?parsed.schedules:{},
      theme:parsed.theme||'green',
      users:Array.isArray(parsed.users)&&parsed.users.length?parsed.users:base.users,
      writer:typeof parsed.writer==='string'?parsed.writer:base.writer,
      cloud:Object.assign({},base.cloud,parsed.cloud&&typeof parsed.cloud==='object'?parsed.cloud:{}),
      devices:Array.isArray(parsed.devices)?parsed.devices:[]
    };
  }catch(_){
    return base;
  }
}

function saveToStorage(){
  try{
    localStorage.setItem(STORAGE_KEY,JSON.stringify(state));
  }catch(_){}
}

function upsertCurrentDevice(){
  const info=detectDeviceInfo();
  if(!Array.isArray(state.devices))state.devices=[];
  const idx=state.devices.findIndex(d=>d.id===info.id);
  if(idx>=0)state.devices[idx]=info;
  else state.devices.unshift(info);
  state.devices=state.devices.slice(0,20);
  $('storageNotice').textContent='안내 · 브라우저 저장소(localStorage)에 자동 저장됩니다. 접속 기기: '+info.label+(state.cloud&&state.cloud.url?' · 클라우드 연동 활성':'');
}

let state=loadFromStorage(), previous=null, nextUserId=1;
upsertCurrentDevice();
saveToStorage();

const themes={green:['#61745a','#40563d','#e8eee5','#f5f6f0'],blue:['#617f94','#405f73','#e8f0f4','#f3f7f8'],rose:['#ae786b','#85574d','#f5eae5','#faf5f1']};
function snapshot(){previous=JSON.parse(JSON.stringify(state));}
function commit(msg){
  if(msg)$('adminStatus').textContent=msg;
  upsertCurrentDevice();
  saveToStorage();
  render();
}
function formatDate(s){const p=s.split('-');return Number(p[0])+'년 '+Number(p[1])+'월 '+Number(p[2])+'일';}
$('todayLabel').textContent='TODAY  ·  '+formatDate(today);
document.querySelectorAll('.journal-form input[type="date"]').forEach(el=>el.value=today);
$('scheduleDate').value=today;

function applyTheme(){
  const t=themes[state.theme]||themes.green;
  ['--accent','--accent-dark','--accent-soft','--bg'].forEach((k,i)=>document.documentElement.style.setProperty(k,t[i]));
  document.querySelectorAll('.theme-button').forEach(b=>b.setAttribute('aria-pressed',String(b.dataset.theme===state.theme)));
}

function renderUsers(){
  const list=$('userList');list.replaceChildren();
  if(!state.users.length){const p=document.createElement('p');p.className='empty';p.textContent='등록된 사용자가 없어요. 새 사용자를 추가해 주세요.';list.append(p);}
  state.users.forEach(user=>{
    const row=document.createElement('div');row.className='user-row';
    const name=document.createElement('span');name.className='user-name';
    const dot=document.createElement('span');dot.className='user-dot';dot.style.backgroundColor=user.color;dot.setAttribute('aria-hidden','true');
    name.append(dot,document.createTextNode(user.name));
    const label=document.createElement('label');label.textContent='색상';
    const color=document.createElement('input');color.type='color';color.value=user.color;color.setAttribute('aria-label',user.name+' 사용자 색상');
    color.addEventListener('change',()=>{
      if(color.value===user.color)return;
      snapshot();user.color=color.value;
      commit(user.name+' 사용자의 색상을 변경했어요.');
    });
    label.append(' ',color);
    const del=document.createElement('button');del.type='button';del.className='quiet-btn danger';del.textContent='삭제';del.setAttribute('aria-label',user.name+' 사용자 삭제');
    del.addEventListener('click',()=>{
      snapshot();state.users=state.users.filter(u=>u.id!==user.id);
      if(state.writer===user.id)state.writer=state.users.length?state.users[0].id:'';
      commit(user.name+' 사용자를 삭제했어요. 일지는 유지되며 되돌릴 수 있어요.');
    });
    row.append(name,label,del);list.append(row);
  });
  const select=$('writer');select.replaceChildren();
  if(!state.users.some(u=>u.id===state.writer))state.writer=state.users.length?state.users[0].id:'';
  if(!state.users.length){const option=document.createElement('option');option.value='';option.textContent='사용자를 먼저 추가해 주세요';select.append(option);}
  else state.users.forEach(user=>{const option=document.createElement('option');option.value=user.id;option.textContent=user.name;select.append(option);});
  select.value=state.writer;select.disabled=!state.users.length;
  $('writerHint').textContent=state.users.length?'일지를 작성할 사용자를 선택해 주세요.':'관리자 설정에서 사용자를 추가하면 일지를 작성할 수 있어요.';
}

function renderCloudAndDevices(){
  const cloud=state.cloud||{url:'',key:'',lastSync:''};
  $('cloudUrl').value=cloud.url||'';
  $('cloudKey').value=cloud.key||'';
  $('cloudStatusText').textContent=cloud.url
    ?'연결 대상: '+cloud.url+(cloud.key?' (키: '+cloud.key+')':'')+(cloud.lastSync?' · 마지막 동기화: '+cloud.lastSync:'')
    :'GitHub Pages 배포 시 HTTPS 엔드포인트를 연결해야 브라우저 혼합 콘텐츠 차단을 피할 수 있습니다.';

  const box=$('deviceList');box.replaceChildren();
  const devices=Array.isArray(state.devices)?state.devices:[];
  if(!devices.length){
    const p=document.createElement('p');p.className='empty';p.textContent='기록된 접속 기기가 없어요.';box.append(p);return;
  }
  devices.forEach(dev=>{
    const row=document.createElement('div');row.className='device-row';
    const info=document.createElement('div');info.className='device-info';
    const title=document.createElement('div');title.className='device-title';title.textContent=dev.label||'알 수 없는 기기';
    const meta=document.createElement('div');meta.className='device-meta';meta.textContent=(dev.detail||'')+(dev.ua?' · '+dev.ua:'');
    info.append(title,meta);row.append(info);box.append(row);
  });
}

function renderCalendar(){
  $('monthLabel').textContent=view.getFullYear()+'년 '+(view.getMonth()+1)+'월';
  const grid=$('calendarDays');grid.replaceChildren();
  const first=new Date(view.getFullYear(),view.getMonth(),1).getDay();
  const count=new Date(view.getFullYear(),view.getMonth()+1,0).getDate();
  for(let i=0;i<first;i++){const blank=document.createElement('span');blank.setAttribute('aria-hidden','true');grid.append(blank);}
  for(let n=1;n<=count;n++){
    const d=dateString(new Date(view.getFullYear(),view.getMonth(),n));
    const b=document.createElement('button');b.type='button';
    b.className='day'+(d===selected?' selected':'')+(state.schedules[d]?' has-event':'');
    b.textContent=n;
    b.setAttribute('aria-label',formatDate(d)+(state.schedules[d]?', 일정 있음':''));
    b.setAttribute('aria-pressed',String(d===selected));
    b.addEventListener('click',()=>{selected=d;$('scheduleDate').value=d;$('scheduleText').value=state.schedules[d]||'';renderCalendar();});
    grid.append(b);
  }
  $('selectedLabel').textContent=formatDate(selected);
  $('selectedSchedule').textContent=state.schedules[selected]||'등록된 일정이 없어요.';
}

function renderUpcoming(){
  const box=$('upcoming');box.replaceChildren();
  const dates=Object.keys(state.schedules).filter(d=>d>=today).sort();
  if(!dates.length){const p=document.createElement('p');p.className='empty';p.textContent='예정된 일정이 없어요. 관리자 설정에서 추가할 수 있어요.';box.append(p);return;}
  dates.slice(0,5).forEach(d=>{
    const item=document.createElement('div');item.className='schedule-item';
    const b=document.createElement('b');b.textContent=d.slice(5).replace('-','.');
    item.append(b,document.createTextNode(state.schedules[d]));box.append(item);
  });
}

function renderEntries(){
  const box=$('entries');box.replaceChildren();$('entryCount').textContent=state.entries.length+'개';
  if(!state.entries.length){const p=document.createElement('p');p.className='empty';p.textContent='아직 기록이 없어요. 첫 번째 일지를 작성해 볼까요?';box.append(p);return;}
  state.entries.slice().reverse().forEach(e=>{
    const details=document.createElement('details');details.className='entry';
    const summary=document.createElement('summary');const head=document.createElement('div');
    const title=document.createElement('div');title.className='entry-title';title.textContent=e.title;
    const meta=document.createElement('div');meta.className='entry-meta';
    const user=state.users.find(u=>u.id===e.userId);
    const dot=document.createElement('span');dot.className='user-dot';dot.style.backgroundColor=user?user.color:e.userColor;dot.setAttribute('aria-hidden','true');
    meta.append(dot,document.createTextNode((user?user.name:e.userName+' (삭제된 사용자)')+' · '+e.type+' · '+formatDate(e.date)));
    head.append(title,meta);
    const arrow=document.createElement('span');arrow.className='entry-arrow';arrow.setAttribute('aria-hidden','true');arrow.textContent='⌄';
    summary.append(head,arrow);
    const body=document.createElement('div');body.className='entry-body';
    e.fields.forEach(pair=>{
      const row=document.createElement('div');const label=document.createElement('strong');label.textContent=pair[0];
      const value=document.createElement('p');value.textContent=pair[1];
      row.append(label,value);body.append(row);
    });
    details.append(summary,body);box.append(details);
  });
}

function render(){applyTheme();renderUsers();renderCloudAndDevices();renderCalendar();renderUpcoming();renderEntries();}

$('writer').addEventListener('change',()=>{state.writer=$('writer').value;$('formStatus').textContent='';saveToStorage();});
$('userForm').addEventListener('submit',e=>{
  e.preventDefault();const name=$('userName').value.trim();
  if(!name){$('adminStatus').textContent='사용자 이름을 입력해 주세요.';return;}
  if(state.users.some(u=>u.name.toLocaleLowerCase()===name.toLocaleLowerCase())){$('adminStatus').textContent='같은 이름의 사용자가 이미 있어요.';return;}
  snapshot();const user={id:'user-'+nextUserId++,name:name,color:$('userColor').value};
  state.users.push(user);if(!state.writer)state.writer=user.id;$('userName').value='';
  commit(name+' 사용자를 추가했어요.');
});

const tabs=Array.from(document.querySelectorAll('.tab'));
function activateTab(tab){
  tabs.forEach(b=>{const active=b===tab;b.setAttribute('aria-selected',String(active));b.tabIndex=active?0:-1;$('form-'+b.dataset.tab).hidden=!active;});
  $('formStatus').textContent='';
}
tabs.forEach((tab,i)=>{
  tab.addEventListener('click',()=>activateTab(tab));
  tab.addEventListener('keydown',e=>{
    let next;
    if(e.key==='ArrowRight')next=(i+1)%tabs.length;
    else if(e.key==='ArrowLeft')next=(i+tabs.length-1)%tabs.length;
    else if(e.key==='Home')next=0;
    else if(e.key==='End')next=tabs.length-1;
    else return;
    e.preventDefault();activateTab(tabs[next]);tabs[next].focus();
  });
});

document.querySelectorAll('.journal-form').forEach(form=>form.addEventListener('submit',e=>{
  e.preventDefault();const user=state.users.find(u=>u.id===state.writer);
  if(!user){$('formStatus').textContent='관리자 설정에서 사용자를 먼저 추가해 주세요.';return;}
  const data=new FormData(form);const get=k=>String(data.get(k)||'').trim();let entry;
  if(form.id==='form-study')entry={type:'공부일지',date:get('date'),title:get('subject')+' · '+get('summary'),fields:[['과목',get('subject')],['어떤 공부를 했나요?',get('summary')],['배운 내용과 공부한 과정',get('detail')]]};
  else if(form.id==='form-exercise')entry={type:'운동',date:get('date'),title:get('name'),fields:[['어떻게 운동했나요?',get('how')],['좋았던 점',get('good')],['아쉬웠던 점',get('lacking')]]};
  else entry={type:'독서',date:get('date'),title:get('book'),fields:[['작가',get('author')],['책의 내용',get('summary')],['느낀 점, 알게 된 점과 내 생각',get('thoughts')]]};
  if(entry.fields.some(x=>!x[1])||!entry.title.trim()){$('formStatus').textContent='내용을 빈칸 없이 입력해 주세요.';return;}
  entry.userId=user.id;entry.userName=user.name;entry.userColor=user.color;
  snapshot();state.entries.push(entry);const date=entry.date;form.reset();form.querySelector('input[type="date"]').value=date;
  upsertCurrentDevice();saveToStorage();
  $('formStatus').textContent='일지를 제출하고 브라우저 저장소에 보관했어요.';
  renderEntries();renderCloudAndDevices();
}));

$('prevMonth').addEventListener('click',()=>{view=new Date(view.getFullYear(),view.getMonth()-1,1);renderCalendar();});
$('nextMonth').addEventListener('click',()=>{view=new Date(view.getFullYear(),view.getMonth()+1,1);renderCalendar();});
$('adminToggle').addEventListener('click',()=>{const open=$('adminPanel').hidden;$('adminPanel').hidden=!open;$('adminToggle').setAttribute('aria-expanded',String(open));});
$('loginForm').addEventListener('submit',e=>{
  e.preventDefault();
  if($('password').value==='20140710'){$('loginForm').hidden=true;$('adminContent').hidden=false;$('adminStatus').textContent='관리자 설정을 열었어요.';$('password').value='';}
  else{$('adminStatus').textContent='비밀번호가 일치하지 않습니다.';$('password').value='';}
});
$('logout').addEventListener('click',()=>{$('adminContent').hidden=true;$('loginForm').hidden=false;$('adminStatus').textContent='관리자 설정에서 나왔어요.';});
$('scheduleDate').addEventListener('change',()=>{
  if(!$('scheduleDate').value)return;selected=$('scheduleDate').value;
  const parts=selected.split('-').map(Number);view=new Date(parts[0],parts[1]-1,1);
  $('scheduleText').value=state.schedules[selected]||'';renderCalendar();
});
$('scheduleForm').addEventListener('submit',e=>{
  e.preventDefault();const date=$('scheduleDate').value,text=$('scheduleText').value.trim();
  if(!date||!text){$('adminStatus').textContent='날짜와 일정 내용을 입력해 주세요.';return;}
  snapshot();state.schedules[date]=text;selected=date;
  const p=date.split('-').map(Number);view=new Date(p[0],p[1]-1,1);
  commit('일정을 저장했어요.');
});
$('clearSchedule').addEventListener('click',()=>{
  const d=$('scheduleDate').value;
  if(!state.schedules[d]){$('adminStatus').textContent='해당 날짜에 삭제할 일정이 없어요.';return;}
  snapshot();delete state.schedules[d];$('scheduleText').value='';
  commit('선택 날짜의 일정을 삭제했어요.');
});
$('resetSchedules').addEventListener('click',()=>{
  if(!Object.keys(state.schedules).length){$('adminStatus').textContent='초기화할 일정이 없어요.';return;}
  snapshot();state.schedules={};$('scheduleText').value='';
  commit('모든 일정을 초기화했어요. 되돌리기로 복구할 수 있어요.');
});
document.querySelectorAll('.theme-button').forEach(b=>b.addEventListener('click',()=>{
  if(state.theme===b.dataset.theme)return;
  snapshot();state.theme=b.dataset.theme;
  commit('화면 색상을 변경했어요.');
}));
$('resetAll').addEventListener('click',()=>{
  snapshot();const keepCloud=state.cloud;
  state=initialState();state.cloud=keepCloud;$('scheduleText').value='';
  commit('사용자와 일지, 일정, 화면 색상을 초기화했어요. 되돌리기로 복구할 수 있어요.');
});
$('undoButton').addEventListener('click',()=>{
  if(!previous){$('adminStatus').textContent='되돌릴 변경이 없어요.';return;}
  state=previous;previous=null;$('scheduleText').value=state.schedules[$('scheduleDate').value]||'';
  commit('마지막 변경을 되돌렸어요.');
});

$('cloudForm').addEventListener('submit',e=>{
  e.preventDefault();
  const rawUrl=$('cloudUrl').value.trim();
  if(rawUrl&&window.location.protocol==='https:'&&rawUrl.startsWith('http://')){
    $('adminStatus').textContent='HTTPS 페이지에서는 http:// 대신 https:// 클라우드 URL을 사용해 주세요.';
    return;
  }
  snapshot();
  state.cloud={
    url:rawUrl,
    key:$('cloudKey').value.trim(),
    lastSync:state.cloud&&state.cloud.lastSync?state.cloud.lastSync:''
  };
  commit('클라우드 연동 설정을 저장했어요.');
});

async function pushToCloud(){
  const url=(state.cloud&&state.cloud.url||'').trim();
  if(!url){
    $('adminStatus').textContent='먼저 클라우드 서버 엔드포인트 URL을 입력하고 저장해 주세요.';
    return;
  }
  upsertCurrentDevice();
  const payload={
    key:(state.cloud.key||'default').trim(),
    updatedAt:new Date().toISOString(),
    data:{
      entries:state.entries,
      schedules:state.schedules,
      theme:state.theme,
      users:state.users,
      writer:state.writer,
      devices:state.devices
    }
  };
  try{
    $('adminStatus').textContent='클라우드에 업로드 중...';
    const res=await fetch(url,{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify(payload)
    });
    if(!res.ok)throw new Error('HTTP '+res.status);
    snapshot();
    state.cloud.lastSync=nowString();
    commit('클라우드 서버에 데이터를 업로드했어요.');
  }catch(err){
    $('adminStatus').textContent='클라우드 업로드 실패: '+err.message+' (로컬 저장소에는 보관되어 있습니다.)';
  }
}

async function pullFromCloud(){
  const url=(state.cloud&&state.cloud.url||'').trim();
  if(!url){
    $('adminStatus').textContent='먼저 클라우드 서버 엔드포인트 URL을 입력하고 저장해 주세요.';
    return;
  }
  const key=(state.cloud.key||'default').trim();
  const target=url+(url.includes('?')?'&':'?')+'key='+encodeURIComponent(key);
  try{
    $('adminStatus').textContent='클라우드에서 불러오는 중...';
    const res=await fetch(target,{method:'GET'});
    if(!res.ok)throw new Error('HTTP '+res.status);
    const json=await res.json();
    const remote=json&&json.data&&typeof json.data==='object'?json.data:json;
    snapshot();
    if(Array.isArray(remote.entries))state.entries=remote.entries;
    if(remote.schedules&&typeof remote.schedules==='object')state.schedules=remote.schedules;
    if(typeof remote.theme==='string')state.theme=remote.theme;
    if(Array.isArray(remote.users)&&remote.users.length)state.users=remote.users;
    if(typeof remote.writer==='string')state.writer=remote.writer;
    if(Array.isArray(remote.devices))state.devices=remote.devices;
    state.cloud.lastSync=nowString();
    commit('클라우드에서 데이터를 불러와 동기화했어요.');
  }catch(err){
    $('adminStatus').textContent='클라우드 불러오기 실패: '+err.message;
  }
}

$('pushCloud').addEventListener('click',pushToCloud);
$('pullCloud').addEventListener('click',pullFromCloud);
$('cloudSyncBtn').addEventListener('click',()=>{
  if(!(state.cloud&&state.cloud.url)){
    $('adminPanel').hidden=false;
    $('adminToggle').setAttribute('aria-expanded','true');
    $('loginForm').hidden=true;
    $('adminContent').hidden=false;
    $('cloudUrl').focus();
    $('adminStatus').textContent='클라우드 서버 URL을 입력해 주세요.';
    return;
  }
  pushToCloud();
});

function buildBackupPayload(){
  return JSON.stringify({
    exportedAt:nowString(),
    entries:state.entries,
    schedules:state.schedules,
    theme:state.theme,
    users:state.users,
    devices:state.devices
  },null,2);
}

$('exportJson').addEventListener('click',async()=>{
  try{
    await navigator.clipboard.writeText(buildBackupPayload());
    $('adminStatus').textContent='현재 일지·일정·기기 기록 JSON을 클립보드에 복사했어요.';
  }catch(_){
    $('adminStatus').textContent='클립보드 복사에 실패했어요. 브라우저 권한을 확인해 주세요.';
  }
});

$('downloadJson').addEventListener('click',()=>{
  const blob=new Blob([buildBackupPayload()],{type:'application/json;charset=utf-8'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');
  a.href=url;
  a.download='chagok-journal-'+today+'.json';
  document.body.append(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);
  $('adminStatus').textContent='백업 JSON 파일을 내려받았어요.';
});

$('recordCurrentDevice').addEventListener('click',()=>{
  snapshot();
  upsertCurrentDevice();
  commit('현재 기기 접속 정보를 다시 기록했어요.');
});

$('clearDevices').addEventListener('click',()=>{
  snapshot();
  state.devices=[];
  commit('저장된 접속 기기 기록을 지웠어요.');
});

render();
})();
</script>
</body>
</html>
