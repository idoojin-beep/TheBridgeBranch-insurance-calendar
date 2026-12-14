<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>보험 만기 관리 캘린더 (자동차 · 일반보험)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css" />
  <style>
    body {
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
    }
    .calendar-grid {
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- 로그인 / 회원가입 화면 -->
  <div id="authScreen" class="min-h-screen flex items-center justify-center p-4 bg-slate-100">
    <div class="w-full max-w-md bg-white rounded-2xl border border-slate-200 shadow-lg overflow-hidden">
      <div class="p-6 border-b border-slate-100 flex items-center gap-3">
        <div class="w-11 h-11 rounded-xl bg-slate-900 text-white flex items-center justify-center font-bold text-xl">📅</div>
        <div>
          <h1 class="text-lg font-bold text-slate-900">보험 만기 관리 캘린더</h1>
          <p class="text-xs text-slate-500">관리자 승인 후 이용 가능한 계정 시스템</p>
        </div>
      </div>

      <div class="px-6 pt-4 flex gap-2">
        <button id="tabLogin" onclick="switchAuthTab('login')" class="flex-1 py-2 text-xs font-bold rounded-xl bg-slate-900 text-white transition">로그인</button>
        <button id="tabSignup" onclick="switchAuthTab('signup')" class="flex-1 py-2 text-xs font-semibold rounded-xl bg-slate-100 text-slate-600 hover:bg-slate-200 transition">회원가입 신청</button>
      </div>

      <div id="authNotice" class="hidden mx-6 mt-4 p-3 rounded-xl text-xs font-medium"></div>

      <!-- 로그인 폼 -->
      <form id="loginForm" onsubmit="handleLogin(event)" class="p-6 flex flex-col gap-3.5 text-sm">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">이메일</label>
          <input type="email" id="loginEmail" required placeholder="name@example.com" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">비밀번호</label>
          <input type="password" id="loginPassword" required placeholder="비밀번호 입력" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <button type="submit" id="loginSubmitBtn" class="mt-1 w-full py-2.5 rounded-xl bg-slate-900 text-white font-semibold text-xs hover:bg-slate-800 transition">로그인</button>
      </form>

      <!-- 회원가입 신청 폼 -->
      <form id="signupForm" onsubmit="handleSignup(event)" class="hidden p-6 flex flex-col gap-3 text-sm">
        <div class="grid grid-cols-2 gap-2.5">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">이름 *</label>
            <input type="text" id="signupName" required placeholder="홍길동" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">소속 / 지점</label>
            <input type="text" id="signupDept" placeholder="예: 서울지점" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">연락처</label>
          <input type="tel" id="signupPhone" placeholder="010-0000-0000" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">이메일 *</label>
          <input type="email" id="signupEmail" required placeholder="name@example.com" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">비밀번호 (6자 이상) *</label>
          <input type="password" id="signupPassword" required minlength="6" placeholder="6자 이상 입력" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <button type="submit" id="signupSubmitBtn" class="mt-1 w-full py-2.5 rounded-xl bg-blue-600 text-white font-semibold text-xs hover:bg-blue-700 transition">가입 신청하기 (관리자 승인 필요)</button>
      </form>
    </div>
  </div>

  <!-- 메인 앱 컨테이너 (승인된 로그인 사용자 전용) -->
  <div id="appShell" class="hidden min-h-screen flex flex-col">

    <!-- 만기 2주 전 상단 고정 알림 배너 -->
    <div id="urgentBanner" class="hidden bg-amber-50 border-b border-amber-200 px-4 py-3 transition-all">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row sm:items-center justify-between gap-2">
        <div class="flex items-start sm:items-center gap-2.5">
          <span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-amber-500 text-white text-xs font-bold shrink-0 mt-0.5 sm:mt-0">!</span>
          <div>
            <p class="text-sm font-bold text-amber-950" id="urgentBannerTitle">만기 2주(14일) 이내 도래 계약 알림</p>
            <div id="urgentBannerChips" class="flex flex-wrap gap-1.5 mt-1"></div>
          </div>
        </div>
        <div class="flex items-center gap-2 self-end sm:self-center shrink-0">
          <button onclick="openUrgentModal()" class="text-xs font-semibold px-3 py-1.5 rounded-lg bg-amber-600 text-white hover:bg-amber-700 transition">상세 확인</button>
          <button onclick="dismissBanner()" class="text-xs font-medium px-2.5 py-1.5 rounded-lg text-amber-800 hover:bg-amber-100 transition">닫기</button>
        </div>
      </div>
    </div>

    <!-- 헤더 -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-slate-900 text-white flex items-center justify-center font-bold text-lg shadow-sm">📅</div>
          <div>
            <h1 class="text-lg sm:text-xl font-bold tracking-tight text-slate-900">보험 만기 관리 캘린더</h1>
            <p class="text-xs text-slate-500">자동차보험 · 일반보험 만기 추적, 체결 관리, 엑셀 업로드/추출</p>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <span id="currentUserBadge" class="text-xs font-medium px-3 py-1.5 rounded-lg bg-slate-100 text-slate-700"></span>
          <button id="notifPermBtn" onclick="requestNotificationPermission()" class="text-xs font-medium px-3 py-2 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition flex items-center gap-1.5">
            <span>🔔</span>
            <span id="notifPermText">브라우저 알림 켜기</span>
          </button>
          <button onclick="exportAllICS()" class="text-xs font-medium px-3 py-2 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 transition flex items-center gap-1.5">
            <span>📥</span>
            <span>캘린더(.ics) 내보내기</span>
          </button>
          <button onclick="openFormModal()" class="text-xs sm:text-sm font-semibold px-4 py-2 rounded-lg bg-slate-900 text-white hover:bg-slate-800 transition shadow-sm flex items-center gap-1.5">
            <span>+</span>
            <span>만기 일정 등록</span>
          </button>
          <button onclick="handleLogout()" class="text-xs font-medium px-3 py-2 rounded-lg border border-rose-200 bg-rose-50 hover:bg-rose-100 text-rose-700 transition">로그아웃</button>
        </div>
      </div>
    </header>

    <!-- 메인 컨테이너 -->
    <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 flex-1 flex flex-col gap-6">

      <!-- 관리자 전용: 회원 가입 승인 관리 패널 -->
      <section id="adminPanel" class="hidden bg-white rounded-2xl border border-indigo-200 shadow-sm p-4 sm:p-5">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <span class="inline-block text-[11px] font-bold px-2 py-0.5 rounded bg-indigo-100 text-indigo-700 mb-1">관리자 전용</span>
            <h2 class="text-base font-bold text-slate-900">회원 가입 승인 관리</h2>
            <p class="text-xs text-slate-500">가입 신청한 계정을 승인하면 해당 사용자가 로그인하여 캘린더를 사용할 수 있습니다.</p>
          </div>
          <button onclick="loadUsersForAdmin()" class="text-xs font-semibold px-3 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-50 text-slate-700 transition">목록 새로고침</button>
        </div>
        <div class="overflow-x-auto border border-slate-200 rounded-xl">
          <table class="min-w-full text-xs">
            <thead class="bg-slate-50 text-slate-600">
              <tr>
                <th class="px-3 py-2 text-left font-semibold">이름</th>
                <th class="px-3 py-2 text-left font-semibold">이메일</th>
                <th class="px-3 py-2 text-left font-semibold">소속</th>
                <th class="px-3 py-2 text-left font-semibold">연락처</th>
                <th class="px-3 py-2 text-center font-semibold">상태</th>
                <th class="px-3 py-2 text-right font-semibold">승인 처리</th>
              </tr>
            </thead>
            <tbody id="adminUserBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </section>

      <!-- 요약 카드 영역 -->
      <section class="grid grid-cols-2 lg:grid-cols-5 gap-3 sm:gap-4">
        <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
          <p class="text-xs font-medium text-slate-500">전체 등록 계약</p>
          <div class="mt-1 flex items-baseline justify-between">
            <p class="text-2xl font-bold text-slate-900"><span id="statTotal">0</span><span class="text-sm font-normal text-slate-500 ml-1">건</span></p>
            <span class="text-xs text-slate-400" id="statTotalPremium"></span>
          </div>
        </div>
        <div class="bg-white p-4 rounded-2xl border border-amber-200 bg-amber-50/30 shadow-sm cursor-pointer hover:border-amber-400 transition" onclick="setFilter('urgent')">
          <p class="text-xs font-semibold text-amber-800">⚠️ 미체결 만기 D-14</p>
          <div class="mt-1 flex items-baseline justify-between">
            <p class="text-2xl font-bold text-amber-600"><span id="statUrgent">0</span><span class="text-sm font-normal text-amber-700 ml-1">건</span></p>
            <span class="text-xs font-medium text-amber-700">우선 갱신 대상</span>
          </div>
        </div>
        <div class="bg-white p-4 rounded-2xl border border-blue-100 shadow-sm cursor-pointer hover:border-blue-300 transition" onclick="setFilter('auto')">
          <p class="text-xs font-semibold text-blue-700">🚗 자동차보험</p>
          <div class="mt-1 flex items-baseline justify-between">
            <p class="text-2xl font-bold text-blue-600"><span id="statAuto">0</span><span class="text-sm font-normal text-slate-500 ml-1">건</span></p>
            <span class="text-xs text-blue-600 font-medium">필터 보기</span>
          </div>
        </div>
        <div class="bg-white p-4 rounded-2xl border border-emerald-100 shadow-sm cursor-pointer hover:border-emerald-300 transition" onclick="setFilter('general')">
          <p class="text-xs font-semibold text-emerald-700">🏢 일반보험 (화재·배상·상해)</p>
          <div class="mt-1 flex items-baseline justify-between">
            <p class="text-2xl font-bold text-emerald-600"><span id="statGeneral">0</span><span class="text-sm font-normal text-slate-500 ml-1">건</span></p>
            <span class="text-xs text-emerald-600 font-medium">필터 보기</span>
          </div>
        </div>
        <div class="bg-white p-4 rounded-2xl border border-violet-100 shadow-sm col-span-2 lg:col-span-1">
          <p class="text-xs font-semibold text-violet-700">✅ 체결 / 미체결</p>
          <div class="mt-1 flex items-baseline justify-between">
            <p class="text-2xl font-bold">
              <span id="statConcluded" class="text-violet-600">0</span><span class="text-slate-300 mx-1">/</span><span id="statPending" class="text-slate-700">0</span>
            </p>
            <span class="flex gap-1">
              <button onclick="setStatusFilter('concluded')" class="text-[11px] px-1.5 py-0.5 rounded border border-violet-200 text-violet-700 hover:bg-violet-50">체결</button>
              <button onclick="setStatusFilter('pending')" class="text-[11px] px-1.5 py-0.5 rounded border border-slate-200 text-slate-600 hover:bg-slate-50">미체결</button>
            </span>
          </div>
        </div>
      </section>

      <!-- 캘린더 + 우측 사이드 리스트 -->
      <section class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="p-4 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <button onclick="movePeriod(-1)" class="w-8 h-8 rounded-lg border border-slate-200 hover:bg-slate-50 flex items-center justify-center text-slate-600 font-bold">&lt;</button>
              <h2 id="calendarTitle" class="text-base sm:text-lg font-bold text-slate-900 min-w-[140px] text-center">2026년 12월</h2>
              <button onclick="movePeriod(1)" class="w-8 h-8 rounded-lg border border-slate-200 hover:bg-slate-50 flex items-center justify-center text-slate-600 font-bold">&gt;</button>
              <button onclick="goToday()" class="ml-1 text-xs font-medium px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">오늘</button>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <div class="inline-flex rounded-lg bg-slate-100 p-1 text-xs font-medium">
                <button onclick="setFilter('all')" id="filter-all" class="px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold">전체</button>
                <button onclick="setFilter('auto')" id="filter-auto" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">자동차</button>
                <button onclick="setFilter('general')" id="filter-general" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">일반</button>
                <button onclick="setFilter('urgent')" id="filter-urgent" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">D-14</button>
              </div>
              <div class="inline-flex rounded-lg bg-slate-100 p-1 text-xs font-medium">
                <button onclick="setStatusFilter('all')" id="sfilter-all" class="px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold">전체</button>
                <button onclick="setStatusFilter('concluded')" id="sfilter-concluded" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">체결</button>
                <button onclick="setStatusFilter('pending')" id="sfilter-pending" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">미체결</button>
              </div>
              <div class="inline-flex rounded-lg bg-slate-100 p-1 text-xs font-medium">
                <button onclick="setViewMode('month')" id="view-month" class="px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold">월간</button>
                <button onclick="setViewMode('week')" id="view-week" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">주간</button>
              </div>
            </div>
          </div>

          <div class="calendar-grid bg-slate-50 border-b border-slate-200 text-center py-2 text-xs font-semibold text-slate-500">
            <div class="text-rose-500">일</div><div>월</div><div>화</div><div>수</div><div>목</div><div>금</div><div class="text-blue-500">토</div>
          </div>

          <div id="calendarDays" class="calendar-grid divide-x divide-y divide-slate-100"></div>
        </div>

        <div class="lg:col-span-4 flex flex-col gap-4">
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
            <div class="flex items-center justify-between mb-3 gap-2">
              <h3 class="text-sm font-bold text-slate-900">다가오는 만기 일정</h3>
              <input type="text" id="searchInput" oninput="renderAll()" placeholder="고객명 · 차량번호 검색" class="text-xs px-2.5 py-1.5 rounded-lg border border-slate-200 focus:outline-none focus:border-slate-400 w-36" />
            </div>
            <div id="upcomingList" class="flex flex-col gap-2.5 max-h-[520px] overflow-y-auto pr-1"></div>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
            <h4 class="text-xs font-bold text-slate-700 mb-1">엑셀로 계약내역 일괄 등록</h4>
            <p class="text-[11px] text-slate-500 mb-3 leading-relaxed">① 양식을 내려받아 작성 → ② 같은 보종의 업로드 버튼으로 올리면 미리보기 후 등록됩니다.</p>
            <div class="grid grid-cols-2 gap-2">
              <div class="flex flex-col gap-1.5">
                <p class="text-[11px] font-bold text-blue-700">🚗 자동차보험</p>
                <button onclick="downloadTemplate('auto')" class="text-xs font-medium py-2 rounded-lg border border-blue-200 text-blue-700 hover:bg-blue-50 transition">양식 다운로드</button>
                <label class="text-xs font-semibold py-2 rounded-lg bg-blue-600 text-white hover:bg-blue-700 transition text-center cursor-pointer">
                  엑셀 업로드
                  <input type="file" accept=".xlsx,.xls,.csv" onchange="handleExcelUpload(event, 'auto')" class="hidden" />
                </label>
              </div>
              <div class="flex flex-col gap-1.5">
                <p class="text-[11px] font-bold text-emerald-700">🏢 일반보험</p>
                <button onclick="downloadTemplate('general')" class="text-xs font-medium py-2 rounded-lg border border-emerald-200 text-emerald-700 hover:bg-emerald-50 transition">양식 다운로드</button>
                <label class="text-xs font-semibold py-2 rounded-lg bg-emerald-600 text-white hover:bg-emerald-700 transition text-center cursor-pointer">
                  엑셀 업로드
                  <input type="file" accept=".xlsx,.xls,.csv" onchange="handleExcelUpload(event, 'general')" class="hidden" />
                </label>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 기간별 계약 조회 / 엑셀 추출 -->
      <section class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4 sm:p-5">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
          <div>
            <h3 class="text-base font-bold text-slate-900">기간별 계약 조회 · 엑셀 추출</h3>
            <p class="text-xs text-slate-500 mt-0.5">보험 구분, 기준일, 기간, 체결 여부를 설정하고 조회된 결과를 엑셀로 내려받습니다.</p>
          </div>
          <button onclick="exportPeriod()" class="text-sm font-semibold px-4 py-2 rounded-lg bg-slate-900 text-white hover:bg-slate-800 transition shadow-sm">📊 조회 결과 엑셀 추출</button>
        </div>

        <div class="grid grid-cols-2 md:grid-cols-5 gap-3 text-xs">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">보험 구분</label>
            <select id="pCategory" onchange="renderPeriod()" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white focus:outline-none focus:border-slate-900">
              <option value="all">전체 (시트 2개로 추출)</option>
              <option value="auto">자동차보험</option>
              <option value="general">일반보험</option>
            </select>
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">기간 기준일</label>
            <select id="pBasis" onchange="renderPeriod()" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white focus:outline-none focus:border-slate-900">
              <option value="expiry">만기일</option>
              <option value="start">보험시작일</option>
            </select>
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">시작일</label>
            <input type="date" id="pStart" onchange="renderPeriod()" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900" />
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">종료일</label>
            <input type="date" id="pEnd" onchange="renderPeriod()" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900" />
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">체결 여부</label>
            <select id="pStatus" onchange="renderPeriod()" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white focus:outline-none focus:border-slate-900">
              <option value="all">전체</option>
              <option value="concluded">체결</option>
              <option value="pending">미체결</option>
            </select>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-1.5 mt-3">
          <span class="text-[11px] text-slate-500 mr-1">빠른 설정</span>
          <button onclick="setPeriodPreset('thisMonth')" class="text-[11px] px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700">이번 달</button>
          <button onclick="setPeriodPreset('nextMonth')" class="text-[11px] px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700">다음 달</button>
          <button onclick="setPeriodPreset('next30')" class="text-[11px] px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700">향후 30일</button>
          <button onclick="setPeriodPreset('thisYear')" class="text-[11px] px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700">올해</button>
          <button onclick="setPeriodPreset('all')" class="text-[11px] px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700">기간 제한 없음</button>
        </div>

        <p id="periodSummary" class="mt-4 text-sm font-semibold text-slate-800"></p>
        <p id="periodWarn" class="hidden mt-1 text-xs text-rose-600">시작일이 종료일보다 늦습니다. 기간을 다시 설정해 주세요.</p>

        <div class="mt-3 overflow-x-auto border border-slate-200 rounded-xl">
          <table class="min-w-full text-xs">
            <thead class="bg-slate-50 text-slate-600">
              <tr>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">구분</th>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">계약자</th>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">차량 / 목적물</th>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">보험사</th>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">증권번호</th>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">시작일</th>
                <th class="px-3 py-2 text-left font-semibold whitespace-nowrap">만기일</th>
                <th class="px-3 py-2 text-right font-semibold whitespace-nowrap">보험료</th>
                <th class="px-3 py-2 text-center font-semibold whitespace-nowrap">체결</th>
              </tr>
            </thead>
            <tbody id="periodBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </section>
    </main>
  </div>

  <!-- 일정 등록 / 수정 모달 -->
  <div id="formModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-xl border border-slate-200 overflow-hidden max-h-[92vh] flex flex-col">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between shrink-0">
        <h3 id="formModalTitle" class="text-base font-bold text-slate-900">새 보험 만기 등록</h3>
        <button onclick="closeFormModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">&times;</button>
      </div>
      <form id="policyForm" onsubmit="savePolicy(event)" class="p-5 flex flex-col gap-3.5 text-sm overflow-y-auto">
        <input type="hidden" id="policyId" />
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5">보험 구분 *</label>
          <div class="grid grid-cols-2 gap-2">
            <label class="cursor-pointer">
              <input type="radio" name="category" value="auto" checked class="peer hidden" onchange="toggleTargetPlaceholder()" />
              <div class="py-2 text-center rounded-xl border border-slate-200 peer-checked:border-blue-600 peer-checked:bg-blue-50 peer-checked:text-blue-700 font-semibold text-xs transition">🚗 자동차보험</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="category" value="general" class="peer hidden" onchange="toggleTargetPlaceholder()" />
              <div class="py-2 text-center rounded-xl border border-slate-200 peer-checked:border-emerald-600 peer-checked:bg-emerald-50 peer-checked:text-emerald-700 font-semibold text-xs transition">🏢 일반보험</div>
            </label>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">계약자명 (피보험자) *</label>
            <input type="text" id="holderName" required placeholder="예: 홍길동 / (주)한국물류" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
          <div>
            <label id="targetLabel" class="block text-xs font-semibold text-slate-700 mb-1">차량번호 / 차종 *</label>
            <input type="text" id="targetInfo" required placeholder="예: 12가3456 (그랜저)" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">보험사 *</label>
            <input type="text" id="insurer" required placeholder="예: 삼성화재, 현대해상" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">증권번호 (선택)</label>
            <input type="text" id="policyNo" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">보험시작일 (선택)</label>
            <input type="date" id="startDate" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">만기일자 *</label>
            <input type="date" id="expiryDate" required class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">연간 보험료 (원, 선택)</label>
          <input type="number" id="premium" min="0" placeholder="예: 850000" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5">체결 여부 *</label>
          <div class="grid grid-cols-2 gap-2">
            <label class="cursor-pointer">
              <input type="radio" name="status" value="pending" checked class="peer hidden" />
              <div class="py-2 text-center rounded-xl border border-slate-200 peer-checked:border-slate-700 peer-checked:bg-slate-100 peer-checked:text-slate-900 font-semibold text-xs transition">미체결</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="status" value="concluded" class="peer hidden" />
              <div class="py-2 text-center rounded-xl border border-slate-200 peer-checked:border-violet-600 peer-checked:bg-violet-50 peer-checked:text-violet-700 font-semibold text-xs transition">✅ 체결</div>
            </label>
          </div>
          <input type="text" id="statusNote" placeholder="미체결 사유 (예: 타사 계약, 고객 보류)" class="mt-2 w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">갱신 참고 메모 (선택)</label>
          <textarea id="memo" rows="2" placeholder="특약 변경사항, 동일증권 묶음 여부, 연락처 등" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs"></textarea>
        </div>
        <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-100">
          <button type="button" onclick="closeFormModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 transition">취소</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800 transition">저장하기</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 만기 2주 이내 알림 상세 팝업 모달 -->
  <div id="urgentModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-xl border border-amber-200 overflow-hidden">
      <div class="px-5 py-4 bg-amber-50 border-b border-amber-200 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-lg">⏰</span>
          <h3 class="text-base font-bold text-amber-950">만기 2주일(14일) 전 도래 알림</h3>
        </div>
        <button onclick="closeUrgentModal()" class="text-amber-800 hover:text-amber-950 text-lg font-bold">&times;</button>
      </div>
      <div class="p-5">
        <p class="text-xs text-slate-600 mb-3">오늘 기준 만기일이 14일 이내이거나 경과한 <b>미체결</b> 계약 목록입니다.</p>
        <div id="urgentModalList" class="flex flex-col gap-2.5 max-h-72 overflow-y-auto"></div>
        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between">
          <label class="flex items-center gap-1.5 text-xs text-slate-500 cursor-pointer">
            <input type="checkbox" id="hideTodayCheck" />
            <span>오늘 하루 이 팝업 다시 보지 않기</span>
          </label>
          <button onclick="closeUrgentModal()" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800 transition">확인</button>
        </div>
      </div>
    </div>
  </div>

  <!-- 날짜별 상세 보기 모달 -->
  <div id="dayModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between">
        <h3 id="dayModalTitle" class="text-base font-bold text-slate-900">만기 내역</h3>
        <button onclick="closeDayModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">&times;</button>
      </div>
      <div class="p-5">
        <div id="dayModalList" class="flex flex-col gap-2.5 max-h-72 overflow-y-auto mb-4"></div>
        <button id="dayModalAddBtn" class="w-full py-2.5 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800 transition">+ 이 날짜에 만기 일정 추가</button>
      </div>
    </div>
  </div>

  <!-- 엑셀 업로드 미리보기 모달 -->
  <div id="importModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full shadow-xl border border-slate-200 overflow-hidden max-h-[92vh] flex flex-col">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between shrink-0">
        <h3 id="importModalTitle" class="text-base font-bold text-slate-900">엑셀 업로드 미리보기</h3>
        <button onclick="closeImportModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">&times;</button>
      </div>
      <div class="p-5 overflow-y-auto text-xs">
        <div id="importSummary" class="grid grid-cols-3 gap-2 mb-4"></div>
        <div id="importErrors" class="mb-4"></div>
        <div id="importPreview"></div>
      </div>
      <div class="px-5 py-3 border-t border-slate-100 flex items-center justify-end gap-2 shrink-0">
        <button onclick="closeImportModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 transition">취소</button>
        <button id="importConfirmBtn" onclick="confirmImport()" class="px-5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800 transition disabled:opacity-40 disabled:cursor-not-allowed">등록하기</button>
      </div>
    </div>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getAuth,
      onAuthStateChanged,
      signInWithEmailAndPassword,
      createUserWithEmailAndPassword,
      signOut
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
    import {
      getFirestore,
      doc,
      setDoc,
      getDoc,
      getDocs,
      updateDoc,
      deleteDoc,
      collection,
      query,
      where,
      onSnapshot,
      serverTimestamp
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

    // 본인의 Firebase 프로젝트 설정값으로 교체하세요.
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_PROJECT_ID.appspot.com",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    const POPUP_HIDE_KEY = 'insurance_urgent_popup_hide_date';
    const SEG_ON = 'px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold';
    const SEG_OFF = 'px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition';

    let currentUser = null;
    let currentProfile = null;
    let unsubscribePolicies = null;
    let policies = [];
    let currentDate = new Date();
    let viewMode = 'month';
    let currentFilter = 'all';
    let statusFilter = 'all';
    let bannerDismissed = false;
    let pendingImport = null;
    let bypassGateOnce = false;

    const $ = (id) => document.getElementById(id);

    function pad(n) { return String(n).padStart(2, '0'); }
    function toDateStr(date) {
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`;
    }
    function parseLocalDate(str) {
      const [y, m, d] = str.split('-').map(Number);
      return new Date(y, m - 1, d);
    }
    function isValidYMD(y, m, d) {
      const dt = new Date(y, m - 1, d);
      return dt.getFullYear() === y && dt.getMonth() === m - 1 && dt.getDate() === d;
    }
    function addYearsSafe(dateStr, years) {
      const [y, m, d] = dateStr.split('-').map(Number);
      const ny = y + years;
      if (isValidYMD(ny, m, d)) return `${ny}-${pad(m)}-${pad(d)}`;
      return `${ny}-${pad(m)}-${pad(new Date(ny, m, 0).getDate())}`;
    }
    function getDDay(expiryStr) {
      const today = new Date(); today.setHours(0, 0, 0, 0);
      const target = parseLocalDate(expiryStr); target.setHours(0, 0, 0, 0);
      return Math.round((target - today) / 86400000);
    }
    function newId() { return 'pol-' + Date.now().toString(36) + Math.random().toString(36).slice(2, 7); }
    function escapeHtml(str) {
      return String(str == null ? '' : str).replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    function showAuthNotice(message, type = 'info') {
      const el = $('authNotice');
      el.classList.remove('hidden', 'bg-amber-50', 'text-amber-900', 'border', 'border-amber-200', 'bg-rose-50', 'text-rose-800', 'border-rose-200', 'bg-emerald-50', 'text-emerald-800', 'border-emerald-200');
      if (type === 'error') {
        el.classList.add('bg-rose-50', 'text-rose-800', 'border', 'border-rose-200');
      } else if (type === 'success') {
        el.classList.add('bg-emerald-50', 'text-emerald-800', 'border', 'border-emerald-200');
      } else {
        el.classList.add('bg-amber-50', 'text-amber-900', 'border', 'border-amber-200');
      }
      el.textContent = message;
    }

    window.switchAuthTab = (tab) => {
      $('authNotice').classList.add('hidden');
      const isLogin = tab === 'login';
      $('tabLogin').className = isLogin ? 'flex-1 py-2 text-xs font-bold rounded-xl bg-slate-900 text-white transition' : 'flex-1 py-2 text-xs font-semibold rounded-xl bg-slate-100 text-slate-600 hover:bg-slate-200 transition';
      $('tabSignup').className = !isLogin ? 'flex-1 py-2 text-xs font-bold rounded-xl bg-slate-900 text-white transition' : 'flex-1 py-2 text-xs font-semibold rounded-xl bg-slate-100 text-slate-600 hover:bg-slate-200 transition';
      $('loginForm').classList.toggle('hidden', !isLogin);
      $('signupForm').classList.toggle('hidden', isLogin);
    };

    window.handleSignup = async (e) => {
      e.preventDefault();
      const name = $('signupName').value.trim();
      const dept = $('signupDept').value.trim();
      const phone = $('signupPhone').value.trim();
      const email = $('signupEmail').value.trim();
      const password = $('signupPassword').value;

      $('signupSubmitBtn').disabled = true;
      $('signupSubmitBtn').textContent = '가입 신청 중...';

      try {
        bypassGateOnce = true;
        const cred = await createUserWithEmailAndPassword(auth, email, password);
        await setDoc(doc(db, 'users', cred.user.uid), {
          uid: cred.user.uid,
          name,
          dept,
          phone,
          email,
          role: 'user',
          status: 'pending',
          createdAt: serverTimestamp()
        });
        await signOut(auth);
        $('signupForm').reset();
        switchAuthTab('login');
        showAuthNotice('가입 신청이 완료되었습니다. 관리자 승인 후 로그인하여 사용할 수 있습니다.', 'success');
      } catch (err) {
        bypassGateOnce = false;
        showAuthNotice('회원가입 실패: ' + (err.message || '입력 정보를 확인해 주세요.'), 'error');
      } finally {
        $('signupSubmitBtn').disabled = false;
        $('signupSubmitBtn').textContent = '가입 신청하기 (관리자 승인 필요)';
      }
    };

    window.handleLogin = async (e) => {
      e.preventDefault();
      const email = $('loginEmail').value.trim();
      const password = $('loginPassword').value;
      $('loginSubmitBtn').disabled = true;
      $('loginSubmitBtn').textContent = '확인 중...';

      try {
        await signInWithEmailAndPassword(auth, email, password);
      } catch (err) {
        showAuthNotice('로그인 실패: 이메일 또는 비밀번호를 확인해 주세요.', 'error');
      } finally {
        $('loginSubmitBtn').disabled = false;
        $('loginSubmitBtn').textContent = '로그인';
      }
    };

    window.handleLogout = async () => {
      if (unsubscribePolicies) {
        unsubscribePolicies();
        unsubscribePolicies = null;
      }
      await signOut(auth);
    };

    onAuthStateChanged(auth, async (user) => {
      if (unsubscribePolicies) {
        unsubscribePolicies();
        unsubscribePolicies = null;
      }

      if (!user) {
        currentUser = null;
        currentProfile = null;
        policies = [];
        $('appShell').classList.add('hidden');
        $('authScreen').classList.remove('hidden');
        return;
      }

      if (bypassGateOnce) {
        bypassGateOnce = false;
        return;
      }

      try {
        const snap = await getDoc(doc(db, 'users', user.uid));
        if (!snap.exists()) {
          await signOut(auth);
          showAuthNotice('등록된 회원 정보가 없습니다. 관리자에게 문의해 주세요.', 'error');
          return;
        }

        const profile = snap.data();
        if (profile.status === 'pending') {
          await signOut(auth);
          showAuthNotice('현재 관리자 승인 대기 중입니다. 승인 완료 후 이용해 주세요.', 'info');
          return;
        }
        if (profile.status === 'rejected') {
          await signOut(auth);
          showAuthNotice('가입 신청이 거절된 계정입니다. 관리자에게 문의해 주세요.', 'error');
          return;
        }
        if (profile.status !== 'approved') {
          await signOut(auth);
          showAuthNotice('승인되지 않은 계정 상태입니다.', 'error');
          return;
        }

        currentUser = user;
        currentProfile = profile;
        $('authScreen').classList.add('hidden');
        $('appShell').classList.remove('hidden');
        $('currentUserBadge').textContent = `${profile.name || user.email} (${profile.role === 'admin' ? '관리자' : '승인회원'})`;

        if (profile.role === 'admin') {
          $('adminPanel').classList.remove('hidden');
          await loadUsersForAdmin();
        } else {
          $('adminPanel').classList.add('hidden');
        }

        initPeriodDefaults();
        subscribePolicies(user.uid, profile.role === 'admin');
      } catch (err) {
        showAuthNotice('계정 상태 확인 중 오류가 발생했습니다.', 'error');
      }
    });

    window.loadUsersForAdmin = async () => {
      const tbody = $('adminUserBody');
      tbody.innerHTML = '<tr><td colspan="6" class="px-3 py-4 text-center text-slate-400">회원 목록을 불러오는 중...</td></tr>';
      const snap = await getDocs(collection(db, 'users'));
      const rows = [];
      snap.forEach((d) => rows.push({ id: d.id, ...d.data() }));

      if (!rows.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="px-3 py-4 text-center text-slate-400">등록된 회원이 없습니다.</td></tr>';
        return;
      }

      tbody.innerHTML = rows.map((u) => {
        const badge = u.status === 'approved'
          ? '<span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 font-semibold">승인됨</span>'
          : u.status === 'rejected'
          ? '<span class="px-2 py-0.5 rounded-full bg-rose-100 text-rose-700 font-semibold">거절됨</span>'
          : '<span class="px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 font-semibold">승인 대기</span>';

        return `
          <tr>
            <td class="px-3 py-2.5 font-semibold text-slate-800">${escapeHtml(u.name || '-')}</td>
            <td class="px-3 py-2.5 text-slate-600">${escapeHtml(u.email || '-')}</td>
            <td class="px-3 py-2.5 text-slate-600">${escapeHtml(u.dept || '-')}</td>
            <td class="px-3 py-2.5 text-slate-600">${escapeHtml(u.phone || '-')}</td>
            <td class="px-3 py-2.5 text-center">${badge}</td>
            <td class="px-3 py-2.5 text-right space-x-1.5">
              <button onclick="setUserApproval('${escapeHtml(u.id)}', 'approved')" class="px-2.5 py-1 rounded-lg bg-emerald-600 text-white font-semibold hover:bg-emerald-700">승인</button>
              <button onclick="setUserApproval('${escapeHtml(u.id)}', 'rejected')" class="px-2.5 py-1 rounded-lg border border-rose-200 text-rose-700 font-semibold hover:bg-rose-50">거절</button>
            </td>
          </tr>
        `;
      }).join('');
    };

    window.setUserApproval = async (uid, nextStatus) => {
      await updateDoc(doc(db, 'users', uid), {
        status: nextStatus,
        reviewedAt: serverTimestamp(),
        reviewedBy: currentUser.uid
      });
      await loadUsersForAdmin();
    };

    function normalizePolicy(id, p) {
      return {
        id,
        ownerUid: p.ownerUid || currentUser?.uid || '',
        category: p.category === 'general' ? 'general' : 'auto',
        holderName: String(p.holderName || ''),
        targetInfo: String(p.targetInfo || ''),
        insurer: String(p.insurer || ''),
        policyNo: String(p.policyNo || ''),
        startDate: /^\d{4}-\d{2}-\d{2}$/.test(p.startDate || '') ? p.startDate : '',
        expiryDate: p.expiryDate,
        premium: Number(p.premium) || 0,
        memo: String(p.memo || ''),
        status: p.status === 'concluded' ? 'concluded' : 'pending',
        statusDate: String(p.statusDate || ''),
        statusNote: String(p.statusNote || '')
      };
    }

    function subscribePolicies(uid, isAdmin) {
      const q = isAdmin
        ? collection(db, 'policies')
        : query(collection(db, 'policies'), where('ownerUid', '==', uid));

      unsubscribePolicies = onSnapshot(q, (snap) => {
        const list = [];
        snap.forEach((d) => {
          const data = d.data();
          if (data && /^\d{4}-\d{2}-\d{2}$/.test(data.expiryDate || '')) {
            list.push(normalizePolicy(d.id, data));
          }
        });
        policies = list;
        renderAll();
        checkUrgentNotifications();
      });
    }

    function isUrgent(p) { return p.status !== 'concluded' && getDDay(p.expiryDate) <= 14; }
    const byExpiry = (a, b) => a.expiryDate.localeCompare(b.expiryDate);

    function formatDDayBadge(p) {
      if (p.status === 'concluded') return { text: '체결 완료', cls: 'bg-violet-100 text-violet-700 border-violet-200' };
      const dDay = getDDay(p.expiryDate);
      if (dDay < 0) return { text: `만기 ${Math.abs(dDay)}일 경과`, cls: 'bg-rose-100 text-rose-700 border-rose-200' };
      if (dDay === 0) return { text: '오늘 만기', cls: 'bg-rose-600 text-white border-rose-600' };
      if (dDay <= 14) return { text: `D-${dDay}`, cls: 'bg-amber-100 text-amber-800 border-amber-300' };
      return { text: `D-${dDay}`, cls: 'bg-slate-100 text-slate-600 border-slate-200' };
    }

    function getFilteredPolicies() {
      const kw = ($('searchInput')?.value || '').trim().toLowerCase();
      return policies.filter(p => {
        if (currentFilter === 'auto' && p.category !== 'auto') return false;
        if (currentFilter === 'general' && p.category !== 'general') return false;
        if (currentFilter === 'urgent' && !isUrgent(p)) return false;
        if (statusFilter === 'concluded' && p.status !== 'concluded') return false;
        if (statusFilter === 'pending' && p.status === 'concluded') return false;
        if (kw) {
          const hay = `${p.holderName} ${p.targetInfo} ${p.insurer} ${p.policyNo}`.toLowerCase();
          if (!hay.includes(kw)) return false;
        }
        return true;
      });
    }

    function renderAll() {
      renderStats();
      renderCalendar();
      renderUpcoming();
      renderPeriod();
    }

    function renderStats() {
      const totalPremium = policies.reduce((s, p) => s + (Number(p.premium) || 0), 0);
      $('statTotal').textContent = policies.length;
      $('statTotalPremium').textContent = totalPremium ? `${Math.round(totalPremium / 10000).toLocaleString()}만원` : '';
      $('statUrgent').textContent = policies.filter(isUrgent).length;
      $('statAuto').textContent = policies.filter(p => p.category === 'auto').length;
      $('statGeneral').textContent = policies.filter(p => p.category === 'general').length;
      $('statConcluded').textContent = policies.filter(p => p.status === 'concluded').length;
      $('statPending').textContent = policies.filter(p => p.status !== 'concluded').length;
    }

    window.setFilter = (f) => {
      currentFilter = currentFilter === f && f !== 'all' ? 'all' : f;
      ['all', 'auto', 'general', 'urgent'].forEach(k => {
        const el = $('filter-' + k);
        if (el) el.className = currentFilter === k ? SEG_ON : SEG_OFF;
      });
      renderCalendar();
      renderUpcoming();
    };

    window.setStatusFilter = (s) => {
      statusFilter = s;
      ['all', 'concluded', 'pending'].forEach(k => {
        const el = $('sfilter-' + k);
        if (el) el.className = statusFilter === k ? SEG_ON : SEG_OFF;
      });
      renderCalendar();
      renderUpcoming();
    };

    window.setViewMode = (m) => {
      viewMode = m;
      $('view-month').className = m === 'month' ? SEG_ON : SEG_OFF;
      $('view-week').className = m === 'week' ? SEG_ON : SEG_OFF;
      renderCalendar();
    };

    window.movePeriod = (delta) => {
      if (viewMode === 'month') currentDate.setMonth(currentDate.getMonth() + delta);
      else currentDate.setDate(currentDate.getDate() + delta * 7);
      renderCalendar();
    };

    window.goToday = () => {
      currentDate = new Date();
      renderCalendar();
    };

    function getDaysForView() {
      const y = currentDate.getFullYear(), m = currentDate.getMonth();
      if (viewMode === 'month') {
        $('calendarTitle').textContent = `${y}년 ${m + 1}월`;
        const first = new Date(y, m, 1);
        const last = new Date(y, m + 1, 0);
        const start = new Date(first); start.setDate(first.getDate() - first.getDay());
        const end = new Date(last); end.setDate(last.getDate() + (6 - last.getDay()));
        const days = [];
        for (let d = new Date(start); d <= end; d.setDate(d.getDate() + 1)) {
          days.push({ date: new Date(d), inMonth: d.getMonth() === m });
        }
        return days;
      }
      const start = new Date(currentDate); start.setDate(currentDate.getDate() - currentDate.getDay());
      const end = new Date(start); end.setDate(start.getDate() + 6);
      $('calendarTitle').textContent = `${start.getMonth() + 1}/${start.getDate()} ~ ${end.getMonth() + 1}/${end.getDate()}`;
      return Array.from({ length: 7 }, (_, i) => {
        const d = new Date(start); d.setDate(start.getDate() + i);
        return { date: d, inMonth: true };
      });
    }

    function renderCalendar() {
      const todayStr = toDateStr(new Date());
      const list = getFilteredPolicies();
      const byDate = {};
      list.forEach(p => { (byDate[p.expiryDate] = byDate[p.expiryDate] || []).push(p); });

      const minH = viewMode === 'week' ? 'min-h-[220px]' : 'min-h-[108px]';
      const maxChips = viewMode === 'week' ? 8 : 3;

      $('calendarDays').innerHTML = getDaysForView().map(({ date, inMonth }) => {
        const dStr = toDateStr(date);
        const dow = date.getDay();
        const isToday = dStr === todayStr;
        const items = byDate[dStr] || [];
        const numCls = isToday
          ? 'bg-slate-900 text-white w-6 h-6 rounded-full flex items-center justify-center font-bold'
          : dow === 0 ? 'text-rose-500 font-semibold'
          : dow === 6 ? 'text-blue-500 font-semibold'
          : 'text-slate-700 font-medium';

        const chips = items.slice(0, maxChips).map(p => {
          const urgent = isUrgent(p);
          const done = p.status === 'concluded';
          const base = p.category === 'auto'
            ? 'bg-blue-50 text-blue-800 border-blue-200'
            : 'bg-emerald-50 text-emerald-800 border-emerald-200';
          const ring = urgent ? 'ring-1 ring-amber-400 bg-amber-50/90' : '';
          const strike = done ? 'opacity-60 line-through' : '';
          return `<div onclick="event.stopPropagation(); openFormModal('${escapeHtml(p.id)}')" class="text-[11px] px-1.5 py-0.5 rounded border truncate cursor-pointer hover:brightness-95 ${base} ${ring} ${strike}">${done ? '✓ ' : urgent ? '⚠️ ' : ''}${escapeHtml(p.holderName)}</div>`;
        }).join('');

        const more = items.length > maxChips
          ? `<div class="text-[10px] font-semibold text-slate-400 px-1">+${items.length - maxChips}건 더보기</div>` : '';

        return `
          <div onclick="openDayModal('${dStr}')" class="${minH} p-1.5 transition hover:bg-slate-50/80 cursor-pointer ${inMonth ? 'bg-white' : 'bg-slate-50/60 text-slate-400'}">
            <div class="flex items-center justify-between mb-1">
              <span class="text-xs ${numCls}">${date.getDate()}</span>
              ${items.length ? `<span class="text-[10px] font-semibold text-slate-400">${items.length}건</span>` : ''}
            </div>
            <div class="flex flex-col gap-1">${chips}${more}</div>
          </div>
        `;
      }).join('');
    }

    function renderUpcoming() {
      const items = getFilteredPolicies().slice().sort(byExpiry);
      if (!items.length) {
        $('upcomingList').innerHTML = '<div class="text-center py-8 text-xs text-slate-400">조건에 맞는 만기 일정이 없습니다.</div>';
        return;
      }
      $('upcomingList').innerHTML = items.map(p => {
        const b = formatDDayBadge(p);
        const catBadge = p.category === 'auto'
          ? '<span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-blue-50 text-blue-700 border border-blue-200">자동차</span>'
          : '<span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-emerald-50 text-emerald-700 border border-emerald-200">일반</span>';
        const done = p.status === 'concluded';
        return `
          <div class="p-3 rounded-xl border ${isUrgent(p) ? 'border-amber-300 bg-amber-50/40' : 'border-slate-200 bg-white'} hover:border-slate-300 transition">
            <div class="flex items-center justify-between gap-2 mb-1">
              <div class="flex items-center gap-1.5">
                ${catBadge}
                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded border ${b.cls}">${b.text}</span>
              </div>
              <span class="text-[11px] font-medium text-slate-500">${p.expiryDate}</span>
            </div>
            <div class="flex items-center justify-between gap-2 mt-1.5">
              <div class="min-w-0">
                <p class="text-xs font-bold text-slate-900 truncate ${done ? 'line-through text-slate-400' : ''}">${escapeHtml(p.holderName)} <span class="font-normal text-slate-500">· ${escapeHtml(p.targetInfo)}</span></p>
                <p class="text-[11px] text-slate-500 truncate">${escapeHtml(p.insurer)}${p.premium ? ` · ${Number(p.premium).toLocaleString()}원` : ''}</p>
              </div>
              <div class="flex items-center gap-1 shrink-0">
                <button onclick="toggleConcluded('${escapeHtml(p.id)}')" class="text-[11px] px-2 py-1 rounded-lg border ${done ? 'border-violet-200 bg-violet-50 text-violet-700' : 'border-slate-200 hover:bg-slate-50 text-slate-600'}">${done ? '체결취소' : '체결'}</button>
                <button onclick="openFormModal('${escapeHtml(p.id)}')" class="text-[11px] px-2 py-1 rounded-lg border border-slate-200 hover:bg-slate-50 text-slate-600">수정</button>
                <button onclick="deletePolicy('${escapeHtml(p.id)}')" class="text-[11px] px-1.5 py-1 rounded-lg text-rose-500 hover:bg-rose-50">삭제</button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderPolicyRow(p, prefix, suffix) {
      const b = formatDDayBadge(p);
      return `
        ${prefix}
        <div class="flex items-center justify-between gap-2">
          <div>
            <span class="text-[10px] font-bold px-1.5 py-0.5 rounded border ${b.cls} mr-1">${b.text}</span>
            <strong class="text-xs text-slate-900">${escapeHtml(p.holderName)}</strong>
            <span class="text-xs text-slate-500">(${escapeHtml(p.targetInfo)})</span>
            <p class="text-[11px] text-slate-500 mt-0.5">만기: ${p.expiryDate} · ${escapeHtml(p.insurer)}</p>
          </div>
          ${suffix}
        </div>
      `;
    }

    function checkUrgentNotifications() {
      const urgentList = policies.filter(isUrgent).sort(byExpiry);
      if (!urgentList.length || bannerDismissed) {
        $('urgentBanner').classList.add('hidden');
        return;
      }
      $('urgentBanner').classList.remove('hidden');
      $('urgentBannerTitle').textContent = `만기 2주(14일) 이내 미체결 계약 ${urgentList.length}건이 있습니다.`;
      $('urgentBannerChips').innerHTML = urgentList.slice(0, 5).map(p => {
        const d = getDDay(p.expiryDate);
        return `<span onclick="openFormModal('${escapeHtml(p.id)}')" class="cursor-pointer text-[11px] font-semibold px-2 py-0.5 rounded-full bg-white border border-amber-300 text-amber-900 hover:bg-amber-100">${escapeHtml(p.holderName)} (${d < 0 ? '경과' : 'D-' + d})</span>`;
      }).join('');

      if (lsGet(POPUP_HIDE_KEY) !== toDateStr(new Date())) {
        openUrgentModal();
      }
    }

    window.dismissBanner = () => {
      bannerDismissed = true;
      $('urgentBanner').classList.add('hidden');
    };

    window.openUrgentModal = () => {
      const urgentList = policies.filter(isUrgent).sort(byExpiry);
      $('urgentModalList').innerHTML = urgentList.map(p => renderPolicyRow(
        p,
        '<div class="p-3 rounded-xl border border-amber-200 bg-amber-50/40">',
        `<button onclick="closeUrgentModal(); openFormModal('${escapeHtml(p.id)}')" class="text-xs font-semibold px-2.5 py-1.5 rounded-lg bg-amber-600 text-white hover:bg-amber-700">처리</button></div>`
      )).join('');
      $('hideTodayCheck').checked = false;
      $('urgentModal').classList.remove('hidden');
    };

    window.closeUrgentModal = () => {
      if ($('hideTodayCheck')?.checked) lsSet(POPUP_HIDE_KEY, toDateStr(new Date()));
      $('urgentModal').classList.add('hidden');
    };

    window.openDayModal = (dateStr) => {
      const items = getFilteredPolicies().filter(p => p.expiryDate === dateStr);
      $('dayModalTitle').textContent = `${dateStr} 만기 내역 (${items.length}건)`;
      $('dayModalList').innerHTML = items.length
        ? items.map(p => renderPolicyRow(
            p,
            '<div class="p-3 rounded-xl border border-slate-200">',
            `<div class="flex gap-1"><button onclick="closeDayModal(); openFormModal('${escapeHtml(p.id)}')" class="text-xs px-2 py-1 rounded border border-slate-200 hover:bg-slate-50">수정</button><button onclick="deletePolicy('${escapeHtml(p.id)}'); openDayModal('${dateStr}')" class="text-xs px-2 py-1 rounded text-rose-600 hover:bg-rose-50">삭제</button></div></div>`
          )).join('')
        : '<p class="text-xs text-slate-400 text-center py-6">해당 날짜에 등록된 만기 일정이 없습니다.</p>';
      $('dayModalAddBtn').onclick = () => { closeDayModal(); openFormModal(null, dateStr); };
      $('dayModal').classList.remove('hidden');
    };

    window.closeDayModal = () => $('dayModal').classList.add('hidden');

    window.toggleTargetPlaceholder = () => {
      const cat = document.querySelector('input[name="category"]:checked').value;
      $('targetLabel').textContent = cat === 'auto' ? '차량번호 / 차종 *' : '보험목적물 / 종목 *';
      $('targetInfo').placeholder = cat === 'auto' ? '예: 12가3456 (그랜저)' : '예: 공장건물 화재 / 영업배상';
    };

    window.openFormModal = (id = null, presetDate = '') => {
      $('policyForm').reset();
      $('policyId').value = '';
      if (id) {
        const p = policies.find(x => x.id === id);
        if (!p) return;
        $('formModalTitle').textContent = '보험 만기 일정 수정';
        $('policyId').value = p.id;
        document.querySelector(`input[name="category"][value="${p.category}"]`).checked = true;
        $('holderName').value = p.holderName;
        $('targetInfo').value = p.targetInfo;
        $('insurer').value = p.insurer;
        $('policyNo').value = p.policyNo;
        $('startDate').value = p.startDate;
        $('expiryDate').value = p.expiryDate;
        $('premium').value = p.premium || '';
        document.querySelector(`input[name="status"][value="${p.status}"]`).checked = true;
        $('statusNote').value = p.statusNote;
        $('memo').value = p.memo;
      } else {
        $('formModalTitle').textContent = '새 보험 만기 등록';
        if (presetDate) $('expiryDate').value = presetDate;
      }
      toggleTargetPlaceholder();
      $('formModal').classList.remove('hidden');
    };

    window.closeFormModal = () => $('formModal').classList.add('hidden');

    window.savePolicy = async (e) => {
      e.preventDefault();
      if (!currentUser) return;
      const id = $('policyId').value || newId();
      const existing = policies.find(x => x.id === id);
      const status = document.querySelector('input[name="status"]:checked').value;
      const payload = {
        ownerUid: existing?.ownerUid || currentUser.uid,
        category: document.querySelector('input[name="category"]:checked').value,
        holderName: $('holderName').value.trim(),
        targetInfo: $('targetInfo').value.trim(),
        insurer: $('insurer').value.trim(),
        policyNo: $('policyNo').value.trim(),
        startDate: $('startDate').value,
        expiryDate: $('expiryDate').value,
        premium: Number($('premium').value) || 0,
        status,
        statusDate: status === 'concluded' ? (existing?.statusDate || toDateStr(new Date())) : '',
        statusNote: $('statusNote').value.trim(),
        memo: $('memo').value.trim(),
        updatedAt: serverTimestamp()
      };
      if (!existing) payload.createdAt = serverTimestamp();

      await setDoc(doc(db, 'policies', id), payload, { merge: true });
      closeFormModal();
    };

    window.toggleConcluded = async (id) => {
      const p = policies.find(x => x.id === id);
      if (!p) return;
      const nextStatus = p.status === 'concluded' ? 'pending' : 'concluded';
      await updateDoc(doc(db, 'policies', id), {
        status: nextStatus,
        statusDate: nextStatus === 'concluded' ? toDateStr(new Date()) : '',
        updatedAt: serverTimestamp()
      });
    };

    window.deletePolicy = async (id) => {
      if (!confirm('이 보험 만기 일정을 삭제하시겠습니까?')) return;
      await deleteDoc(doc(db, 'policies', id));
    };

    function lsGet(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
    function lsSet(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }

    function updateNotifBtn() {
      if (!('Notification' in window)) { $('notifPermText').textContent = '알림 미지원'; return; }
      $('notifPermText').textContent = Notification.permission === 'granted' ? '브라우저 알림 켜짐'
        : Notification.permission === 'denied' ? '브라우저 알림 차단됨' : '브라우저 알림 켜기';
    }

    window.requestNotificationPermission = async () => {
      if (!('Notification' in window)) return alert('이 브라우저는 알림을 지원하지 않습니다.');
      if (Notification.permission === 'denied') return alert('브라우저 설정에서 알림 차단을 해제해 주세요.');
      const perm = await Notification.requestPermission();
      updateNotifBtn();
      if (perm === 'granted') {
        const urgentList = policies.filter(isUrgent);
        new Notification('보험 만기 알림 활성화', { body: `만기 2주 이내 미체결 계약 ${urgentList.length}건` });
      }
    };

    function formatICSDate(dateStr) { return dateStr.replace(/-/g, ''); }
    function escapeICS(str) { return String(str || '').replace(/\\/g, '\\\\').replace(/;/g, '\\;').replace(/,/g, '\\,').replace(/\n/g, '\\n'); }

    function buildICS(list) {
      const stamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
      const events = list.map(p => {
        const dt = formatICSDate(p.expiryDate);
        const catLabel = p.category === 'auto' ? '자동차보험' : '일반보험';
        const desc = [`구분: ${catLabel}`, `계약자: ${p.holderName}`, `대상: ${p.targetInfo}`, `보험사: ${p.insurer}`, p.memo ? `메모: ${p.memo}` : ''].filter(Boolean).join('\\n');
        return ['BEGIN:VEVENT', `UID:${p.id}@insurance-expiry`, `DTSTAMP:${stamp}`, `DTSTART;VALUE=DATE:${dt}`, `SUMMARY:[${catLabel} 만기] ${escapeICS(p.holderName)} (${escapeICS(p.targetInfo)})`, `DESCRIPTION:${escapeICS(desc)}`, 'BEGIN:VALARM', 'ACTION:DISPLAY', 'DESCRIPTION:보험 만기 2주 전 알림', 'TRIGGER:-P14D', 'END:VALARM', 'END:VEVENT'].join('\r\n');
      }).join('\r\n');
      return ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//Insurance Expiry Calendar//KO', 'CALSCALE:GREGORIAN', events, 'END:VCALENDAR'].join('\r\n');
    }

    function downloadFile(content, filename, mime) {
      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = filename; a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    window.exportAllICS = () => {
      const targets = policies.filter(p => p.status !== 'concluded');
      if (!targets.length) return alert('내보낼 미체결 만기 일정이 없습니다.');
      downloadFile(buildICS(targets), `보험만기_미체결_${toDateStr(new Date())}.ics`, 'text/calendar;charset=utf-8');
    };

    const EXCEL_SPEC = {
      auto: {
        label: '자동차보험', file: '자동차보험_계약양식.xlsx', sheet: '자동차보험',
        headers: ['계약자명', '차량번호/차종', '보험사', '증권번호', '보험시작일', '만기일', '연간보험료', '체결여부', '비고/메모'],
        sample: ['홍길동', '12가3456 그랜저', '삼성화재', 'A2026-001', '2025-12-20', '2026-12-20', 850000, '미체결', '블랙박스 할인 특약']
      },
      general: {
        label: '일반보험', file: '일반보험_계약양식.xlsx', sheet: '일반보험',
        headers: ['계약자명', '보험목적물/종목', '보험사', '증권번호', '보험시작일', '만기일', '연간보험료', '체결여부', '비고/메모'],
        sample: ['(주)한국물류', '물류창고 화재/배상', '현대해상', 'G2026-102', '2025-12-25', '2026-12-25', 2400000, '미체결', '갱신 견적 비교 필요']
      }
    };

    window.downloadTemplate = (cat) => {
      const s = EXCEL_SPEC[cat];
      const wb = XLSX.utils.book_new();
      const ws = XLSX.utils.aoa_to_sheet([s.headers, s.sample]);
      ws['!cols'] = [18, 22, 14, 16, 14, 14, 14, 12, 24].map(wch => ({ wch }));
      XLSX.utils.book_append_sheet(wb, ws, s.sheet);
      XLSX.writeFile(wb, s.file);
    };

    function parseExcelDate(val) {
      if (!val && val !== 0) return '';
      if (typeof val === 'number' && val > 20000 && val < 60000) {
        const dt = new Date(Date.UTC(1899, 11, 30) + val * 86400000);
        return `${dt.getUTCFullYear()}-${pad(dt.getUTCMonth() + 1)}-${pad(dt.getUTCDate())}`;
      }
      const s = String(val).trim().replace(/[./]/g, '-');
      const m = s.match(/^(\d{4})-(\d{1,2})-(\d{1,2})$/);
      if (!m) return '';
      const [, y, mo, d] = m.map(Number);
      return isValidYMD(y, mo, d) ? `${y}-${pad(mo)}-${pad(d)}` : '';
    }

    function parsePremium(val) {
      if (typeof val === 'number') return Number.isFinite(val) && val >= 0 ? Math.round(val) : NaN;
      const cleaned = String(val ?? '').replace(/[,원\s]/g, '');
      if (!cleaned) return 0;
      const n = Number(cleaned);
      return Number.isFinite(n) && n >= 0 ? Math.round(n) : NaN;
    }

    function parseStatus(val) {
      const s = String(val ?? '').trim();
      if (!s || s === '미체결' || /^pending$/i.test(s)) return 'pending';
      if (/체결/.test(s) || /^concluded$/i.test(s)) return 'concluded';
      return null;
    }

    window.handleExcelUpload = (e, cat) => {
      const file = e.target.files?.[0];
      e.target.value = '';
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
          const ws = wb.Sheets[wb.SheetNames[0]];
          const rows = XLSX.utils.sheet_to_json(ws, { header: 1, defval: '' });
          processExcelRows(rows, cat, file.name);
        } catch (err) {
          alert('엑셀 파일을 읽을 수 없습니다: ' + (err.message || err));
        }
      };
      reader.readAsArrayBuffer(file);
    };

    function processExcelRows(rows, cat, fileName) {
      const spec = EXCEL_SPEC[cat];
      const dataRows = rows.slice(1).filter(r => r.some(c => String(c ?? '').trim() !== ''));
      const valid = [], errors = [];

      dataRows.forEach((r, idx) => {
        const rowNum = idx + 2;
        const holderName = String(r[0] ?? '').trim();
        const targetInfo = String(r[1] ?? '').trim();
        const insurer = String(r[2] ?? '').trim();
        const policyNo = String(r[3] ?? '').trim();
        const rawStart = String(r[4] ?? '').trim();
        const startDate = rawStart ? parseExcelDate(r[4]) : '';
        const expiryDate = parseExcelDate(r[5]);
        const premium = parsePremium(r[6]);
        const status = parseStatus(r[7]);
        const memo = String(r[8] ?? '').trim();

        const rowErrs = [];
        if (!holderName) rowErrs.push('계약자명 누락');
        if (!targetInfo) rowErrs.push(cat === 'auto' ? '차량번호/차종 누락' : '목적물/종목 누락');
        if (!insurer) rowErrs.push('보험사 누락');
        if (rawStart && !startDate) rowErrs.push('시작일 형식 오류');
        if (!expiryDate) rowErrs.push('만기일 형식 오류(YYYY-MM-DD)');
        if (startDate && expiryDate && startDate > expiryDate) rowErrs.push('시작일이 만기일보다 늦음');
        if (Number.isNaN(premium)) rowErrs.push('보험료 숫자 오류');
        if (!status) rowErrs.push('체결여부 오류(체결/미체결)');

        if (rowErrs.length) errors.push(`${rowNum}행 (${holderName || '이름없음'}): ${rowErrs.join(', ')}`);
        else valid.push({
          id: newId(),
          ownerUid: currentUser?.uid || '',
          category: cat,
          holderName,
          targetInfo,
          insurer,
          policyNo,
          startDate,
          expiryDate,
          premium,
          status,
          statusDate: status === 'concluded' ? toDateStr(new Date()) : '',
          statusNote: '',
          memo
        });
      });

      pendingImport = { cat, valid };
      $('importModalTitle').textContent = `${spec.label} 엑셀 미리보기 · ${fileName}`;
      $('importSummary').innerHTML = `
        <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200"><span class="text-slate-500">전체 데이터</span><p class="text-base font-bold">${dataRows.length}건</p></div>
        <div class="p-2.5 rounded-xl bg-emerald-50 border border-emerald-200"><span class="text-emerald-700">등록 가능</span><p class="text-base font-bold text-emerald-700">${valid.length}건</p></div>
        <div class="p-2.5 rounded-xl ${errors.length ? 'bg-rose-50 border-rose-200' : 'bg-slate-50 border-slate-200'}"><span class="${errors.length ? 'text-rose-700' : 'text-slate-500'}">오류</span><p class="text-base font-bold ${errors.length ? 'text-rose-700' : ''}">${errors.length}건</p></div>
      `;
      $('importErrors').innerHTML = errors.length
        ? `<div class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 space-y-1 max-h-28 overflow-y-auto">${errors.map(x => `<div>• ${escapeHtml(x)}</div>`).join('')}</div>` : '';
      $('importPreview').innerHTML = valid.length
        ? `<div class="overflow-x-auto border border-slate-200 rounded-xl"><table class="min-w-full text-[11px]"><thead class="bg-slate-50"><tr><th class="px-2.5 py-1.5 text-left">계약자</th><th class="px-2.5 py-1.5 text-left">${cat === 'auto' ? '차량/차종' : '목적물/종목'}</th><th class="px-2.5 py-1.5 text-left">보험사</th><th class="px-2.5 py-1.5 text-left">만기일</th><th class="px-2.5 py-1.5 text-right">보험료</th><th class="px-2.5 py-1.5 text-center">체결</th></tr></thead><tbody class="divide-y divide-slate-100">${valid.slice(0, 50).map(p => `<tr><td class="px-2.5 py-1.5 font-medium">${escapeHtml(p.holderName)}</td><td class="px-2.5 py-1.5">${escapeHtml(p.targetInfo)}</td><td class="px-2.5 py-1.5">${escapeHtml(p.insurer)}</td><td class="px-2.5 py-1.5">${p.expiryDate}</td><td class="px-2.5 py-1.5 text-right">${p.premium.toLocaleString()}</td><td class="px-2.5 py-1.5 text-center">${p.status === 'concluded' ? '체결' : '미체결'}</td></tr>`).join('')}</tbody></table></div>${valid.length > 50 ? `<p class="text-[11px] text-slate-400 mt-1">외 ${valid.length - 50}건 더 있음</p>` : ''}`
        : '<p class="text-center text-slate-400 py-6">등록 가능한 유효 행이 없습니다.</p>';

      $('importConfirmBtn').disabled = valid.length === 0;
      $('importConfirmBtn').textContent = valid.length ? `${valid.length}건 등록하기` : '등록할 항목 없음';
      $('importModal').classList.remove('hidden');
    };

    window.confirmImport = async () => {
      if (!pendingImport?.valid.length || !currentUser) return;
      for (const item of pendingImport.valid) {
        const { id, ...rest } = item;
        await setDoc(doc(db, 'policies', id), {
          ...rest,
          ownerUid: currentUser.uid,
          createdAt: serverTimestamp(),
          updatedAt: serverTimestamp()
        });
      }
      const count = pendingImport.valid.length;
      closeImportModal();
      alert(`${count}건의 계약이 등록되었습니다.`);
    };

    window.closeImportModal = () => { pendingImport = null; $('importModal').classList.add('hidden'); };

    function initPeriodDefaults() {
      if (!$('pStart').value && !$('pEnd').value) setPeriodPreset('thisMonth');
    }

    window.setPeriodPreset = (preset) => {
      const now = new Date(), y = now.getFullYear(), m = now.getMonth();
      let s = '', e = '';
      if (preset === 'thisMonth') { s = toDateStr(new Date(y, m, 1)); e = toDateStr(new Date(y, m + 1, 0)); }
      else if (preset === 'nextMonth') { s = toDateStr(new Date(y, m + 1, 1)); e = toDateStr(new Date(y, m + 2, 0)); }
      else if (preset === 'next30') { const end = new Date(y, m, now.getDate() + 30); s = toDateStr(now); e = toDateStr(end); }
      else if (preset === 'thisYear') { s = `${y}-01-01`; e = `${y}-12-31`; }
      $('pStart').value = s; $('pEnd').value = e;
      renderPeriod();
    };

    function getPeriodRows() {
      const cat = $('pCategory')?.value || 'all';
      const basis = $('pBasis')?.value || 'expiry';
      const s = $('pStart')?.value || '';
      const e = $('pEnd')?.value || '';
      const st = $('pStatus')?.value || 'all';
      const invalidRange = !!(s && e && s > e);
      $('periodWarn')?.classList.toggle('hidden', !invalidRange);
      if (invalidRange) return [];

      return policies.filter(p => {
        if (cat !== 'all' && p.category !== cat) return false;
        if (st !== 'all' && p.status !== st) return false;
        const d = basis === 'start' ? p.startDate : p.expiryDate;
        if (!d) return false;
        if (s && d < s) return false;
        if (e && d > e) return false;
        return true;
      }).sort((a, b) => (basis === 'start' ? a.startDate.localeCompare(b.startDate) : a.expiryDate.localeCompare(b.expiryDate)));
    }

    window.renderPeriod = () => {
      if (!$('periodBody')) return;
      const rows = getPeriodRows();
      const sum = rows.reduce((acc, p) => acc + (Number(p.premium) || 0), 0);
      const concluded = rows.filter(p => p.status === 'concluded').length;
      $('periodSummary').textContent = `조회 ${rows.length}건 · 체결 ${concluded}건 / 미체결 ${rows.length - concluded}건 · 보험료 합계 ${sum.toLocaleString()}원`;

      if (!rows.length) {
        $('periodBody').innerHTML = '<tr><td colspan="9" class="px-3 py-6 text-center text-slate-400">해당 조건의 계약이 없습니다.</td></tr>';
        return;
      }
      $('periodBody').innerHTML = rows.map(p => `
        <tr class="hover:bg-slate-50/70">
          <td class="px-3 py-2 whitespace-nowrap"><span class="px-1.5 py-0.5 rounded text-[11px] font-semibold ${p.category === 'auto' ? 'bg-blue-50 text-blue-700' : 'bg-emerald-50 text-emerald-700'}">${p.category === 'auto' ? '자동차' : '일반'}</span></td>
          <td class="px-3 py-2 font-semibold text-slate-900">${escapeHtml(p.holderName)}</td>
          <td class="px-3 py-2 text-slate-600">${escapeHtml(p.targetInfo)}</td>
          <td class="px-3 py-2 text-slate-600">${escapeHtml(p.insurer)}</td>
          <td class="px-3 py-2 text-slate-500">${escapeHtml(p.policyNo || '-')}</td>
          <td class="px-3 py-2 text-slate-500 whitespace-nowrap">${p.startDate || '-'}</td>
          <td class="px-3 py-2 font-medium text-slate-800 whitespace-nowrap">${p.expiryDate}</td>
          <td class="px-3 py-2 text-right font-medium text-slate-800 whitespace-nowrap">${Number(p.premium || 0).toLocaleString()}원</td>
          <td class="px-3 py-2 text-center whitespace-nowrap">${p.status === 'concluded' ? '<span class="px-2 py-0.5 rounded-full bg-violet-100 text-violet-700 font-semibold">체결</span>' : '<span class="px-2 py-0.5 rounded-full bg-slate-100 text-slate-600">미체결</span>'}</td>
        </tr>
      `).join('');
    };

    function toExportRow(p, cat) {
      return {
        계약자명: p.holderName,
        [cat === 'auto' ? '차량번호/차종' : '보험목적물/종목']: p.targetInfo,
        보험사: p.insurer,
        증권번호: p.policyNo,
        보험시작일: p.startDate,
        만기일: p.expiryDate,
        연간보험료: Number(p.premium) || 0,
        체결여부: p.status === 'concluded' ? '체결' : '미체결',
        체결일: p.statusDate,
        미체결사유: p.statusNote,
        '비고/메모': p.memo
      };
    }

    function appendSheet(wb, list, cat) {
      const headers = EXCEL_SPEC[cat].headers.concat(['체결일', '미체결사유']);
      const data = list.map(p => toExportRow(p, cat));
      const ws = XLSX.utils.json_to_sheet(data, { header: headers });
      ws['!cols'] = [18, 22, 14, 16, 14, 14, 14, 10, 14, 18, 24].map(wch => ({ wch }));
      XLSX.utils.book_append_sheet(wb, ws, EXCEL_SPEC[cat].sheet);
    }

    window.exportPeriod = () => {
      const rows = getPeriodRows();
      if (!rows.length) return alert('추출할 계약이 없습니다. 기간이나 필터를 확인해 주세요.');
      const cat = $('pCategory').value;
      const basisLabel = $('pBasis').value === 'start' ? '시작일' : '만기일';
      const rangeLabel = `${$('pStart').value || '전체'}~${$('pEnd').value || '전체'}`;
      const wb = XLSX.utils.book_new();

      if (cat === 'all') {
        appendSheet(wb, rows.filter(p => p.category === 'auto'), 'auto');
        appendSheet(wb, rows.filter(p => p.category === 'general'), 'general');
      } else {
        appendSheet(wb, rows, cat);
      }
      XLSX.writeFile(wb, `보험계약_${basisLabel}_${rangeLabel}_${toDateStr(new Date())}.xlsx`);
    };

    updateNotifBtn();
  </script>
</body>
</html>
