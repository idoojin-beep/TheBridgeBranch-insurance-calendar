<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>보험 만기 관리 캘린더 (자동차 · 일반보험)</title>
  <script src="https://cdn.tailwindcss.com"></script>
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
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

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
        <div class="w-10 h-10 rounded-xl bg-slate-900 text-white flex items-center justify-center font-bold text-lg shadow-sm">
          📅
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-bold tracking-tight text-slate-900">보험 만기 관리 캘린더</h1>
          <p class="text-xs text-slate-500">자동차보험 · 일반보험 만기 추적 및 D-14 자동 알림</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button id="notifPermBtn" onclick="requestNotificationPermission()" class="text-xs font-medium px-3 py-2 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition flex items-center gap-1.5">
          <span>🔔</span>
          <span id="notifPermText">브라우저 알림 켜기</span>
        </button>
        <button onclick="exportAllICS()" class="text-xs font-medium px-3 py-2 rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 transition flex items-center gap-1.5" title="구글/아이폰 캘린더에 만기 2주 전 알람 포함 일괄 등록">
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

    <!-- 요약 카드 영역 -->
    <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
      <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
        <p class="text-xs font-medium text-slate-500">전체 등록 계약</p>
        <div class="mt-1 flex items-baseline justify-between">
          <p class="text-2xl font-bold text-slate-900"><span id="statTotal">0</span><span class="text-sm font-normal text-slate-500 ml-1">건</span></p>
          <span class="text-xs text-slate-400" id="statTotalPremium">0원</span>
        </div>
      </div>
      <div class="bg-white p-4 rounded-2xl border border-amber-200 bg-amber-50/30 shadow-sm cursor-pointer hover:border-amber-400 transition" onclick="setFilter('urgent')">
        <p class="text-xs font-semibold text-amber-800">⚠️ 만기 2주 이내 (D-14)</p>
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
    </section>

    <!-- 캘린더 + 우측 사이드 리스트 -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

      <!-- 좌측: 캘린더 본문 (8컬럼) -->
      <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <!-- 캘린더 컨트롤 바 -->
        <div class="p-4 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-2">
            <button onclick="movePeriod(-1)" class="w-8 h-8 rounded-lg border border-slate-200 hover:bg-slate-50 flex items-center justify-center text-slate-600 font-bold">&lt;</button>
            <h2 id="calendarTitle" class="text-base sm:text-lg font-bold text-slate-900 min-w-[140px] text-center">2026년 12월</h2>
            <button onclick="movePeriod(1)" class="w-8 h-8 rounded-lg border border-slate-200 hover:bg-slate-50 flex items-center justify-center text-slate-600 font-bold">&gt;</button>
            <button onclick="goToday()" class="ml-1 text-xs font-medium px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition">오늘</button>
          </div>

          <div class="flex items-center gap-2">
            <!-- 구분 필터 -->
            <div class="inline-flex rounded-lg bg-slate-100 p-1 text-xs font-medium">
              <button onclick="setFilter('all')" id="filter-all" class="px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition">전체</button>
              <button onclick="setFilter('auto')" id="filter-auto" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">자동차</button>
              <button onclick="setFilter('general')" id="filter-general" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">일반</button>
              <button onclick="setFilter('urgent')" id="filter-urgent" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">D-14</button>
            </div>
            <!-- 뷰 전환 -->
            <div class="inline-flex rounded-lg bg-slate-100 p-1 text-xs font-medium">
              <button onclick="setViewMode('month')" id="view-month" class="px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition">월간</button>
              <button onclick="setViewMode('week')" id="view-week" class="px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition">주간</button>
            </div>
          </div>
        </div>

        <!-- 요일 헤더 -->
        <div class="calendar-grid bg-slate-50 border-b border-slate-200 text-center py-2 text-xs font-semibold text-slate-500">
          <div class="text-rose-500">일</div>
          <div>월</div>
          <div>화</div>
          <div>수</div>
          <div>목</div>
          <div>금</div>
          <div class="text-blue-500">토</div>
        </div>

        <!-- 날짜 그리드 -->
        <div id="calendarDays" class="calendar-grid divide-x divide-y divide-slate-100"></div>
      </div>

      <!-- 우측: 다가오는 만기 목록 및 데이터 백업 (4컬럼) -->
      <div class="lg:col-span-4 flex flex-col gap-4">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-sm font-bold text-slate-900">다가오는 만기 일정</h3>
            <input type="text" id="searchInput" oninput="renderAll()" placeholder="고객명 · 차량번호 검색" class="text-xs px-2.5 py-1.5 rounded-lg border border-slate-200 focus:outline-none focus:border-slate-400 w-36" />
          </div>
          <div id="upcomingList" class="flex flex-col gap-2.5 max-h-[520px] overflow-y-auto pr-1"></div>
        </div>

        <!-- 백업 / 복원 카드 -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
          <h4 class="text-xs font-bold text-slate-700 mb-2">데이터 백업 및 복원 (JSON)</h4>
          <p class="text-[11px] text-slate-500 mb-3 leading-relaxed">데이터는 현재 브라우저에 자동 저장됩니다. 기기 변경 시 백업 파일로 내보내거나 불러올 수 있습니다.</p>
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
  </main>

  <!-- 일정 등록 / 수정 모달 -->
  <div id="formModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between">
        <h3 id="formModalTitle" class="text-base font-bold text-slate-900">새 보험 만기 등록</h3>
        <button onclick="closeFormModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">&times;</button>
      </div>
      <form id="policyForm" onsubmit="savePolicy(event)" class="p-5 flex flex-col gap-3.5 text-sm">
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
            <label class="block text-xs font-semibold text-slate-700 mb-1">만기일자 *</label>
            <input type="date" id="expiryDate" required class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">연간 보험료 (원, 선택)</label>
          <input type="number" id="premium" placeholder="예: 850000" class="w-full px-3 py-2 rounded-xl border border-slate-200 focus:outline-none focus:border-slate-900 text-xs" />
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
  <div id="urgentModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-xl border border-amber-200 overflow-hidden">
      <div class="px-5 py-4 bg-amber-50 border-b border-amber-200 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-lg">⏰</span>
          <h3 class="text-base font-bold text-amber-950">만기 2주일(14일) 전 도래 알림</h3>
        </div>
        <button onclick="closeUrgentModal()" class="text-amber-800 hover:text-amber-950 text-lg font-bold">&times;</button>
      </div>
      <div class="p-5">
        <p class="text-xs text-slate-600 mb-3">오늘 기준으로 만기일이 14일 이내로 다가왔거나 경과한 계약 목록입니다.</p>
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
  <div id="dayModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between">
        <h3 id="dayModalTitle" class="text-base font-bold text-slate-900">2026년 12월 15일 만기 내역</h3>
        <button onclick="closeDayModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">&times;</button>
      </div>
      <div class="p-5">
        <div id="dayModalList" class="flex flex-col gap-2.5 max-h-72 overflow-y-auto mb-4"></div>
        <button id="dayModalAddBtn" class="w-full py-2.5 rounded-xl text-xs font-semibold bg-slate-900 text-white hover:bg-slate-800 transition">+ 이 날짜에 만기 일정 추가</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'insurance_expiry_policies_v1';
    const POPUP_HIDE_KEY = 'insurance_urgent_popup_hide_date';

    let policies = [];
    let currentDate = new Date();
    let viewMode = 'month'; // 'month' | 'week'
    let currentFilter = 'all'; // 'all' | 'auto' | 'general' | 'urgent'

    // 날짜 유틸리티 (로컬 YYYY-MM-DD)
    function toDateStr(date) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, '0');
      const d = String(date.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function parseLocalDate(str) {
      const [y, m, d] = str.split('-').map(Number);
      return new Date(y, m - 1, d);
    }

    function getDDay(expiryStr) {
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const target = parseLocalDate(expiryStr);
      target.setHours(0, 0, 0, 0);
      return Math.round((target - today) / (1000 * 60 * 60 * 24));
    }

    function formatDDayBadge(dDay) {
      if (dDay < 0) return { text: `만기경과 D+${Math.abs(dDay)}`, cls: 'bg-rose-100 text-rose-700 border-rose-200' };
      if (dDay === 0) return { text: '오늘 만기 (D-Day)', cls: 'bg-rose-600 text-white border-rose-600' };
      if (dDay <= 14) return { text: `D-${dDay} (2주 이내)`, cls: 'bg-amber-100 text-amber-800 border-amber-300 font-bold' };
      return { text: `D-${dDay}`, cls: 'bg-slate-100 text-slate-600 border-slate-200' };
    }

    // 초기 샘플 데이터 생성 (첫 실행 시에만)
    function initData() {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        policies = JSON.parse(saved);
      } else {
        const base = new Date();
        const addDays = (n) => {
          const d = new Date(base);
          d.setDate(d.getDate() + n);
          return toDateStr(d);
        };
        policies = [
          {
            id: 'sample-1',
            category: 'auto',
            holderName: '김민수',
            targetInfo: '123가 4567 (소나타)',
            insurer: '삼성화재',
            expiryDate: addDays(10),
            premium: 780000,
            memo: '만기 2주 전 안내 대상 · 마일리지 특약 정산 확인'
          },
          {
            id: 'sample-2',
            category: 'general',
            holderName: '(주)한빛상사',
            targetInfo: '영업배상책임 · 화재보험',
            insurer: '현대해상',
            expiryDate: addDays(14),
            premium: 1250000,
            memo: '사업장 면적 변경 여부 확인 후 갱신'
          },
          {
            id: 'sample-3',
            category: 'auto',
            holderName: '이서연',
            targetInfo: '88너 9012 (스타리아)',
            insurer: 'DB손해보험',
            expiryDate: addDays(25),
            premium: 940000,
            memo: '업무용 차량 동일증권 묶음 검토'
          }
        ];
        saveToStorage();
      }
    }

    function saveToStorage() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(policies));
    }

    // 필터링된 목록 반환
    function getFilteredPolicies() {
      const keyword = (document.getElementById('searchInput')?.value || '').trim().toLowerCase();
      return policies.filter(p => {
        const dDay = getDDay(p.expiryDate);
        if (currentFilter === 'auto' && p.category !== 'auto') return false;
        if (currentFilter === 'general' && p.category !== 'general') return false;
        if (currentFilter === 'urgent' && dDay > 14) return false;
        if (keyword) {
          const hay = `${p.holderName} ${p.targetInfo} ${p.insurer} ${p.memo || ''}`.toLowerCase();
          if (!hay.includes(keyword)) return false;
        }
        return true;
      }).sort((a, b) => a.expiryDate.localeCompare(b.expiryDate));
    }

    // 상단 배너 및 요약 통계 업데이트
    function updateStatsAndAlerts() {
      const autoCount = policies.filter(p => p.category === 'auto').length;
      const generalCount = policies.filter(p => p.category === 'general').length;
      const urgentList = policies.filter(p => getDDay(p.expiryDate) <= 14).sort((a, b) => a.expiryDate.localeCompare(b.expiryDate));
      const totalPremium = policies.reduce((acc, p) => acc + (Number(p.premium) || 0), 0);

      document.getElementById('statTotal').textContent = policies.length;
      document.getElementById('statTotalPremium').textContent = totalPremium ? `${totalPremium.toLocaleString()}원` : '';
      document.getElementById('statUrgent').textContent = urgentList.length;
      document.getElementById('statAuto').textContent = autoCount;
      document.getElementById('statGeneral').textContent = generalCount;

      const banner = document.getElementById('urgentBanner');
      const chips = document.getElementById('urgentBannerChips');
      if (urgentList.length > 0) {
        banner.classList.remove('hidden');
        document.getElementById('urgentBannerTitle').textContent = `만기 2주(14일) 이내 도래 계약이 ${urgentList.length}건 있습니다.`;
        chips.innerHTML = urgentList.map(p => {
          const d = getDDay(p.expiryDate);
          const dLabel = d < 0 ? `D+${Math.abs(d)}` : (d === 0 ? 'D-Day' : `D-${d}`);
          const catBadge = p.category === 'auto' ? '자동차' : '일반';
          return `<span onclick="openFormModal('${p.id}')" class="cursor-pointer inline-flex items-center gap-1 px-2 py-0.5 rounded-md text-xs bg-white border border-amber-300 text-amber-950 hover:bg-amber-100 transition">
            <span class="font-bold text-amber-700">[${dLabel}]</span>
            <span>${catBadge} · ${escapeHtml(p.holderName)} (${escapeHtml(p.targetInfo)})</span>
          </span>`;
        }).join('');
      } else {
        banner.classList.add('hidden');
      }
    }

    function dismissBanner() {
      document.getElementById('urgentBanner').classList.add('hidden');
    }

    // 캘린더 렌더링
    function renderCalendar() {
      const container = document.getElementById('calendarDays');
      container.innerHTML = '';
      const filtered = getFilteredPolicies();
      const todayStr = toDateStr(new Date());

      let startDate, totalDays;
      if (viewMode === 'month') {
        const year = currentDate.getFullYear();
        const month = currentDate.getMonth();
        document.getElementById('calendarTitle').textContent = `${year}년 ${month + 1}월`;
        const firstDay = new Date(year, month, 1);
        const startOffset = firstDay.getDay();
        startDate = new Date(year, month, 1 - startOffset);
        totalDays = 42;
      } else {
        const dayOfWeek = currentDate.getDay();
        startDate = new Date(currentDate);
        startDate.setDate(currentDate.getDate() - dayOfWeek);
        const endDate = new Date(startDate);
        endDate.setDate(startDate.getDate() + 6);
        document.getElementById('calendarTitle').textContent = `${startDate.getMonth() + 1}월 ${startDate.getDate()}일 ~ ${endDate.getMonth() + 1}월 ${endDate.getDate()}일`;
        totalDays = 7;
      }

      for (let i = 0; i < totalDays; i++) {
        const cellDate = new Date(startDate);
        cellDate.setDate(startDate.getDate() + i);
        const cellStr = toDateStr(cellDate);
        const isCurrentMonth = cellDate.getMonth() === currentDate.getMonth();
        const isToday = cellStr === todayStr;
        const dayOfWeek = cellDate.getDay();

        const dayPolicies = filtered.filter(p => p.expiryDate === cellStr);

        const cell = document.createElement('div');
        cell.className = `min-h-[96px] sm:min-h-[112px] p-1.5 flex flex-col gap-1 cursor-pointer transition hover:bg-slate-50/80 ${
          viewMode === 'month' && !isCurrentMonth ? 'bg-slate-50/60 text-slate-400' : 'bg-white'
        }`;
        cell.onclick = () => openDayModal(cellStr);

        const dateNumCls = isToday
          ? 'w-6 h-6 rounded-full bg-slate-900 text-white font-bold flex items-center justify-center text-xs'
          : `text-xs font-semibold px-1 ${dayOfWeek === 0 ? 'text-rose-500' : dayOfWeek === 6 ? 'text-blue-500' : ''}`;

        let itemsHtml = dayPolicies.slice(0, 3).map(p => {
          const dDay = getDDay(p.expiryDate);
          const isUrgent = dDay <= 14;
          const badgeCls = p.category === 'auto'
            ? 'bg-blue-50 text-blue-800 border-blue-200'
            : 'bg-emerald-50 text-emerald-800 border-emerald-200';
          return `<div class="px-1.5 py-0.5 rounded border text-[11px] truncate flex items-center gap-1 ${badgeCls} ${isUrgent ? 'ring-1 ring-amber-400' : ''}">
            ${isUrgent ? '<span class="text-amber-600 font-bold">!</span>' : ''}
            <span class="font-semibold">${p.category === 'auto' ? '차' : '일'}</span>
            <span class="truncate">${escapeHtml(p.holderName)}</span>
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
          <div class="flex flex-col gap-1 mt-0.5">${itemsHtml}</div>
        `;
        container.appendChild(cell);
      }
    }

    // 우측 다가오는 만기 리스트 렌더링
    function renderUpcomingList() {
      const listEl = document.getElementById('upcomingList');
      const filtered = getFilteredPolicies();

      if (filtered.length === 0) {
        listEl.innerHTML = `<div class="text-center py-10 text-xs text-slate-400">등록된 만기 일정이 없습니다.<br/>우측 상단 <b>+ 만기 일정 등록</b> 버튼으로 추가해 보세요.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(p => {
        const dDay = getDDay(p.expiryDate);
        const badge = formatDDayBadge(dDay);
        const isAuto = p.category === 'auto';
        return `
          <div class="p-3 rounded-xl border ${dDay <= 14 ? 'border-amber-300 bg-amber-50/20' : 'border-slate-200 bg-white'} hover:border-slate-300 transition flex flex-col gap-2">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="px-2 py-0.5 rounded-md text-[11px] font-bold ${isAuto ? 'bg-blue-100 text-blue-700' : 'bg-emerald-100 text-emerald-700'}">
                  ${isAuto ? '🚗 자동차' : '🏢 일반'}
                </span>
                <span class="px-2 py-0.5 rounded-md text-[11px] border ${badge.cls}">${badge.text}</span>
              </div>
              <span class="text-xs font-semibold text-slate-500 shrink-0">${p.expiryDate}</span>
            </div>

            <div>
              <p class="text-sm font-bold text-slate-900">${escapeHtml(p.holderName)} <span class="text-xs font-normal text-slate-500">· ${escapeHtml(p.insurer)}</span></p>
              <p class="text-xs text-slate-600 mt-0.5">${escapeHtml(p.targetInfo)}${p.premium ? ` · ${Number(p.premium).toLocaleString()}원` : ''}</p>
              ${p.memo ? `<p class="text-[11px] text-slate-500 mt-1 bg-slate-50 px-2 py-1 rounded-lg">${escapeHtml(p.memo)}</p>` : ''}
            </div>

            <div class="flex items-center justify-end gap-1.5 pt-1 border-t border-slate-100">
              <button onclick="renewOneYear('${p.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-semibold bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition" title="만기일을 1년 뒤로 연장">갱신(+1년)</button>
              <button onclick="openFormModal('${p.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium bg-slate-100 text-slate-700 hover:bg-slate-200 transition">수정</button>
              <button onclick="deletePolicy('${p.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-medium text-rose-600 hover:bg-rose-50 transition">삭제</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderAll() {
      updateStatsAndAlerts();
      renderCalendar();
      renderUpcomingList();
    }

    // 필터 및 뷰 모드 전환
    function setFilter(f) {
      currentFilter = f;
      ['all', 'auto', 'general', 'urgent'].forEach(id => {
        const btn = document.getElementById(`filter-${id}`);
        if (id === f) {
          btn.className = 'px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold';
        } else {
          btn.className = 'px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition';
        }
      });
      renderAll();
    }

    function setViewMode(mode) {
      viewMode = mode;
      ['month', 'week'].forEach(m => {
        const btn = document.getElementById(`view-${m}`);
        if (m === mode) {
          btn.className = 'px-2.5 py-1 rounded-md bg-white text-slate-900 shadow-sm transition font-semibold';
        } else {
          btn.className = 'px-2.5 py-1 rounded-md text-slate-600 hover:text-slate-900 transition';
        }
      });
      renderCalendar();
    }

    function movePeriod(delta) {
      if (viewMode === 'month') {
        currentDate.setMonth(currentDate.getMonth() + delta);
      } else {
        currentDate.setDate(currentDate.getDate() + delta * 7);
      }
      renderCalendar();
    }

    function goToday() {
      currentDate = new Date();
      renderCalendar();
    }

    // 등록/수정 모달 제어
    function toggleTargetPlaceholder() {
      const cat = document.querySelector('input[name="category"]:checked').value;
      const label = document.getElementById('targetLabel');
      const input = document.getElementById('targetInfo');
      if (cat === 'auto') {
        label.textContent = '차량번호 / 차종 *';
        input.placeholder = '예: 12가3456 (그랜저)';
      } else {
        label.textContent = '목적물 / 보종 *';
        input.placeholder = '예: 사업장 화재보험 / 배상책임';
      }
    }

    function openFormModal(id = null, presetDate = null) {
      const modal = document.getElementById('formModal');
      document.getElementById('policyForm').reset();
      document.getElementById('policyId').value = '';

      if (id) {
        const p = policies.find(item => item.id === id);
        if (!p) return;
        document.getElementById('formModalTitle').textContent = '보험 만기 일정 수정';
        document.getElementById('policyId').value = p.id;
        document.querySelector(`input[name="category"][value="${p.category}"]`).checked = true;
        document.getElementById('holderName').value = p.holderName;
        document.getElementById('targetInfo').value = p.targetInfo;
        document.getElementById('insurer').value = p.insurer;
        document.getElementById('expiryDate').value = p.expiryDate;
        document.getElementById('premium').value = p.premium || '';
        document.getElementById('memo').value = p.memo || '';
      } else {
        document.getElementById('formModalTitle').textContent = '새 보험 만기 등록';
        document.getElementById('expiryDate').value = presetDate || toDateStr(new Date());
      }
      toggleTargetPlaceholder();
      modal.classList.remove('hidden');
    }

    function closeFormModal() {
      document.getElementById('formModal').classList.add('hidden');
    }

    function savePolicy(e) {
      e.preventDefault();
      const id = document.getElementById('policyId').value;
      const data = {
        id: id || 'pol-' + Date.now(),
        category: document.querySelector('input[name="category"]:checked').value,
        holderName: document.getElementById('holderName').value.trim(),
        targetInfo: document.getElementById('targetInfo').value.trim(),
        insurer: document.getElementById('insurer').value.trim(),
        expiryDate: document.getElementById('expiryDate').value,
        premium: document.getElementById('premium').value ? Number(document.getElementById('premium').value) : 0,
        memo: document.getElementById('memo').value.trim()
      };

      if (id) {
        const idx = policies.findIndex(p => p.id === id);
        if (idx > -1) policies[idx] = data;
      } else {
        policies.push(data);
      }

      saveToStorage();
      closeFormModal();
      renderAll();
    }

    function deletePolicy(id) {
      if (!confirm('해당 만기 일정을 삭제하시겠습니까?')) return;
      policies = policies.filter(p => p.id !== id);
      saveToStorage();
      renderAll();
    }

    function renewOneYear(id) {
      const p = policies.find(item => item.id === id);
      if (!p) return;
      const d = parseLocalDate(p.expiryDate);
      d.setFullYear(d.getFullYear() + 1);
      const nextStr = toDateStr(d);
      if (confirm(`[${p.holderName} - ${p.targetInfo}]\n만기일을 1년 뒤(${nextStr})로 갱신 연장하시겠습니까?`)) {
        p.expiryDate = nextStr;
        saveToStorage();
        renderAll();
      }
    }

    // 날짜 상세 모달
    function openDayModal(dateStr) {
      const dayPolicies = policies.filter(p => p.expiryDate === dateStr);
      const d = parseLocalDate(dateStr);
      document.getElementById('dayModalTitle').textContent = `${d.getFullYear()}년 ${d.getMonth() + 1}월 ${d.getDate()}일 만기 내역`;

      const listEl = document.getElementById('dayModalList');
      if (dayPolicies.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-6">이 날짜에 만기 예정인 보험이 없습니다.</p>`;
      } else {
        listEl.innerHTML = dayPolicies.map(p => {
          const isAuto = p.category === 'auto';
          return `<div class="p-3 rounded-xl border border-slate-200 flex items-center justify-between gap-2">
            <div>
              <span class="text-[11px] font-bold ${isAuto ? 'text-blue-600' : 'text-emerald-600'}">${isAuto ? '🚗 자동차보험' : '🏢 일반보험'}</span>
              <p class="text-sm font-bold text-slate-900">${escapeHtml(p.holderName)} (${escapeHtml(p.insurer)})</p>
              <p class="text-xs text-slate-600">${escapeHtml(p.targetInfo)}</p>
            </div>
            <button onclick="closeDayModal(); openFormModal('${p.id}')" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">수정</button>
          </div>`;
        }).join('');
      }

      document.getElementById('dayModalAddBtn').onclick = () => {
        closeDayModal();
        openFormModal(null, dateStr);
      };
      document.getElementById('dayModal').classList.remove('hidden');
    }

    function closeDayModal() {
      document.getElementById('dayModal').classList.add('hidden');
    }

    // 만기 2주 전 팝업 알림 로직
    function checkUrgentAlerts(forceOpen = false) {
      const urgentList = policies.filter(p => getDDay(p.expiryDate) <= 14).sort((a, b) => a.expiryDate.localeCompare(b.expiryDate));
      if (urgentList.length === 0) return;

      // 브라우저 푸시 알림 발송
      if ('Notification' in window && Notification.permission === 'granted') {
        const notifiedSession = sessionStorage.getItem('urgent_notified');
        if (!notifiedSession) {
          new Notification(`⏰ 보험 만기 2주 이내 알림 (${urgentList.length}건)`, {
            body: urgentList.map(p => `[${p.category === 'auto' ? '자동차' : '일반'}] ${p.holderName} (${p.expiryDate})`).join('\n')
          });
          sessionStorage.setItem('urgent_notified', 'true');
        }
      }

      const todayStr = toDateStr(new Date());
      const hiddenDate = localStorage.getItem(POPUP_HIDE_KEY);
      if (!forceOpen && hiddenDate === todayStr) return;

      const modalList = document.getElementById('urgentModalList');
      modalList.innerHTML = urgentList.map(p => {
        const d = getDDay(p.expiryDate);
        const badge = formatDDayBadge(d);
        return `<div class="p-3 rounded-xl border border-amber-200 bg-amber-50/40 flex items-center justify-between gap-2">
          <div>
            <div class="flex items-center gap-1.5 mb-1">
              <span class="text-[11px] font-bold ${p.category === 'auto' ? 'text-blue-700' : 'text-emerald-700'}">${p.category === 'auto' ? '🚗 자동차' : '🏢 일반'}</span>
              <span class="px-1.5 py-0.5 rounded text-[10px] border ${badge.cls}">${badge.text}</span>
            </div>
            <p class="text-sm font-bold text-slate-900">${escapeHtml(p.holderName)} · ${escapeHtml(p.targetInfo)}</p>
            <p class="text-xs text-slate-600">${escapeHtml(p.insurer)} · 만기일: <b>${p.expiryDate}</b></p>
          </div>
          <button onclick="closeUrgentModal(); openFormModal('${p.id}')" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-amber-300 text-amber-900 hover:bg-amber-100 shrink-0">상세</button>
        </div>`;
      }).join('');

      document.getElementById('urgentModal').classList.remove('hidden');
    }

    function openUrgentModal() {
      checkUrgentAlerts(true);
    }

    function closeUrgentModal() {
      if (document.getElementById('hideTodayCheck').checked) {
        localStorage.setItem(POPUP_HIDE_KEY, toDateStr(new Date()));
      }
      document.getElementById('urgentModal').classList.add('hidden');
    }

    // 브라우저 알림 권한 요청
    function updateNotifButton() {
      if (!('Notification' in window)) {
        document.getElementById('notifPermBtn').classList.add('hidden');
        return;
      }
      if (Notification.permission === 'granted') {
        document.getElementById('notifPermText').textContent = '브라우저 알림 켜짐';
        document.getElementById('notifPermBtn').classList.add('border-emerald-200', 'bg-emerald-50', 'text-emerald-700');
      }
    }

    function requestNotificationPermission() {
      if (!('Notification' in window)) {
        alert('이 브라우저는 데스크톱 알림을 지원하지 않습니다.');
        return;
      }
      Notification.requestPermission().then(perm => {
        updateNotifButton();
        if (perm === 'granted') {
          alert('브라우저 알림이 활성화되었습니다. 만기 2주 전 계약이 있을 때 알림을 표시합니다.');
          checkUrgentAlerts(false);
        }
      });
    }

    // 구글/스마트폰 캘린더(.ics) 내보내기 (만기 14일 전, 3일 전 알람 포함)
    function exportAllICS() {
      if (policies.length === 0) {
        alert('내보낼 만기 일정이 없습니다.');
        return;
      }
      let ics = [
        'BEGIN:VCALENDAR',
        'VERSION:2.0',
        'PRODID:-//Insurance Expiry Manager//KR',
        'CALSCALE:GREGORIAN'
      ];

      policies.forEach(p => {
        const dt = p.expiryDate.replace(/-/g, '');
        const cat = p.category === 'auto' ? '자동차보험' : '일반보험';
        ics.push(
          'BEGIN:VEVENT',
          `UID:${p.id}@insurance-calendar`,
          `DTSTAMP:${dt}T090000Z`,
          `DTSTART;VALUE=DATE:${dt}`,
          `SUMMARY:[${cat} 만기] ${p.holderName} (${p.targetInfo})`,
          `DESCRIPTION:보험사: ${p.insurer}\\n구분: ${cat}\\n메모: ${p.memo || '없음'}`,
          'BEGIN:VALARM',
          'TRIGGER:-P14D',
          'ACTION:DISPLAY',
          `DESCRIPTION:${cat} 만기 2주(14일) 전 알림 - ${p.holderName}`,
          'END:VALARM',
          'BEGIN:VALARM',
          'TRIGGER:-P3D',
          'ACTION:DISPLAY',
          `DESCRIPTION:${cat} 만기 3일 전 알림 - ${p.holderName}`,
          'END:VALARM',
          'END:VEVENT'
        );
      });

      ics.push('END:VCALENDAR');
      const blob = new Blob([ics.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `보험만기일정_${toDateStr(new Date())}.ics`;
      a.click();
      URL.revokeObjectURL(url);
    }

    // JSON 백업 및 복원
    function backupJSON() {
      const blob = new Blob([JSON.stringify(policies, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `보험만기데이터_백업_${toDateStr(new Date())}.json`;
      a.click();
      URL.revokeObjectURL(url);
    }

    function restoreJSON(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const imported = JSON.parse(ev.target.result);
          if (Array.isArray(imported)) {
            policies = imported;
            saveToStorage();
            renderAll();
            alert(`총 ${policies.length}건의 만기 일정을 성공적으로 복원했습니다.`);
          } else {
            alert('올바른 백업 파일 형식이 아닙니다.');
          }
        } catch {
          alert('파일을 읽는 중 오류가 발생했습니다.');
        }
      };
      reader.readAsText(file);
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    // 앱 초기화
    initData();
    updateNotifButton();
    renderAll();
    setTimeout(() => checkUrgentAlerts(false), 400);
  </script>
</body>
</html>
