<title>보험 만기 관리</title>
<meta name="claude:search" content="보험 설계사용 만기 관리 캘린더. 회원가입 후 자동차보험과 일반보험 계약의 만기일, 체결·미체결을 관리하고 엑셀로 업로드하거나 기간별로 추출한다. 관리자는 회원별 계약과 전체 계약을 조회한다. 보험 갱신 알림, 계약 관리 도구.">
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700&display=swap">
<style>
    body {
      font-family: 'Noto Sans KR', 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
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
<div class="min-h-screen flex flex-col">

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
          <p class="text-xs text-slate-500">회원별 로그인 · 자동차/일반보험 만기 추적 · 체결 관리 · 엑셀 업로드/추출</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <div id="userChip" class="hidden items-center gap-2 text-xs px-3 py-1.5 rounded-lg bg-slate-100">
          <span id="userRoleBadge" class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-slate-200 text-slate-700">회원</span>
          <span id="userNameText" class="font-semibold text-slate-800"></span>
          <button onclick="openProfileEdit()" class="text-slate-500 hover:text-slate-800 underline">내 정보</button>
        </div>
        <button id="notifPermBtn" onclick="requestNotificationPermission()" class="text-xs font-medium px-3 py-2 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition flex items-center gap-1.5">
          <span>🔔</span>
          <span id="notifPermText">브라우저 알림 켜기</span>
        </button>
        <button onclick="exportAllICS()" class="text-xs font-medium px-3 py-2 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 transition flex items-center gap-1.5" title="미체결 계약만 구글/아이폰 캘린더에 만기 2주 전 알람 포함 일괄 등록">
          <span>📥</span>
          <span>캘린더(.ics) 내보내기</span>
        </button>
        <button onclick="openFormModal()" class="text-xs sm:text-sm font-semibold px-4 py-2 rounded-lg bg-slate-900 text-white hover:bg-slate-800 transition shadow-sm flex items-center gap-1.5">
          <span>+</span>
          <span>만기 일정 등록</span>
        </button>
      </div>
    </div>
  </header>

  <!-- 메인 컨테이너 -->
  <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 flex-1 flex flex-col gap-6">

    <!-- 관리자 전용 바 -->
    <section id="adminBar" class="hidden bg-violet-50 border border-violet-200 rounded-2xl p-3 sm:p-4 flex-wrap items-center gap-3">
      <span class="text-xs font-bold text-violet-800">🛡 관리자 모드</span>
      <label class="text-xs text-violet-900 flex items-center gap-2">조회 대상
        <select id="ownerFilter" onchange="setOwnerFilter(this.value)" class="px-3 py-1.5 rounded-lg border border-violet-200 bg-white text-xs"></select>
      </label>
      <button onclick="loadAll(true)" class="text-xs px-3 py-1.5 rounded-lg bg-white border border-violet-200 text-violet-800 hover:bg-violet-100">🔄 회원 데이터 새로고침</button>
      <span id="lastRefresh" class="text-[11px] text-violet-700"></span>
    </section>

    <!-- 관리자: 가입 승인 대기 -->
    <section id="pendingSection" class="hidden bg-amber-50 border border-amber-300 rounded-2xl p-4">
      <h3 class="text-sm font-bold text-amber-950 mb-2">⏳ 가입 승인 대기 <span id="pendingCount" class="text-amber-700"></span></h3>
      <div id="pendingList" class="flex flex-col gap-2"></div>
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

      <!-- 좌측: 캘린더 본문 -->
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

      <!-- 우측 -->
      <div class="lg:col-span-4 flex flex-col gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
          <div class="flex items-center justify-between mb-3 gap-2">
            <h3 class="text-sm font-bold text-slate-900">다가오는 만기 일정</h3>
            <input type="text" id="searchInput" oninput="renderAll()" placeholder="고객명 · 차량번호 검색" class="text-xs px-2.5 py-1.5 rounded-lg border border-slate-200 focus:outline-none focus:border-slate-400 w-36" />
          </div>
          <div id="upcomingList" class="flex flex-col gap-2.5 max-h-[520px] overflow-y-auto pr-1"></div>
        </div>

        <!-- 엑셀 일괄 등록 -->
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

        <!-- 백업 / 복원 -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
          <h4 class="text-xs font-bold text-slate-700 mb-2">데이터 백업 및 복원 (JSON)</h4>
          <p class="text-[11px] text-slate-500 mb-3 leading-relaxed">계약 데이터는 회원 계정별로 서버에 자동 저장됩니다. 백업 불러오기는 기존 데이터를 지우지 않고 내 계약에 추가합니다. (관리자는 현재 조회 중인 전체를 백업)</p>
          <div class="flex items-center gap-2">
            <button onclick="backupJSON()" class="flex-1 text-xs font-medium py-2 rounded-lg border border-slate-200 hover:bg-slate-50 text-slate-700 transition">백업 저장</button>
            <label class="flex-1 text-xs font-medium py-2 rounded-lg border border-slate-200 hover:bg-slate-50 text-slate-700 transition text-center cursor-pointer">
              백업 불러오기
              <input type="file" accept=".json" onchange="restoreJSON(event)" class="hidden" />
            </label>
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
              <th id="thOwner" class="hidden px-3 py-2 text-left font-semibold whitespace-nowrap">담당 회원</th>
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

    <!-- 관리자: 회원 관리 -->
    <section id="adminSection" class="hidden bg-white rounded-2xl border border-violet-200 shadow-sm p-4 sm:p-5">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
        <div>
          <h3 class="text-base font-bold text-slate-900">🛡 회원별 현황 (관리자)</h3>
          <p class="text-xs text-slate-500 mt-0.5">가입한 회원과 회원별 계약 건수입니다. "계약 보기"를 누르면 위 캘린더·목록·기간 조회가 해당 회원 기준으로 바뀝니다.</p>
        </div>
        <button onclick="setOwnerFilter('all'); window.scrollTo({top:0, behavior:'smooth'})" class="text-xs px-3 py-1.5 rounded-lg bg-violet-600 text-white hover:bg-violet-700">전체 계약 보기</button>
      </div>
      <div class="overflow-x-auto border border-slate-200 rounded-xl">
        <table class="min-w-full text-xs">
          <thead class="bg-slate-50 text-slate-600"><tr>
            <th class="px-3 py-2 text-left font-semibold">회원</th>
            <th class="px-3 py-2 text-left font-semibold">소속</th>
            <th class="px-3 py-2 text-left font-semibold">연락처</th>
            <th class="px-3 py-2 text-left font-semibold">신청일</th>
            <th class="px-3 py-2 text-left font-semibold">상태</th>
            <th class="px-3 py-2 text-right font-semibold">계약</th>
            <th class="px-3 py-2 text-right font-semibold">체결</th>
            <th class="px-3 py-2 text-right font-semibold">미체결</th>
            <th class="px-3 py-2 text-right font-semibold">D-14</th>
            <th class="px-3 py-2"></th>
          </tr></thead>
          <tbody id="membersBody" class="divide-y divide-slate-100"></tbody>
        </table>
      </div>
    </section>
  </main>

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

  <!-- 로그인 / 회원가입 게이트 -->
  <div id="gate" class="fixed inset-0 z-[60] bg-slate-50 flex items-center justify-center p-4 overflow-y-auto">
    <div class="w-full max-w-md bg-white rounded-2xl border border-slate-200 shadow-xl p-6">
      <div class="flex items-center gap-3 mb-4">
        <div class="w-10 h-10 rounded-xl bg-slate-900 text-white flex items-center justify-center text-lg">📅</div>
        <div>
          <h2 class="text-lg font-bold text-slate-900">보험 만기 관리</h2>
          <p class="text-xs text-slate-500">회원 전용 서비스</p>
        </div>
      </div>
      <div id="gateMsg" class="text-sm text-slate-600 py-6 text-center leading-relaxed">로그인 확인 중…</div>
      <form id="signupForm" class="hidden" onsubmit="submitSignup(event)">
        <div class="flex flex-col gap-3 text-sm">
          <p id="signupLead" class="text-xs text-slate-600 leading-relaxed"></p>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">이름 *</label>
            <input id="suName" required maxlength="40" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">소속 / 지점 (선택)</label>
            <input id="suOrg" maxlength="60" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">연락처 (선택)</label>
            <input id="suPhone" maxlength="30" placeholder="010-0000-0000" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-sm" />
          </div>
          <div class="flex items-center justify-end gap-2 pt-1">
            <button type="button" id="signupCancel" onclick="closeGate()" class="hidden px-4 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:bg-slate-100">취소</button>
            <button type="submit" id="signupSubmit" class="px-5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800">가입 신청</button>
          </div>
        </div>
      </form>
    </div>
  </div>


  <div id="confirmModal" class="hidden fixed inset-0 z-[70] bg-slate-900/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full shadow-xl p-5">
      <p id="confirmText" class="text-sm text-slate-800 whitespace-pre-line mb-4"></p>
      <div class="flex justify-end gap-2">
        <button id="confirmNo" class="px-4 py-2 rounded-xl text-xs font-semibold text-slate-600 hover:bg-slate-100">취소</button>
        <button id="confirmYes" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800">확인</button>
      </div>
    </div>
  </div>
  <div id="toast" class="hidden fixed left-1/2 -translate-x-1/2 z-[80] max-w-[90vw] bg-slate-900 text-white text-xs px-4 py-2.5 rounded-xl shadow-lg whitespace-pre-line" style="bottom: calc(env(safe-area-inset-bottom, 0px) + 1rem)"></div>

  <script>
    const POPUP_HIDE_KEY = 'insurance_urgent_popup_hide_date';

    let policies = [];                 // 화면에 올라온 전체 계약 (ownerId 포함, 메모리 전용)
    let byOwner = {};                  // { 회원id: [계약...] }
    let members = {};                  // { 회원id: {name, org, phone, createdAt} } (관리자만 전체 로드)
    let myId = null, myProfile = null, isAdmin = false;
    let ownerFilter = 'all';           // 관리자 조회 대상: 'all' | 회원id
    let db = null, userNs = null, dl = null;
    let alertsDone = false, loadingAll = false, refreshTimer = null;
    let approvals = {};                // { 회원id: {status, decidedAt, by} } 관리자만 기록
    let approvalState = 'pending', unsubApproval = null, entered = false, lastPending = 0;
    let currentDate = new Date();
    let viewMode = 'month';        // 'month' | 'week'
    let currentFilter = 'all';     // 'all' | 'auto' | 'general' | 'urgent'
    let statusFilter = 'all';      // 'all' | 'concluded' | 'pending'
    let bannerDismissed = false;
    let pendingImport = null;      // 엑셀 업로드 대기 데이터

    const SEG_ON = 'px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold';
    const SEG_OFF = 'px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition';

    const $ = (id) => document.getElementById(id);
    let toastTimer = null;
    function notify(msg) {
      const t = $('toast'); t.textContent = msg; t.classList.remove('hidden');
      clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.add('hidden'), 5000);
    }
    function askConfirm(msg) {
      return new Promise(res => {
        $('confirmText').textContent = msg;
        const m = $('confirmModal'); m.classList.remove('hidden');
        const done = v => { m.classList.add('hidden'); res(v); };
        $('confirmYes').onclick = () => done(true);
        $('confirmNo').onclick = () => done(false);
      });
    }

    /* ---------- 안전한 저장소 접근 ---------- */
    function lsGet(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
    function lsSet(k, v) { try { localStorage.setItem(k, v); } catch (e) { /* 저장 불가 환경 */ } }

    /* ---------- 날짜 유틸 ---------- */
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
      // 2/29 → 다음 해 3/1로 넘어가는 문제 방지 (2/28로 보정)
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

    /* ---------- 데이터 모델 ---------- */
    function normalizePolicy(p) {
      const id = String(p.id || '').replace(/[^\w-]/g, '') || newId();
      return {
        id,
        ownerId: String(p.ownerId || ''),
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


    /* =====================================================
       데이터 계층 (회원별 서버 저장)
       contracts/{회원id}/items/{계약id}  : 회원 본인 + 관리자만 접근
       members/{회원id}                    : 회원 본인 + 관리자만 접근
       ===================================================== */
    function rebuildPolicies() { policies = Object.values(byOwner).flat(); }
    function visible() {
      if (!isAdmin) return policies.filter(p => p.ownerId === myId);
      return ownerFilter === 'all' ? policies : policies.filter(p => p.ownerId === ownerFilter);
    }
    function ownerName(id) {
      if (id === myId) return (myProfile && myProfile.name) || '나';
      return (members[id] && members[id].name) || '(미등록 회원)';
    }
    function ownerChip(p) {
      return isAdmin ? `<span class="px-2 py-0.5 rounded-md text-[11px] bg-violet-100 text-violet-700 font-semibold">👤 ${escapeHtml(ownerName(p.ownerId))}</span>` : '';
    }
    function itemsCol(owner) { return db.collection(`contracts/${owner}/items`); }
    function docData(p) { const { ownerId, id, ...rest } = p; return rest; }
    function persist(p) { return itemsCol(p.ownerId).doc(p.id).set(docData(p)); }
    function removeRemote(p) { return itemsCol(p.ownerId).doc(p.id).delete(); }
    function fromSnap(owner, snap) {
      return snap.docs
        .map(d => normalizePolicy({ ...d.data(), id: d.id, ownerId: owner }))
        .filter(p => /^\d{4}-\d{2}-\d{2}$/.test(p.expiryDate || ''));
    }
    const sleep = (ms) => new Promise(r => setTimeout(r, ms));
    async function writeRetry(fn) {
      for (let i = 0; ; i++) {
        try { return await fn(); }
        catch (e) {
          const retryable = e && (e.code === 'resource_exhausted' || e.code === 'unavailable');
          if (!retryable || i >= 3) throw e;
          await sleep(600 + Math.random() * 600);
        }
      }
    }
    async function safeWrite(fn) {
      try { await writeRetry(fn); }
      catch (e) { notify('저장하지 못했습니다: ' + ((e && (e.message || e.code)) || '알 수 없는 오류') + '\n권한 또는 네트워크 상태를 확인한 뒤 다시 시도해 주세요.'); }
    }
    function removeLocal(p) {
      byOwner[p.ownerId] = (byOwner[p.ownerId] || []).filter(x => x.id !== p.id);
      rebuildPolicies();
    }
    async function addRecords(recs) {
      const mineKeys = new Set(policies.filter(p => p.ownerId === myId).map(dupKey));
      const fresh = [];
      for (const r of recs) {
        const rec = normalizePolicy({ ...r, id: newId(), ownerId: myId });
        const k = dupKey(rec);
        if (mineKeys.has(k)) continue;
        mineKeys.add(k);
        fresh.push(rec);
      }
      (byOwner[myId] = byOwner[myId] || []).push(...fresh);
      rebuildPolicies();
      renderAll();
      let failed = 0;
      for (let i = 0; i < fresh.length; i += 8) {
        const res = await Promise.allSettled(fresh.slice(i, i + 8).map(r => writeRetry(() => persist(r))));
        failed += res.filter(x => x.status === 'rejected').length;
      }
      return { added: fresh.length - failed, skipped: recs.length - fresh.length, failed };
    }

    /* ---------- 내 계약 실시간 구독 ---------- */
    function subscribeMine() {
      let first = true;
      itemsCol(myId).onSnapshot(snap => {
        byOwner[myId] = fromSnap(myId, snap);
        rebuildPolicies();
        renderAll();
        if (first) {
          first = false;
          if (!isAdmin) triggerAlertsOnce();
        }
      }, err => {
        $('upcomingList').innerHTML = `<div class="text-center py-10 text-xs text-rose-600">데이터를 불러오지 못했습니다 (${escapeHtml(err && (err.message || err.code) || '')})</div>`;
      });
    }
    function triggerAlertsOnce() {
      if (alertsDone) return;
      alertsDone = true;
      setTimeout(() => checkUrgentAlerts(false), 300);
    }

    /* ---------- 관리자: 전체 회원 계약 로드 ---------- */
    async function loadAll(manual) {
      if (!isAdmin || loadingAll) return;
      loadingAll = true;
      try {
        const [ms, as] = await Promise.all([db.collection('members').get(), db.collection('approvals').get()]);
        const next = {};
        ms.docs.forEach(d => { next[d.id] = d.data(); });
        members = next;
        const nextA = {};
        as.docs.forEach(d => { nextA[d.id] = d.data(); });
        approvals = nextA;
        const ids = Object.keys(members).filter(id => id !== myId && isApproved(id));
        for (let i = 0; i < ids.length; i += 5) {
          await Promise.all(ids.slice(i, i + 5).map(async id => {
            const snap = await writeRetry(() => itemsCol(id).get());
            byOwner[id] = fromSnap(id, snap);
          }));
        }
        Object.keys(byOwner).forEach(id => { if (id !== myId && !(members[id] && isApproved(id))) delete byOwner[id]; });
        rebuildPolicies();
        renderOwnerFilter();
        renderMembers();
        renderPending();
        renderAll();
        const pc = pendingIds().length;
        if (pc > lastPending) notify(`가입 승인 대기 ${pc}건이 있습니다.`);
        lastPending = pc;
        const t = new Date();
        $('lastRefresh').textContent = `마지막 갱신 ${pad(t.getHours())}:${pad(t.getMinutes())}:${pad(t.getSeconds())}`;
        triggerAlertsOnce();
      } catch (e) {
        if (manual) notify('회원 데이터를 불러오지 못했습니다: ' + ((e && (e.message || e.code)) || ''));
      } finally { loadingAll = false; }
    }
    function renderOwnerFilter() {
      const sel = $('ownerFilter');
      const opts = [['all', '전체 회원 계약'], [myId, '내 계약']];
      Object.keys(members).filter(id => id !== myId && isApproved(id))
        .sort((a, b) => ownerName(a).localeCompare(ownerName(b), 'ko'))
        .forEach(id => opts.push([id, ownerName(id)]));
      sel.innerHTML = '';
      opts.forEach(([v, label]) => {
        const o = document.createElement('option');
        o.value = v; o.textContent = label;
        sel.appendChild(o);
      });
      if (!opts.some(o => o[0] === ownerFilter)) ownerFilter = 'all';
      sel.value = ownerFilter;
    }
    function setOwnerFilter(v) {
      ownerFilter = v;
      if ($('ownerFilter').value !== v) $('ownerFilter').value = v;
      renderAll();
    }
    function viewMember(id) {
      setOwnerFilter(id);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }
    function isApproved(id) { return id === myId || (approvals[id] && approvals[id].status === 'approved'); }
    function statusOf(id) { return id === myId ? 'approved' : ((approvals[id] && approvals[id].status) || 'pending'); }
    function pendingIds() { return Object.keys(members).filter(id => id !== myId && statusOf(id) === 'pending'); }
    const STATUS_LABEL = { approved: ['승인', 'bg-emerald-100 text-emerald-700'], pending: ['대기', 'bg-amber-100 text-amber-800'], rejected: ['거절', 'bg-rose-100 text-rose-700'] };

    function renderMembers() {
      const ids = Object.keys(members).sort((a, b) => ownerName(a).localeCompare(ownerName(b), 'ko'));
      $('membersBody').innerHTML = ids.length ? ids.map(id => {
        const m = members[id] || {};
        const st = statusOf(id);
        const list = st === 'approved' ? (byOwner[id] || []) : [];
        const done = list.filter(p => p.status === 'concluded').length;
        const urg = list.filter(isUrgent).length;
        const [stText, stCls] = STATUS_LABEL[st] || STATUS_LABEL.pending;
        const eid = escapeHtml(id);
        let actions = '';
        if (id !== myId) {
          if (st === 'approved') actions = `<button onclick="viewMember('${eid}')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-violet-50 text-violet-700 hover:bg-violet-100">계약 보기</button> <button onclick="decide('${eid}','rejected')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium text-rose-600 hover:bg-rose-50">승인 취소</button>`;
          else actions = `<button onclick="decide('${eid}','approved')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-700 hover:bg-emerald-100">승인</button>` + (st === 'pending' ? ` <button onclick="decide('${eid}','rejected')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium text-rose-600 hover:bg-rose-50">거절</button>` : '');
        } else actions = `<button onclick="viewMember('${eid}')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-violet-50 text-violet-700 hover:bg-violet-100">계약 보기</button>`;
        return `<tr class="hover:bg-slate-50">
          <td class="px-3 py-2 font-semibold text-slate-900 whitespace-nowrap">${escapeHtml(m.name || '(이름 없음)')}${id === myId ? ' <span class="text-[10px] text-violet-600">(나)</span>' : ''}</td>
          <td class="px-3 py-2">${escapeHtml(m.org || '')}</td>
          <td class="px-3 py-2 whitespace-nowrap">${escapeHtml(m.phone || '')}</td>
          <td class="px-3 py-2 whitespace-nowrap text-slate-500">${escapeHtml(m.createdAt || '')}</td>
          <td class="px-3 py-2 whitespace-nowrap"><span class="px-2 py-0.5 rounded-md text-[11px] font-semibold ${stCls}">${stText}</span></td>
          <td class="px-3 py-2 text-right">${st === 'approved' ? list.length : '-'}</td>
          <td class="px-3 py-2 text-right text-violet-700">${st === 'approved' ? done : '-'}</td>
          <td class="px-3 py-2 text-right">${st === 'approved' ? list.length - done : '-'}</td>
          <td class="px-3 py-2 text-right ${urg ? 'text-amber-600 font-bold' : 'text-slate-400'}">${st === 'approved' ? urg : '-'}</td>
          <td class="px-3 py-2 text-right whitespace-nowrap">${actions}</td>
        </tr>`;
      }).join('') : `<tr><td colspan="10" class="px-3 py-8 text-center text-slate-400">가입 신청한 회원이 없습니다.</td></tr>`;
    }

    function renderPending() {
      const ids = pendingIds();
      $('pendingSection').classList.toggle('hidden', ids.length === 0);
      $('pendingCount').textContent = ids.length ? `(${ids.length}건)` : '';
      $('pendingList').innerHTML = ids.map(id => {
        const m = members[id] || {};
        const eid = escapeHtml(id);
        return `<div class="bg-white border border-amber-200 rounded-xl px-3 py-2.5 flex flex-wrap items-center justify-between gap-2">
          <div class="min-w-0">
            <p class="text-sm font-bold text-slate-900">${escapeHtml(m.name || '(이름 없음)')}</p>
            <p class="text-xs text-slate-600">${escapeHtml([m.org, m.phone].filter(Boolean).join(' · ') || '추가 정보 없음')} · 신청일 ${escapeHtml(m.createdAt || '')}</p>
          </div>
          <div class="flex gap-1.5">
            <button onclick="decide('${eid}','approved')" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-emerald-600 text-white hover:bg-emerald-700">승인</button>
            <button onclick="decide('${eid}','rejected')" class="px-3 py-1.5 rounded-lg text-xs font-medium text-rose-600 border border-rose-200 hover:bg-rose-50">거절</button>
          </div>
        </div>`;
      }).join('');
    }

    async function decide(id, status) {
      if (!isAdmin || id === myId) return;
      const rec = { status, decidedAt: toDateStr(new Date()), by: myId };
      try {
        await writeRetry(() => db.doc(`approvals/${id}`).set(rec));
      } catch (e) {
        notify('처리하지 못했습니다: ' + ((e && (e.message || e.code)) || ''));
        return;
      }
      approvals[id] = rec;
      if (status === 'approved') {
        try { byOwner[id] = fromSnap(id, await writeRetry(() => itemsCol(id).get())); } catch (e) { byOwner[id] = []; }
      } else {
        delete byOwner[id];
      }
      lastPending = pendingIds().length;
      rebuildPolicies();
      renderOwnerFilter();
      renderMembers();
      renderPending();
      renderAll();
      notify(`${ownerName(id)}님을 ${status === 'approved' ? '승인' : '거절 처리'}했습니다.`);
    }

    /* =====================================================
       로그인 / 회원가입
       (로그인은 claude.ai 계정으로 자동 처리, 가입은 회원 정보 등록)
       ===================================================== */
    function gateMessage(text) {
      $('gate').classList.remove('hidden');
      $('signupForm').classList.add('hidden');
      $('gateMsg').classList.remove('hidden');
      $('gateMsg').textContent = text;
    }
    function gateBlocked(title, detail) {
      $('gate').classList.remove('hidden');
      $('signupForm').classList.add('hidden');
      const box = $('gateMsg');
      box.classList.remove('hidden');
      box.innerHTML = '';
      const h = document.createElement('p'); h.className = 'font-bold text-slate-900 mb-2'; h.textContent = title;
      const d = document.createElement('p'); d.className = 'text-xs text-slate-600'; d.textContent = detail;
      box.append(h, d);
    }
    function showSignup(editing, prefillName) {
      $('gate').classList.remove('hidden');
      $('gateMsg').classList.add('hidden');
      $('signupForm').classList.remove('hidden');
      $('signupLead').textContent = editing
        ? '회원 정보를 수정합니다.'
        : '회원 정보를 입력하고 가입을 신청하면, 관리자가 승인한 뒤 이용할 수 있습니다. 승인 결과는 이 화면에서 자동으로 확인됩니다.';
      $('signupSubmit').textContent = editing ? '저장' : '가입 신청';
      $('signupCancel').classList.toggle('hidden', !editing);
      $('suName').value = (myProfile && myProfile.name) || prefillName || '';
      $('suOrg').value = (myProfile && myProfile.org) || '';
      $('suPhone').value = (myProfile && myProfile.phone) || '';
    }
    function closeGate() {
      if (!isAdmin && myProfile && approvalState !== 'approved') { showApprovalGate(approvalState); return; }
      $('gate').classList.add('hidden');
    }
    function showApprovalGate(st) {
      $('gate').classList.remove('hidden');
      $('signupForm').classList.add('hidden');
      const box = $('gateMsg');
      box.classList.remove('hidden');
      box.innerHTML = '';
      const h = document.createElement('p'); h.className = 'font-bold text-slate-900 mb-2';
      const d = document.createElement('p'); d.className = 'text-xs text-slate-600 leading-relaxed mb-4';
      if (st === 'rejected') {
        h.textContent = '가입이 승인되지 않았습니다';
        d.textContent = '관리자에게 문의해 주세요. 정보를 수정한 뒤 다시 승인을 요청할 수도 있습니다.';
      } else {
        h.textContent = '가입 승인 대기 중';
        d.textContent = `${(myProfile && myProfile.name) || ''}님의 가입 신청이 접수되었습니다. 관리자가 승인하면 이 화면이 자동으로 바뀌고 바로 이용할 수 있습니다.`;
      }
      const b = document.createElement('button');
      b.className = 'px-4 py-2 rounded-xl text-xs font-semibold border border-slate-200 text-slate-700 hover:bg-slate-50';
      b.textContent = '내 정보 수정';
      b.onclick = openProfileEdit;
      box.append(h, d, b);
    }
    function afterProfile() {
      if (isAdmin) { approvalState = 'approved'; enterApp(); return; }
      gateMessage('승인 상태 확인 중…');
      if (unsubApproval) unsubApproval();
      unsubApproval = db.doc(`approvals/${myId}`).onSnapshot(snap => {
        approvalState = snap.exists ? (snap.data().status || 'pending') : 'pending';
        if (approvalState === 'approved') { if (!entered) enterApp(); else closeGate(); }
        else showApprovalGate(approvalState);
      }, err => gateBlocked('승인 상태를 확인하지 못했습니다', (err && (err.message || err.code)) || '잠시 후 다시 시도해 주세요.'));
    }
    function openProfileEdit() { showSignup(true); }

    async function submitSignup(e) {
      e.preventDefault();
      const btn = $('signupSubmit');
      const name = $('suName').value.trim();
      if (!name) return;
      const wasNew = !myProfile;
      const data = {
        name,
        org: $('suOrg').value.trim(),
        phone: $('suPhone').value.trim(),
        createdAt: (myProfile && myProfile.createdAt) || toDateStr(new Date())
      };
      btn.disabled = true;
      try {
        await writeRetry(() => db.doc(`members/${myId}`).set(data));
        myProfile = data;
        if (wasNew) afterProfile(); else { closeGate(); updateUserChip(); if (isAdmin) { members[myId] = data; renderOwnerFilter(); renderMembers(); } renderAll(); }
      } catch (err) {
        notify('저장하지 못했습니다: ' + ((err && (err.message || err.code)) || '') + '\n공유 링크의 권한이 "기여자(Contributor)" 이상인지 확인해 주세요.');
      } finally { btn.disabled = false; }
    }

    function updateUserChip() {
      const chip = $('userChip');
      chip.classList.remove('hidden'); chip.classList.add('flex');
      const badge = $('userRoleBadge');
      badge.textContent = isAdmin ? '관리자' : '회원';
      badge.className = 'px-1.5 py-0.5 rounded text-[10px] font-bold ' + (isAdmin ? 'bg-violet-600 text-white' : 'bg-slate-200 text-slate-700');
      $('userNameText').textContent = (myProfile && myProfile.name) || '';
    }

    function enterApp() {
      if (entered) return;
      entered = true;
      closeGate();
      updateUserChip();
      if (isAdmin) {
        members[myId] = myProfile;
        const bar = $('adminBar'); bar.classList.remove('hidden'); bar.classList.add('flex');
        $('adminSection').classList.remove('hidden');
        $('thOwner').classList.remove('hidden');
        renderOwnerFilter();
        renderMembers();
        renderPending();
        loadAll(false);
        refreshTimer = setInterval(() => { if (!document.hidden) loadAll(false); }, 120000);
      }
      subscribeMine();
      renderAll();
    }

    async function boot() {
      gateMessage('로그인 확인 중…');
      if (typeof claude === 'undefined') {
        gateBlocked('아티팩트로 열어주세요', '이 페이지는 claude.ai 에서 공유받은 링크로 접속해야 로그인과 데이터 저장이 동작합니다.');
        return;
      }
      const slow = setTimeout(() => gateMessage('연결이 지연되고 있습니다. claude.ai에 로그인되어 있는지, 공유 링크로 열었는지 확인해 주세요.'), 10000);
      try {
        db = await claude.use('db');
        userNs = await claude.use('user');
        dl = await claude.use('downloads');
      } finally { clearTimeout(slow); }
      if (!db || !userNs) {
        gateBlocked('로그인이 필요합니다', 'claude.ai에 로그인한 뒤, 관리자에게 받은 공유 링크로 다시 접속해 주세요.');
        return;
      }
      const me = await userNs.me();
      myId = me.id;
      if (!myId) {
        gateBlocked('계정을 확인할 수 없습니다', 'claude.ai 계정으로 로그인한 상태에서 공유 링크로 접속해 주세요.');
        return;
      }
      isAdmin = await userNs.canEdit();
      if ((await userNs.can('data.write')) === false) {
        gateBlocked('사용 권한이 없습니다', '관리자에게 이 링크의 권한을 "기여자(Contributor)" 이상으로 설정해 달라고 요청해 주세요.');
        return;
      }
      try {
        const snap = await db.doc(`members/${myId}`).get();
        if (snap.exists) { myProfile = snap.data(); afterProfile(); }
        else showSignup(false, me.name);
      } catch (e) {
        gateBlocked('데이터를 불러오지 못했습니다', (e && (e.message || e.code)) || '잠시 후 다시 시도해 주세요.');
      }
    }

    function saveWorkbook(wb, filename) {
      const buf = XLSX.write(wb, { bookType: 'xlsx', type: 'array' });
      downloadBlob(new Blob([buf], { type: 'application/octet-stream' }), filename);
    }

    function isUrgent(p) { return p.status !== 'concluded' && getDDay(p.expiryDate) <= 14; }
    const byExpiry = (a, b) => a.expiryDate.localeCompare(b.expiryDate);

    function formatDDayBadge(p) {
      if (p.status === 'concluded') return { text: '체결 완료', cls: 'bg-violet-100 text-violet-700 border-violet-200' };
      const dDay = getDDay(p.expiryDate);
      if (dDay < 0) return { text: `만기경과 D+${Math.abs(dDay)}`, cls: 'bg-rose-100 text-rose-700 border-rose-200' };
      if (dDay === 0) return { text: '오늘 만기 (D-Day)', cls: 'bg-rose-600 text-white border-rose-600' };
      if (dDay <= 14) return { text: `D-${dDay} (2주 이내)`, cls: 'bg-amber-100 text-amber-800 border-amber-300 font-bold' };
      return { text: `D-${dDay}`, cls: 'bg-slate-100 text-slate-600 border-slate-200' };
    }

    /* ---------- 필터 ---------- */
    function getFilteredPolicies() {
      const keyword = ($('searchInput')?.value || '').trim().toLowerCase();
      return visible().filter(p => {
        if (currentFilter === 'auto' && p.category !== 'auto') return false;
        if (currentFilter === 'general' && p.category !== 'general') return false;
        if (currentFilter === 'urgent' && !isUrgent(p)) return false;
        if (statusFilter !== 'all' && p.status !== statusFilter) return false;
        if (keyword) {
          const hay = `${p.holderName} ${p.targetInfo} ${p.insurer} ${p.policyNo} ${p.memo}`.toLowerCase();
          if (!hay.includes(keyword)) return false;
        }
        return true;
      }).sort(byExpiry);
    }

    /* ---------- 상단 통계 / 배너 ---------- */
    function updateStatsAndAlerts() {
      const urgentList = visible().filter(isUrgent).sort(byExpiry);
      const vis = visible();
      const totalPremium = vis.reduce((acc, p) => acc + (Number(p.premium) || 0), 0);
      const concluded = vis.filter(p => p.status === 'concluded').length;

      $('statTotal').textContent = vis.length;
      $('statTotalPremium').textContent = totalPremium ? `${totalPremium.toLocaleString()}원` : '';
      $('statUrgent').textContent = urgentList.length;
      $('statAuto').textContent = vis.filter(p => p.category === 'auto').length;
      $('statGeneral').textContent = vis.filter(p => p.category === 'general').length;
      $('statConcluded').textContent = concluded;
      $('statPending').textContent = vis.length - concluded;

      const banner = $('urgentBanner');
      const chips = $('urgentBannerChips');
      if (urgentList.length > 0 && !bannerDismissed) {
        banner.classList.remove('hidden');
        $('urgentBannerTitle').textContent = `만기 2주(14일) 이내 미체결 계약이 ${urgentList.length}건 있습니다.`;
        chips.innerHTML = urgentList.map(p => {
          const d = getDDay(p.expiryDate);
          const dLabel = d < 0 ? `D+${Math.abs(d)}` : (d === 0 ? 'D-Day' : `D-${d}`);
          return `<span onclick="openFormModal('${p.id}')" class="cursor-pointer inline-flex items-center gap-1 px-2 py-0.5 rounded-md text-xs bg-white border border-amber-300 text-amber-950 hover:bg-amber-100 transition">
            <span class="font-bold text-amber-700">[${dLabel}]</span>
            <span>${p.category === 'auto' ? '자동차' : '일반'} · ${escapeHtml(p.holderName)} (${escapeHtml(p.targetInfo)})${isAdmin ? ' · 👤' + escapeHtml(ownerName(p.ownerId)) : ''}</span>
          </span>`;
        }).join('');
      } else {
        banner.classList.add('hidden');
      }
    }
    function dismissBanner() { bannerDismissed = true; $('urgentBanner').classList.add('hidden'); }

    /* ---------- 캘린더 ---------- */
    function renderCalendar() {
      const container = $('calendarDays');
      container.innerHTML = '';
      const filtered = getFilteredPolicies();
      const todayStr = toDateStr(new Date());

      let startDate, totalDays;
      if (viewMode === 'month') {
        const year = currentDate.getFullYear();
        const month = currentDate.getMonth();
        $('calendarTitle').textContent = `${year}년 ${month + 1}월`;
        const firstDay = new Date(year, month, 1);
        startDate = new Date(year, month, 1 - firstDay.getDay());
        totalDays = 42;
      } else {
        startDate = new Date(currentDate);
        startDate.setDate(currentDate.getDate() - currentDate.getDay());
        const endDate = new Date(startDate);
        endDate.setDate(startDate.getDate() + 6);
        $('calendarTitle').textContent = `${startDate.getMonth() + 1}월 ${startDate.getDate()}일 ~ ${endDate.getMonth() + 1}월 ${endDate.getDate()}일`;
        totalDays = 7;
      }

      for (let i = 0; i < totalDays; i++) {
        const cellDate = new Date(startDate);
        cellDate.setDate(startDate.getDate() + i);
        const cellStr = toDateStr(cellDate);
        const isCurrentMonth = cellDate.getMonth() === currentDate.getMonth();
        const isToday = cellStr === todayStr;
        const dow = cellDate.getDay();
        const dayPolicies = filtered.filter(p => p.expiryDate === cellStr);

        const cell = document.createElement('div');
        cell.className = `min-h-[96px] sm:min-h-[112px] p-1.5 flex flex-col gap-1 cursor-pointer transition hover:bg-slate-50/80 ${
          viewMode === 'month' && !isCurrentMonth ? 'bg-slate-50/60 text-slate-400' : 'bg-white'
        }`;
        cell.onclick = () => openDayModal(cellStr);

        const dateNumCls = isToday
          ? 'w-6 h-6 rounded-full bg-slate-900 text-white font-bold flex items-center justify-center text-xs'
          : `text-xs font-semibold px-1 ${dow === 0 ? 'text-rose-500' : dow === 6 ? 'text-blue-500' : ''}`;

        let itemsHtml = dayPolicies.slice(0, 3).map(p => {
          const done = p.status === 'concluded';
          const urgent = isUrgent(p);
          const badgeCls = done
            ? 'bg-slate-100 text-slate-500 border-slate-200'
            : p.category === 'auto'
              ? 'bg-blue-50 text-blue-800 border-blue-200'
              : 'bg-emerald-50 text-emerald-800 border-emerald-200';
          return `<div class="px-1.5 py-0.5 rounded border text-[11px] truncate flex items-center gap-1 ${badgeCls} ${urgent ? 'ring-1 ring-amber-400' : ''}">
            ${done ? '<span class="text-violet-600 font-bold">✓</span>' : (urgent ? '<span class="text-amber-600 font-bold">!</span>' : '')}
            <span class="font-semibold">${p.category === 'auto' ? '차' : '일'}</span>
            <span class="truncate ${done ? 'line-through' : ''}">${escapeHtml(p.holderName)}</span>
          </div>`;
        }).join('');

        if (dayPolicies.length > 3) {
          itemsHtml += `<div class="text-[10px] font-semibold text-slate-500 px-1">+${dayPolicies.length - 3}건 더보기</div>`;
        }

        cell.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="${dateNumCls}">${cellDate.getDate()}</span>
            ${dayPolicies.length > 0 ? `<span class="text-[10px] font-bold text-slate-400">${dayPolicies.length}건</span>` : ''}
          </div>
          <div class="flex flex-col gap-1 mt-0.5">${itemsHtml}</div>`;
        container.appendChild(cell);
      }
    }

    /* ---------- 우측 리스트 ---------- */
    function statusBtnHtml(p) {
      return p.status === 'concluded'
        ? `<button onclick="setStatus('${p.id}','pending')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium bg-slate-100 text-slate-600 hover:bg-slate-200 transition">미체결로 변경</button>`
        : `<button onclick="setStatus('${p.id}','concluded')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-violet-50 text-violet-700 hover:bg-violet-100 transition">체결 처리</button>`;
    }

    function renderUpcomingList() {
      const listEl = $('upcomingList');
      const filtered = getFilteredPolicies();

      if (filtered.length === 0) {
        listEl.innerHTML = `<div class="text-center py-10 text-xs text-slate-400">조건에 맞는 만기 일정이 없습니다.<br/><b>+ 만기 일정 등록</b> 또는 <b>엑셀 업로드</b>로 추가해 보세요.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(p => {
        const badge = formatDDayBadge(p);
        const isAuto = p.category === 'auto';
        const urgent = isUrgent(p);
        return `
          <div class="p-3 rounded-xl border ${urgent ? 'border-amber-300 bg-amber-50/20' : 'border-slate-200 bg-white'} hover:border-slate-300 transition flex flex-col gap-2">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold ${isAuto ? 'bg-blue-100 text-blue-700' : 'bg-emerald-100 text-emerald-700'}">${isAuto ? '🚗 자동차' : '🏢 일반'}</span>
                <span class="px-2 py-0.5 rounded-md text-[11px] border ${badge.cls}">${badge.text}</span>
                ${ownerChip(p)}
              </div>
              <span class="text-xs font-semibold text-slate-500 shrink-0">${escapeHtml(p.expiryDate)}</span>
            </div>
            <div>
              <p class="text-sm font-bold text-slate-900">${escapeHtml(p.holderName)} <span class="text-xs font-normal text-slate-500">· ${escapeHtml(p.insurer)}</span></p>
              <p class="text-xs text-slate-600 mt-0.5">${escapeHtml(p.targetInfo)}${p.premium ? ` · ${Number(p.premium).toLocaleString()}원` : ''}</p>
              ${p.status === 'pending' && p.statusNote ? `<p class="text-[11px] text-rose-600 mt-1">미체결 사유: ${escapeHtml(p.statusNote)}</p>` : ''}
              ${p.memo ? `<p class="text-[11px] text-slate-500 mt-1 bg-slate-50 px-2 py-1 rounded-lg">${escapeHtml(p.memo)}</p>` : ''}
            </div>
            <div class="flex items-center justify-end gap-1.5 pt-1 border-t border-slate-100 flex-wrap">
              ${statusBtnHtml(p)}
              <button onclick="renewOneYear('${p.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition" title="만기일을 1년 뒤로 연장하고 미체결로 초기화">갱신(+1년)</button>
              <button onclick="openFormModal('${p.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium bg-slate-100 text-slate-700 hover:bg-slate-200 transition">수정</button>
              <button onclick="deletePolicy('${p.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium text-rose-600 hover:bg-rose-50 transition">삭제</button>
            </div>
          </div>`;
      }).join('');
    }

    function renderAll() {
      updateStatsAndAlerts();
      renderCalendar();
      renderUpcomingList();
      renderPeriod();
    }

    /* ---------- 필터 / 뷰 ---------- */
    function setSeg(prefix, ids, active) {
      ids.forEach(id => { const b = $(`${prefix}-${id}`); if (b) b.className = id === active ? SEG_ON : SEG_OFF; });
    }
    function setFilter(f) {
      currentFilter = f;
      setSeg('filter', ['all', 'auto', 'general', 'urgent'], f);
      renderAll();
    }
    function setStatusFilter(f) {
      statusFilter = f;
      setSeg('sfilter', ['all', 'concluded', 'pending'], f);
      renderAll();
    }
    function setViewMode(mode) {
      viewMode = mode;
      setSeg('view', ['month', 'week'], mode);
      renderCalendar();
    }
    function movePeriod(delta) {
      if (viewMode === 'month') {
        // 31일에서 월 이동 시 건너뛰는 문제 방지: 1일 기준으로 이동
        currentDate = new Date(currentDate.getFullYear(), currentDate.getMonth() + delta, 1);
      } else {
        const d = new Date(currentDate);
        d.setDate(d.getDate() + delta * 7);
        currentDate = d;
      }
      renderCalendar();
    }
    function goToday() { currentDate = new Date(); renderCalendar(); }

    /* ---------- 등록 / 수정 ---------- */
    function toggleTargetPlaceholder() {
      const cat = document.querySelector('input[name="category"]:checked').value;
      if (cat === 'auto') {
        $('targetLabel').textContent = '차량번호 / 차종 *';
        $('targetInfo').placeholder = '예: 12가3456 (그랜저)';
      } else {
        $('targetLabel').textContent = '보종 · 목적물 *';
        $('targetInfo').placeholder = '예: 화재보험 · 본사 공장';
      }
    }

    function openFormModal(id = null, presetDate = null) {
      $('policyForm').reset();
      $('policyId').value = '';

      if (id) {
        const p = policies.find(item => item.id === id);
        if (!p) return;
        $('formModalTitle').textContent = '보험 만기 일정 수정';
        $('policyId').value = p.id;
        document.querySelector(`input[name="category"][value="${p.category}"]`).checked = true;
        document.querySelector(`input[name="status"][value="${p.status}"]`).checked = true;
        $('holderName').value = p.holderName;
        $('targetInfo').value = p.targetInfo;
        $('insurer').value = p.insurer;
        $('policyNo').value = p.policyNo;
        $('startDate').value = p.startDate;
        $('expiryDate').value = p.expiryDate;
        $('premium').value = p.premium || '';
        $('statusNote').value = p.statusNote;
        $('memo').value = p.memo;
      } else {
        $('formModalTitle').textContent = '새 보험 만기 등록';
        $('expiryDate').value = presetDate || toDateStr(new Date());
      }
      toggleTargetPlaceholder();
      $('formModal').classList.remove('hidden');
    }
    function closeFormModal() { $('formModal').classList.add('hidden'); }

    async function savePolicy(e) {
      e.preventDefault();
      const id = $('policyId').value;
      const existing = id ? policies.find(p => p.id === id) : null;
      const status = document.querySelector('input[name="status"]:checked').value;
      const data = normalizePolicy({
        id: id || newId(),
        ownerId: existing ? existing.ownerId : myId,
        category: document.querySelector('input[name="category"]:checked').value,
        holderName: $('holderName').value.trim(),
        targetInfo: $('targetInfo').value.trim(),
        insurer: $('insurer').value.trim(),
        policyNo: $('policyNo').value.trim(),
        startDate: $('startDate').value,
        expiryDate: $('expiryDate').value,
        premium: $('premium').value ? Number($('premium').value) : 0,
        memo: $('memo').value.trim(),
        status,
        statusDate: status === 'concluded' ? ((existing && existing.status === 'concluded' && existing.statusDate) || toDateStr(new Date())) : '',
        statusNote: $('statusNote').value.trim()
      });

      const arr = byOwner[data.ownerId] || (byOwner[data.ownerId] = []);
      const idx = arr.findIndex(x => x.id === data.id);
      if (idx > -1) arr[idx] = data; else arr.push(data);
      rebuildPolicies();
      closeFormModal();
      renderAll();
      await safeWrite(() => persist(data));
    }

    async function deletePolicy(id) {
      if (!(await askConfirm('해당 만기 일정을 삭제하시겠습니까?'))) return;
      const target = policies.find(p => p.id === id);
      if (!target) return;
      removeLocal(target);
      renderAll();
      refreshOpenModals();
      safeWrite(() => removeRemote(target));
    }

    function setStatus(id, status) {
      const p = policies.find(item => item.id === id);
      if (!p) return;
      p.status = status;
      p.statusDate = status === 'concluded' ? toDateStr(new Date()) : '';
      renderAll();
      refreshOpenModals();
      safeWrite(() => persist(p));
    }

    function refreshOpenModals() {
      if (!$('urgentModal').classList.contains('hidden')) fillUrgentModal();
      if (!$('dayModal').classList.contains('hidden') && $('dayModal').dataset.date) openDayModal($('dayModal').dataset.date);
    }

    async function renewOneYear(id) {
      const p = policies.find(item => item.id === id);
      if (!p) return;
      const nextStr = addYearsSafe(p.expiryDate, 1);
      if (await askConfirm(`[${p.holderName} - ${p.targetInfo}]\n만기일을 1년 뒤(${nextStr})로 갱신 연장하고, 체결 여부를 '미체결'로 초기화합니다.\n진행하시겠습니까?`)) {
        p.startDate = p.expiryDate;
        p.expiryDate = nextStr;
        p.status = 'pending';
        p.statusDate = '';
        p.statusNote = '';
        renderAll();
        safeWrite(() => persist(p));
      }
    }

    /* ---------- 날짜별 상세 모달 ---------- */
    function openDayModal(dateStr) {
      const dayPolicies = visible().filter(p => p.expiryDate === dateStr);
      const d = parseLocalDate(dateStr);
      $('dayModal').dataset.date = dateStr;
      $('dayModalTitle').textContent = `${d.getFullYear()}년 ${d.getMonth() + 1}월 ${d.getDate()}일 만기 내역`;

      const listEl = $('dayModalList');
      if (dayPolicies.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-6">이 날짜에 만기 예정인 보험이 없습니다.</p>`;
      } else {
        listEl.innerHTML = dayPolicies.map(p => {
          const isAuto = p.category === 'auto';
          return `<div class="p-3 rounded-xl border border-slate-200 flex items-center justify-between gap-2">
            <div class="min-w-0">
              <span class="text-[11px] font-bold ${isAuto ? 'text-blue-600' : 'text-emerald-600'}">${isAuto ? '🚗 자동차보험' : '🏢 일반보험'}</span>
              <span class="ml-1 text-[11px] font-semibold ${p.status === 'concluded' ? 'text-violet-600' : 'text-slate-500'}">${p.status === 'concluded' ? '· 체결' : '· 미체결'}</span>
              <p class="text-sm font-bold text-slate-900 truncate">${escapeHtml(p.holderName)} (${escapeHtml(p.insurer)})</p>
              ${isAdmin ? `<p class="text-[11px] text-violet-700">👤 ${escapeHtml(ownerName(p.ownerId))}</p>` : ''}
              <p class="text-xs text-slate-600 truncate">${escapeHtml(p.targetInfo)}</p>
            </div>
            <div class="flex flex-col gap-1 shrink-0">
              ${statusBtnHtml(p)}
              <button onclick="closeDayModal(); openFormModal('${p.id}')" class="px-3 py-1 rounded-lg text-[11px] font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">수정</button>
            </div>
          </div>`;
        }).join('');
      }

      $('dayModalAddBtn').onclick = () => { closeDayModal(); openFormModal(null, dateStr); };
      $('dayModal').classList.remove('hidden');
    }
    function closeDayModal() { $('dayModal').classList.add('hidden'); }

    /* ---------- 만기 2주 전 팝업 ---------- */
    function fillUrgentModal() {
      const urgentList = visible().filter(isUrgent).sort(byExpiry);
      if (urgentList.length === 0) { $('urgentModal').classList.add('hidden'); return false; }
      $('urgentModalList').innerHTML = urgentList.map(p => {
        const badge = formatDDayBadge(p);
        return `<div class="p-3 rounded-xl border border-amber-200 bg-amber-50/40 flex items-center justify-between gap-2">
          <div class="min-w-0">
            <div class="flex items-center gap-1.5 mb-1">
              <span class="text-[11px] font-bold ${p.category === 'auto' ? 'text-blue-700' : 'text-emerald-700'}">${p.category === 'auto' ? '🚗 자동차' : '🏢 일반'}</span>
              <span class="px-1.5 py-0.5 rounded text-[10px] border ${badge.cls}">${badge.text}</span>
            </div>
            <p class="text-sm font-bold text-slate-900 truncate">${escapeHtml(p.holderName)} · ${escapeHtml(p.targetInfo)}</p>
            <p class="text-xs text-slate-600">${escapeHtml(p.insurer)} · 만기일: <b>${escapeHtml(p.expiryDate)}</b></p>
          </div>
          <div class="flex flex-col gap-1 shrink-0">
            <button onclick="setStatus('${p.id}','concluded')" class="px-3 py-1 rounded-lg text-[11px] font-semibold bg-violet-50 text-violet-700 hover:bg-violet-100">체결 처리</button>
            <button onclick="closeUrgentModal(); openFormModal('${p.id}')" class="px-3 py-1 rounded-lg text-[11px] font-semibold bg-white border border-amber-300 text-amber-900 hover:bg-amber-100">상세</button>
          </div>
        </div>`;
      }).join('');
      $('urgentModal').classList.remove('hidden');
      return true;
    }

    function checkUrgentAlerts(forceOpen = false) {
      const urgentList = visible().filter(isUrgent).sort(byExpiry);
      if (urgentList.length === 0) return;

      if ('Notification' in window && Notification.permission === 'granted') {
        let notified = null;
        try { notified = sessionStorage.getItem('urgent_notified'); } catch (e) { /* ignore */ }
        if (!notified) {
          new Notification(`⏰ 보험 만기 2주 이내 미체결 (${urgentList.length}건)`, {
            body: urgentList.map(p => `[${p.category === 'auto' ? '자동차' : '일반'}] ${p.holderName} (${p.expiryDate})`).join('\n')
          });
          try { sessionStorage.setItem('urgent_notified', 'true'); } catch (e) { /* ignore */ }
        }
      }

      if (!forceOpen && lsGet(POPUP_HIDE_KEY) === toDateStr(new Date())) return;
      fillUrgentModal();
    }
    function openUrgentModal() { checkUrgentAlerts(true); }
    function closeUrgentModal() {
      if ($('hideTodayCheck').checked) lsSet(POPUP_HIDE_KEY, toDateStr(new Date()));
      $('urgentModal').classList.add('hidden');
    }

    /* ---------- 브라우저 알림 ---------- */
    function updateNotifButton() {
      if (!('Notification' in window)) { $('notifPermBtn').classList.add('hidden'); return; }
      if (Notification.permission === 'granted') {
        $('notifPermText').textContent = '브라우저 알림 켜짐';
        $('notifPermBtn').classList.add('border-emerald-200', 'bg-emerald-50', 'text-emerald-700');
      }
    }
    function requestNotificationPermission() {
      if (!('Notification' in window)) { notify('이 브라우저는 데스크톱 알림을 지원하지 않습니다.'); return; }
      Notification.requestPermission().then(perm => {
        updateNotifButton();
        if (perm === 'granted') {
          notify('브라우저 알림이 활성화되었습니다. 만기 2주 전 미체결 계약이 있을 때 알림을 표시합니다.');
          checkUrgentAlerts(false);
        }
      });
    }

    /* ---------- ICS 내보내기 (미체결만) ---------- */
    function icsEscape(s) {
      return String(s == null ? '' : s).replace(/\\/g, '\\\\').replace(/;/g, '\\;').replace(/,/g, '\\,').replace(/\r?\n/g, '\\n');
    }
    function exportAllICS() {
      const targets = visible().filter(p => p.status !== 'concluded');
      if (targets.length === 0) { notify('내보낼 미체결 만기 일정이 없습니다.'); return; }
      const stamp = new Date().toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '');
      const ics = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//Insurance Expiry Manager//KR', 'CALSCALE:GREGORIAN'];

      targets.forEach(p => {
        const dt = p.expiryDate.replace(/-/g, '');
        const cat = p.category === 'auto' ? '자동차보험' : '일반보험';
        ics.push(
          'BEGIN:VEVENT',
          `UID:${p.id}@insurance-calendar`,
          `DTSTAMP:${stamp}`,
          `DTSTART;VALUE=DATE:${dt}`,
          `SUMMARY:${icsEscape(`[${cat} 만기] ${p.holderName} (${p.targetInfo})`)}`,
          `DESCRIPTION:${icsEscape(`보험사: ${p.insurer}\n구분: ${cat}\n메모: ${p.memo || '없음'}`)}`,
          'BEGIN:VALARM', 'TRIGGER:-P14D', 'ACTION:DISPLAY', `DESCRIPTION:${icsEscape(`${cat} 만기 2주(14일) 전 알림 - ${p.holderName}`)}`, 'END:VALARM',
          'BEGIN:VALARM', 'TRIGGER:-P3D', 'ACTION:DISPLAY', `DESCRIPTION:${icsEscape(`${cat} 만기 3일 전 알림 - ${p.holderName}`)}`, 'END:VALARM',
          'END:VEVENT'
        );
      });
      ics.push('END:VCALENDAR');
      downloadBlob(new Blob([ics.join('\r\n')], { type: 'text/calendar;charset=utf-8' }), `보험만기일정_${toDateStr(new Date())}.ics`);
    }

    function downloadBlob(blob, filename) {
      if (dl) {
        dl.save({ filename, data: blob }).catch(e => {
          if (e && e.code !== 'declined') notify('파일을 저장하지 못했습니다: ' + (e.message || e.code));
        });
        return;
      }
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = filename;
      document.body.appendChild(a); a.click(); a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    /* ---------- JSON 백업 / 복원 ---------- */
    function backupJSON() {
      downloadBlob(new Blob([JSON.stringify(visible().map(docData), null, 2)], { type: 'application/json' }), `보험만기데이터_백업_${toDateStr(new Date())}.json`);
    }
    function restoreJSON(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async (ev) => {
        try {
          const imported = JSON.parse(ev.target.result);
          if (!Array.isArray(imported)) { notify('올바른 백업 파일 형식이 아닙니다.'); return; }
          const valid = imported.filter(p => p && /^\d{4}-\d{2}-\d{2}$/.test(p.expiryDate || '')).map(normalizePolicy);
          if (valid.length === 0) { notify('복원할 수 있는 계약 데이터가 없습니다.'); return; }
          if (!(await askConfirm(`백업 파일의 ${valid.length}건을 내 계약에 추가합니다. (이미 같은 계약이 있으면 건너뜁니다) 진행할까요?`))) return;
          addRecords(valid).then(r => notify(`${r.added}건 추가, 중복 ${r.skipped}건 제외` + (r.failed ? `, 저장 실패 ${r.failed}건` : '') + '했습니다.'));
        } catch (err) {
          notify('파일을 읽는 중 오류가 발생했습니다.');
        }
      };
      reader.readAsText(file);
      e.target.value = '';   // 같은 파일 재선택 가능하도록 초기화
    }

    /* =====================================================
       엑셀 양식 / 업로드 / 추출
       ===================================================== */
    const COLS = {
      auto: ['계약자명', '차량번호', '차종', '보험사', '증권번호', '보험시작일', '만기일', '보험료', '체결여부', '체결일', '미체결사유', '메모'],
      general: ['계약자명', '보종', '목적물', '보험사', '증권번호', '보험시작일', '만기일', '보험료', '체결여부', '체결일', '미체결사유', '메모']
    };
    const COL_WIDTH = { '계약자명': 18, '차량번호': 14, '차종': 14, '보종': 16, '목적물': 24, '보험사': 12, '증권번호': 18, '보험시작일': 12, '만기일': 12, '보험료': 12, '체결여부': 10, '체결일': 12, '미체결사유': 20, '메모': 28 };
    const ALIASES = {
      '계약자명': ['계약자명', '계약자', '피보험자', '고객명', '성명'],
      '차량번호': ['차량번호', '차번호', '차량'],
      '차종': ['차종', '차량명', '모델'],
      '보종': ['보종', '보험종목', '종목', '상품명'],
      '목적물': ['목적물', '대상', '보험목적물'],
      '보험사': ['보험사', '보험회사', '원수사'],
      '증권번호': ['증권번호', '증권'],
      '보험시작일': ['보험시작일', '시작일', '보험개시일', '개시일'],
      '만기일': ['만기일', '만기', '만기일자', '보험종료일', '종료일'],
      '보험료': ['보험료', '연간보험료', '총보험료'],
      '체결여부': ['체결여부', '체결', '계약여부', '상태'],
      '체결일': ['체결일', '체결일자'],
      '미체결사유': ['미체결사유', '사유'],
      '메모': ['메모', '비고', '참고']
    };
    const CAT_LABEL = { auto: '자동차보험', general: '일반보험' };

    function ensureXLSX() {
      if (typeof XLSX === 'undefined') {
        notify('엑셀 라이브러리를 불러오지 못했습니다. 인터넷 연결을 확인한 뒤 새로고침해 주세요.');
        return false;
      }
      return true;
    }

    function normHeader(h) {
      return String(h == null ? '' : h).replace(/\(.*?\)|（.*?）/g, '').replace(/[\s*★※]/g, '');
    }

    /* ----- 대상 문자열 <-> 열 변환 ----- */
    function splitAuto(t) {
      const m = String(t || '').match(/^(.*?)\s*\((.*)\)\s*$/);
      return m ? [m[1].trim(), m[2].trim()] : [String(t || '').trim(), ''];
    }
    function splitGeneral(t) {
      const s = String(t || '');
      const i = s.indexOf(' · ');
      return i > -1 ? [s.slice(0, i).trim(), s.slice(i + 3).trim()] : ['', s.trim()];
    }
    function policyToRow(p) {
      const r = policyToRowBase(p);
      if (isAdmin) r['담당회원'] = ownerName(p.ownerId);
      return r;
    }
    function policyToRowBase(p) {
      const status = p.status === 'concluded' ? '체결' : '미체결';
      if (p.category === 'auto') {
        const [no, model] = splitAuto(p.targetInfo);
        return {
          '계약자명': p.holderName, '차량번호': no, '차종': model, '보험사': p.insurer, '증권번호': p.policyNo,
          '보험시작일': p.startDate, '만기일': p.expiryDate, '보험료': p.premium || '', '체결여부': status,
          '체결일': p.statusDate, '미체결사유': p.statusNote, '메모': p.memo
        };
      }
      const [type, subject] = splitGeneral(p.targetInfo);
      return {
        '계약자명': p.holderName, '보종': type, '목적물': subject, '보험사': p.insurer, '증권번호': p.policyNo,
        '보험시작일': p.startDate, '만기일': p.expiryDate, '보험료': p.premium || '', '체결여부': status,
        '체결일': p.statusDate, '미체결사유': p.statusNote, '메모': p.memo
      };
    }

    function makeSheet(category, rows) {
      const headers = COLS[category].concat(isAdmin && rows.length ? ['담당회원'] : []);
      const ws = XLSX.utils.json_to_sheet(rows, { header: headers });
      if (rows.length === 0) XLSX.utils.sheet_add_aoa(ws, [headers], { origin: 'A1' });
      ws['!cols'] = headers.map(h => ({ wch: COL_WIDTH[h] || 14 }));
      return ws;
    }

    /* ----- 양식 다운로드 ----- */
    function downloadTemplate(category) {
      if (!ensureXLSX()) return;
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, makeSheet(category, []), '계약내역');

      const headers = COLS[category];
      const sample = category === 'auto'
        ? ['홍길동', '12가3456', '그랜저', '삼성화재', 'A-1234567', '2026-01-01', '2026-12-31', 850000, '미체결', '', '', '동일증권 묶음 검토']
        : ['(주)한빛상사', '영업배상책임', '본사 사무실', '현대해상', 'G-7654321', '2026-01-01', '2026-12-31', 1250000, '체결', '2026-12-10', '', '특약 추가'];
      const guide = [
        [`${CAT_LABEL[category]} 업로드 양식 작성 안내`],
        ['1. "계약내역" 시트의 첫 행(제목 행)은 수정하지 말고, 2행부터 한 줄에 계약 1건씩 입력하세요.'],
        [category === 'auto'
          ? '2. 필수 항목: 계약자명, 차량번호, 보험사, 만기일'
          : '2. 필수 항목: 계약자명, 보험사, 만기일, 그리고 보종 또는 목적물 중 1개 이상'],
        ['3. 날짜는 2026-12-31 / 2026.12.31 / 20261231 형식 모두 가능합니다.'],
        ['4. 체결여부는 "체결" 또는 "미체결"로 입력합니다. 비워두면 미체결로 등록됩니다.'],
        ['5. 보험료는 숫자만 입력합니다. (콤마는 있어도 됩니다)'],
        ['6. 이미 등록된 계약(증권번호+만기일, 또는 계약자+차량/목적물+만기일이 같은 건)은 중복으로 건너뜁니다.'],
        [],
        ['작성 예시'],
        headers,
        sample
      ];
      const wsGuide = XLSX.utils.aoa_to_sheet(guide);
      wsGuide['!cols'] = [{ wch: 90 }, ...headers.slice(1).map(h => ({ wch: COL_WIDTH[h] || 14 }))];
      XLSX.utils.book_append_sheet(wb, wsGuide, '작성안내');
      saveWorkbook(wb, `${CAT_LABEL[category]}_업로드양식.xlsx`);
    }

    /* ----- 엑셀 값 파서 ----- */
    function cellStr(v) { return v == null ? '' : String(v).trim(); }

    function parseExcelDate(v) {
      if (v === '' || v == null) return '';
      if (v instanceof Date && !isNaN(v)) return toDateStr(v);
      if (typeof v === 'number') {
        if (v >= 19000101 && v <= 29991231) v = String(Math.round(v));        // 20261231 형태의 숫자
        else {
          const c = XLSX.SSF.parse_date_code(v);                              // 엑셀 날짜 일련번호
          if (c && c.y >= 1900 && isValidYMD(c.y, c.m, c.d)) return `${c.y}-${pad(c.m)}-${pad(c.d)}`;
          return null;
        }
      }
      const m = String(v).trim().match(/^(\d{4})\D?(\d{1,2})\D?(\d{1,2})/);
      if (!m) return null;
      const y = +m[1], mo = +m[2], d = +m[3];
      return isValidYMD(y, mo, d) ? `${y}-${pad(mo)}-${pad(d)}` : null;
    }
    function parseMoney(v) {
      if (v === '' || v == null) return 0;
      if (typeof v === 'number') return isFinite(v) && v >= 0 ? Math.round(v) : null;
      const n = Number(String(v).replace(/[,\s원]/g, ''));
      return isFinite(n) && n >= 0 ? Math.round(n) : null;
    }
    function parseStatus(v) {
      const s = cellStr(v).replace(/\s/g, '').toLowerCase();
      if (s === '') return 'pending';
      if (['미체결', '미계약', '대기', '진행중', 'x', 'n', 'no'].includes(s)) return 'pending';
      if (['체결', '계약', '체결완료', '완료', 'o', 'y', 'yes'].includes(s)) return 'concluded';
      return null;
    }

    function dupKey(p) {
      return p.policyNo
        ? `${p.category}|P|${p.policyNo}|${p.expiryDate}`
        : `${p.category}|T|${p.holderName}|${p.targetInfo}|${p.expiryDate}`;
    }

    /* ----- 업로드 처리 ----- */
    function handleExcelUpload(event, category) {
      const file = event.target.files[0];
      event.target.value = '';           // 같은 파일 재선택 가능
      if (!file) return;
      if (!ensureXLSX()) return;

      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
          const sheetName = wb.SheetNames.includes('계약내역') ? '계약내역' : wb.SheetNames[0];
          const rows = XLSX.utils.sheet_to_json(wb.Sheets[sheetName], { header: 1, raw: true, defval: '' });
          analyzeRows(rows, category, file.name);
        } catch (err) {
          console.error(err);
          notify('엑셀 파일을 읽는 중 오류가 발생했습니다. 파일이 손상되었거나 지원하지 않는 형식일 수 있습니다.');
        }
      };
      reader.readAsArrayBuffer(file);
    }

    function analyzeRows(rows, category, fileName) {
      // 헤더 행 탐색 (앞 10행 이내에서 '계약자' 열이 있는 행)
      let headerIdx = -1;
      for (let i = 0; i < Math.min(rows.length, 10); i++) {
        if (rows[i].some(c => ALIASES['계약자명'].includes(normHeader(c)))) { headerIdx = i; break; }
      }
      if (headerIdx < 0) {
        notify(`헤더(계약자명 등)를 찾지 못했습니다.\n${CAT_LABEL[category]} 양식을 내려받아 같은 형식으로 작성해 주세요.`);
        return;
      }

      const colIdx = {};
      COLS[category].forEach(name => {
        colIdx[name] = rows[headerIdx].findIndex(c => ALIASES[name].includes(normHeader(c)));
      });

      const requiredCols = category === 'auto'
        ? ['계약자명', '차량번호', '보험사', '만기일']
        : ['계약자명', '보험사', '만기일'];
      const missing = requiredCols.filter(n => colIdx[n] < 0);
      if (category === 'general' && colIdx['보종'] < 0 && colIdx['목적물'] < 0) missing.push('보종 또는 목적물');
      if (missing.length) {
        notify(`다음 열을 찾을 수 없습니다: ${missing.join(', ')}\n${CAT_LABEL[category]} 양식이 맞는지 확인해 주세요.`);
        return;
      }

      const get = (row, name) => (colIdx[name] >= 0 ? row[colIdx[name]] : '');
      const existingKeys = new Set(policies.filter(p => p.ownerId === myId).map(dupKey));
      const seen = new Set();
      const valid = [], errors = [];
      let dupCount = 0;

      for (let i = headerIdx + 1; i < rows.length; i++) {
        const row = rows[i];
        if (!row || row.every(c => cellStr(c) === '')) continue;
        const rowNo = i + 1;
        const errs = [];

        const holderName = cellStr(get(row, '계약자명'));
        const insurer = cellStr(get(row, '보험사'));
        if (!holderName) errs.push('계약자명 누락');
        if (!insurer) errs.push('보험사 누락');

        let targetInfo = '';
        if (category === 'auto') {
          const no = cellStr(get(row, '차량번호')), model = cellStr(get(row, '차종'));
          if (!no) errs.push('차량번호 누락');
          targetInfo = model ? `${no} (${model})` : no;
        } else {
          const type = cellStr(get(row, '보종')), subject = cellStr(get(row, '목적물'));
          if (!type && !subject) errs.push('보종/목적물 누락');
          targetInfo = [type, subject].filter(Boolean).join(' · ');
        }

        const expiryDate = parseExcelDate(get(row, '만기일'));
        if (!expiryDate) errs.push(expiryDate === null ? '만기일 형식 오류' : '만기일 누락');
        const startDate = parseExcelDate(get(row, '보험시작일'));
        if (startDate === null) errs.push('보험시작일 형식 오류');
        const statusDateRaw = parseExcelDate(get(row, '체결일'));
        if (statusDateRaw === null) errs.push('체결일 형식 오류');
        const premium = parseMoney(get(row, '보험료'));
        if (premium === null) errs.push('보험료 형식 오류');
        const status = parseStatus(get(row, '체결여부'));
        if (status === null) errs.push("체결여부는 '체결' 또는 '미체결'로 입력");

        if (errs.length) { errors.push({ row: rowNo, msg: errs.join(', ') }); continue; }

        const rec = normalizePolicy({
          id: newId(), category, holderName, targetInfo, insurer,
          policyNo: cellStr(get(row, '증권번호')),
          startDate: startDate || '', expiryDate, premium: premium || 0,
          memo: cellStr(get(row, '메모')),
          status,
          statusDate: status === 'concluded' ? (statusDateRaw || toDateStr(new Date())) : '',
          statusNote: status === 'pending' ? cellStr(get(row, '미체결사유')) : ''
        });

        const key = dupKey(rec);
        if (existingKeys.has(key) || seen.has(key)) { dupCount++; continue; }
        seen.add(key);
        valid.push(rec);
      }

      pendingImport = { category, records: valid };
      showImportModal(category, fileName, valid, dupCount, errors);
    }

    function showImportModal(category, fileName, valid, dupCount, errors) {
      $('importModalTitle').textContent = `${CAT_LABEL[category]} 엑셀 업로드 미리보기 · ${fileName}`;
      $('importSummary').innerHTML = `
        <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200"><p class="text-slate-600">신규 등록</p><p class="text-lg font-bold text-emerald-700">${valid.length}건</p></div>
        <div class="p-3 rounded-xl bg-slate-50 border border-slate-200"><p class="text-slate-600">중복 제외</p><p class="text-lg font-bold text-slate-700">${dupCount}건</p></div>
        <div class="p-3 rounded-xl ${errors.length ? 'bg-rose-50 border-rose-200' : 'bg-slate-50 border-slate-200'} border"><p class="text-slate-600">오류 (등록 제외)</p><p class="text-lg font-bold ${errors.length ? 'text-rose-700' : 'text-slate-700'}">${errors.length}건</p></div>`;

      $('importErrors').innerHTML = errors.length
        ? `<p class="font-bold text-rose-700 mb-1">오류 내역 (엑셀 행 번호 기준)</p>
           <ul class="max-h-32 overflow-y-auto border border-rose-100 rounded-lg divide-y divide-rose-50">
             ${errors.slice(0, 100).map(er => `<li class="px-3 py-1.5 text-rose-700">${er.row}행 · ${escapeHtml(er.msg)}</li>`).join('')}
             ${errors.length > 100 ? `<li class="px-3 py-1.5 text-slate-500">…외 ${errors.length - 100}건</li>` : ''}
           </ul>`
        : '';

      $('importPreview').innerHTML = valid.length
        ? `<p class="font-bold text-slate-700 mb-1">등록 예정 미리보기 (최대 10건)</p>
           <div class="overflow-x-auto border border-slate-200 rounded-lg"><table class="min-w-full">
             <thead class="bg-slate-50 text-slate-600"><tr>
               <th class="px-2 py-1.5 text-left">계약자</th><th class="px-2 py-1.5 text-left">${category === 'auto' ? '차량' : '보종·목적물'}</th>
               <th class="px-2 py-1.5 text-left">보험사</th><th class="px-2 py-1.5 text-left">만기일</th>
               <th class="px-2 py-1.5 text-right">보험료</th><th class="px-2 py-1.5 text-center">체결</th></tr></thead>
             <tbody class="divide-y divide-slate-100">
               ${valid.slice(0, 10).map(p => `<tr>
                 <td class="px-2 py-1.5">${escapeHtml(p.holderName)}</td><td class="px-2 py-1.5">${escapeHtml(p.targetInfo)}</td>
                 <td class="px-2 py-1.5">${escapeHtml(p.insurer)}</td><td class="px-2 py-1.5">${escapeHtml(p.expiryDate)}</td>
                 <td class="px-2 py-1.5 text-right">${p.premium ? p.premium.toLocaleString() : ''}</td>
                 <td class="px-2 py-1.5 text-center">${p.status === 'concluded' ? '체결' : '미체결'}</td></tr>`).join('')}
             </tbody></table></div>`
        : `<p class="text-slate-500 text-center py-6">등록할 수 있는 신규 데이터가 없습니다.</p>`;

      const btn = $('importConfirmBtn');
      btn.disabled = valid.length === 0;
      btn.textContent = valid.length ? `${valid.length}건 등록하기` : '등록할 데이터 없음';
      $('importModal').classList.remove('hidden');
    }

    async function confirmImport() {
      if (!pendingImport || pendingImport.records.length === 0) return;
      const recs = pendingImport.records;
      const btn = $('importConfirmBtn');
      btn.disabled = true; btn.textContent = '등록 중…';
      const r = await addRecords(recs);
      closeImportModal();
      notify(`${r.added}건을 등록했습니다.` + (r.failed ? `\n저장 실패 ${r.failed}건 (네트워크/권한을 확인 후 다시 업로드해 주세요)` : ''));
    }
    function closeImportModal() { pendingImport = null; $('importModal').classList.add('hidden'); }

    /* =====================================================
       기간별 조회 / 엑셀 추출
       ===================================================== */
    function getPeriodRows() {
      const cat = $('pCategory').value, basis = $('pBasis').value;
      const s = $('pStart').value, e = $('pEnd').value, st = $('pStatus').value;
      if (s && e && s > e) return [];
      const field = basis === 'start' ? 'startDate' : 'expiryDate';
      return visible().filter(p => {
        if (cat !== 'all' && p.category !== cat) return false;
        if (st !== 'all' && p.status !== st) return false;
        const d = p[field];
        if ((s || e) && !d) return false;
        if (s && d < s) return false;
        if (e && d > e) return false;
        return true;
      }).sort((a, b) => (a[field] || '').localeCompare(b[field] || '') || byExpiry(a, b));
    }

    function renderPeriod() {
      if (!$('periodBody')) return;
      const s = $('pStart').value, e = $('pEnd').value;
      $('periodWarn').classList.toggle('hidden', !(s && e && s > e));
      const rows = getPeriodRows();
      const sum = rows.reduce((a, p) => a + (p.premium || 0), 0);
      const auto = rows.filter(p => p.category === 'auto').length;
      const concluded = rows.filter(p => p.status === 'concluded').length;
      $('periodSummary').textContent =
        `조회 결과 ${rows.length}건 (자동차 ${auto} · 일반 ${rows.length - auto}) · 체결 ${concluded} / 미체결 ${rows.length - concluded} · 보험료 합계 ${sum.toLocaleString()}원`;

      $('periodBody').innerHTML = rows.length ? rows.map(p => `
        <tr class="hover:bg-slate-50">
          <td class="px-3 py-2 whitespace-nowrap"><span class="font-semibold ${p.category === 'auto' ? 'text-blue-700' : 'text-emerald-700'}">${p.category === 'auto' ? '자동차' : '일반'}</span></td>
          ${isAdmin ? `<td class="px-3 py-2 whitespace-nowrap text-violet-700 font-medium">${escapeHtml(ownerName(p.ownerId))}</td>` : ''}
          <td class="px-3 py-2 whitespace-nowrap font-medium text-slate-900">${escapeHtml(p.holderName)}</td>
          <td class="px-3 py-2">${escapeHtml(p.targetInfo)}</td>
          <td class="px-3 py-2 whitespace-nowrap">${escapeHtml(p.insurer)}</td>
          <td class="px-3 py-2 whitespace-nowrap text-slate-500">${escapeHtml(p.policyNo)}</td>
          <td class="px-3 py-2 whitespace-nowrap text-slate-500">${escapeHtml(p.startDate)}</td>
          <td class="px-3 py-2 whitespace-nowrap font-semibold">${escapeHtml(p.expiryDate)}</td>
          <td class="px-3 py-2 whitespace-nowrap text-right">${p.premium ? p.premium.toLocaleString() : ''}</td>
          <td class="px-3 py-2 whitespace-nowrap text-center">
            <button onclick="setStatus('${p.id}','${p.status === 'concluded' ? 'pending' : 'concluded'}')"
              class="px-2 py-0.5 rounded-md border text-[11px] font-semibold ${p.status === 'concluded' ? 'bg-violet-100 text-violet-700 border-violet-200' : 'bg-slate-100 text-slate-600 border-slate-200'}"
              title="클릭하여 체결/미체결 전환">${p.status === 'concluded' ? '체결' : '미체결'}</button>
          </td>
        </tr>`).join('')
        : `<tr><td colspan="${isAdmin ? 10 : 9}" class="px-3 py-10 text-center text-slate-400">조건에 맞는 계약이 없습니다.</td></tr>`;
    }

    function setPeriodPreset(type) {
      const now = new Date();
      const y = now.getFullYear(), m = now.getMonth();
      let s = '', e = '';
      if (type === 'thisMonth') { s = toDateStr(new Date(y, m, 1)); e = toDateStr(new Date(y, m + 1, 0)); }
      else if (type === 'nextMonth') { s = toDateStr(new Date(y, m + 1, 1)); e = toDateStr(new Date(y, m + 2, 0)); }
      else if (type === 'next30') { const d = new Date(y, now.getMonth(), now.getDate() + 30); s = toDateStr(now); e = toDateStr(d); }
      else if (type === 'thisYear') { s = `${y}-01-01`; e = `${y}-12-31`; }
      $('pStart').value = s;
      $('pEnd').value = e;
      renderPeriod();
    }

    function exportPeriod() {
      if (!ensureXLSX()) return;
      const s = $('pStart').value, e = $('pEnd').value;
      if (s && e && s > e) { notify('시작일이 종료일보다 늦습니다. 기간을 다시 설정해 주세요.'); return; }
      const rows = getPeriodRows();
      if (rows.length === 0) { notify('추출할 계약이 없습니다. 조건을 확인해 주세요.'); return; }

      const wb = XLSX.utils.book_new();
      ['auto', 'general'].forEach(cat => {
        const list = rows.filter(p => p.category === cat);
        if (list.length === 0) return;
        XLSX.utils.book_append_sheet(wb, makeSheet(cat, list.map(policyToRow)), CAT_LABEL[cat]);
      });

      const catSel = $('pCategory').value;
      const catName = catSel === 'all' ? '전체' : CAT_LABEL[catSel];
      const basisName = $('pBasis').value === 'start' ? '시작일기준' : '만기일기준';
      const range = (s || e) ? `${s || '처음'}_${e || '끝'}` : '전체기간';
      saveWorkbook(wb, `보험계약내역_${catName}_${basisName}_${range}.xlsx`);
    }

    /* ---------- 공통 이벤트 ---------- */
    document.addEventListener('keydown', (ev) => {
      if (ev.key !== 'Escape') return;
      closeFormModal(); closeDayModal(); closeImportModal();
      if (!$('urgentModal').classList.contains('hidden')) closeUrgentModal();
    });

    /* ---------- 앱 초기화 ---------- */
    updateNotifButton();
    setPeriodPreset('thisMonth');   // 기간 조회 기본값: 이번 달 (renderPeriod 포함)
    boot();
  </script>

</div>
