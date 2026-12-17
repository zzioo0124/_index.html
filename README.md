# index.html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>내 링크 & 도구 모음</title>
  <style>
    :root {
      --bg: #f4f5f7;
      --surface: #ffffff;
      --surface-alt: #faf8f5;
      --text: #18181b;
      --muted: #6b7280;
      --border: #e5e7eb;
      --accent: #2563eb;
      --accent-soft: #eff6ff;
      --header-trending: linear-gradient(90deg, #86efac, #93c5fd, #f9a8d4);
      --header-fav: #f472b6;
      --header-sponsor: #818cf8;
      --header-new: #5eead4;
      --header-writing: #fca5a5;
      --header-image: #fdba74;
    }

    body.dark {
      --bg: #111827;
      --surface: #1f2937;
      --surface-alt: #182232;
      --text: #f9fafb;
      --muted: #9ca3af;
      --border: #374151;
      --accent: #60a5fa;
      --accent-soft: #1e3a8a;
      --header-trending: linear-gradient(90deg, #15803d, #1d4ed8, #be185d);
      --header-fav: #db2777;
      --header-sponsor: #4f46e5;
      --header-new: #0d9488;
      --header-writing: #e11d48;
      --header-image: #ea580c;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 0 0 48px;
      font-family: "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
      background: var(--bg);
      color: var(--text);
      transition: background 0.2s ease, color 0.2s ease;
    }

    .app-shell {
      max-width: 920px;
      margin: 0 auto;
      background: var(--surface);
      min-height: 100vh;
      box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06);
    }

    /* 상단바 */
    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      background: var(--surface);
      z-index: 10;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      font-size: 17px;
      letter-spacing: -0.3px;
    }

    .topbar-actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .icon-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      border-radius: 8px;
      padding: 7px 11px;
      font-size: 13px;
      cursor: pointer;
    }

    .icon-btn.primary {
      background: var(--accent);
      color: #ffffff;
      border-color: var(--accent);
      font-weight: 600;
    }

    /* 검색 및 필터 영역 */
    .toolbar {
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      background: var(--surface-alt);
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .search-box {
      flex: 1;
      min-width: 200px;
      padding: 8px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--surface);
      color: var(--text);
      font-size: 14px;
    }

    .filter-select {
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--surface);
      color: var(--text);
      font-size: 13px;
    }

    /* 새 링크 추가 폼 */
    .add-panel {
      display: none;
      padding: 14px 16px;
      border-bottom: 1px solid var(--border);
      background: var(--accent-soft);
    }

    .add-panel.open {
      display: block;
    }

    .add-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 8px;
      margin-bottom: 10px;
    }

    .add-grid input,
    .add-grid select {
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--surface);
      color: var(--text);
      font-size: 13px;
    }

    /* 2단 보드 레이아웃 */
    .board {
      display: grid;
      grid-template-columns: 1fr 1fr;
    }

    @media (max-width: 720px) {
      .board {
        grid-template-columns: 1fr;
      }
    }

    .col {
      border-right: 1px solid var(--border);
    }

    .col:last-child {
      border-right: none;
    }

    .section-header {
      padding: 11px 14px;
      font-weight: 800;
      font-size: 15px;
      color: #111827;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }

    .section-header:first-child {
      border-top: none;
    }

    .hdr-trending { background: var(--header-trending); }
    .hdr-fav { background: var(--header-fav); }
    .hdr-sponsor { background: var(--header-sponsor); color: #ffffff; }
    .hdr-new { background: var(--header-new); }
    .hdr-writing { background: var(--header-writing); }
    .hdr-image { background: var(--header-image); }

    .item-list {
      list-style: none;
      margin: 0;
      padding: 0;
    }

    .item-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 11px 14px;
      border-bottom: 1px solid var(--border);
      background: var(--surface);
    }

    .item-row:nth-child(even) {
      background: var(--surface-alt);
    }

    .item-link {
      color: var(--text);
      text-decoration: underline;
      text-underline-offset: 3px;
      font-size: 15px;
      font-weight: 500;
      word-break: break-all;
    }

    .item-link:hover {
      color: var(--accent);
    }

    .item-meta {
      font-size: 12px;
      color: var(--muted);
      margin-top: 2px;
    }

    .item-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .mini-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      border-radius: 6px;
      padding: 4px 8px;
      font-size: 12px;
      cursor: pointer;
    }

    .mini-btn.active {
      background: #fef08a;
      color: #111827;
      border-color: #eab308;
      font-weight: 700;
    }

    .empty-box {
      padding: 18px 14px;
      color: var(--muted);
      font-size: 13px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
    }

    .plus-btn {
      width: 28px;
      height: 28px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-size: 18px;
      line-height: 1;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- 상단바 -->
    <header class="topbar">
      <div class="brand">
        <span>한국어 링크 모음판</span>
      </div>
      <div class="topbar-actions">
        <button id="toggleAddBtn" class="icon-btn primary">+ 링크 추가</button>
        <button id="themeBtn" class="icon-btn">다크 모드</button>
      </div>
    </header>

    <!-- 검색 및 카테고리 필터 -->
    <div class="toolbar">
      <input
        type="text"
        id="searchInput"
        class="search-box"
        placeholder="이름이나 설명으로 링크 검색..."
      />
      <select id="categoryFilter" class="filter-select">
        <option value="전체">전체 카테고리</option>
        <option value="이번 주 인기">이번 주 인기</option>
        <option value="추천 스폰서">추천 스폰서</option>
        <option value="새로 추가된 도구">새로 추가된 도구</option>
        <option value="글쓰기 · 콘텐츠">글쓰기 · 콘텐츠</option>
        <option value="이미지 생성">이미지 생성</option>
      </select>
      <button id="resetFilterBtn" class="icon-btn">초기화</button>
    </div>

    <!-- 새 링크 추가 패널 -->
    <section id="addPanel" class="add-panel">
      <div class="add-grid">
        <input type="text" id="newName" placeholder="사이트·도구 이름 (예: 노션)" />
        <input type="url" id="newUrl" placeholder="주소 (https://...)" />
        <select id="newCategory">
          <option value="이번 주 인기">이번 주 인기</option>
          <option value="추천 스폰서">추천 스폰서</option>
          <option value="새로 추가된 도구">새로 추가된 도구</option>
          <option value="글쓰기 · 콘텐츠">글쓰기 · 콘텐츠</option>
          <option value="이미지 생성">이미지 생성</option>
        </select>
        <input type="text" id="newNote" placeholder="간단 메모 (선택)" />
      </div>
      <div style="display: flex; gap: 8px; justify-content: flex-end;">
        <button id="cancelAddBtn" class="icon-btn">취소</button>
        <button id="saveNewBtn" class="icon-btn primary">목록에 저장</button>
      </div>
    </section>

    <!-- 본문 2단 보드 -->
    <main class="board">
      <!-- 왼쪽 열 -->
      <div class="col">
        <div class="section-header hdr-trending">
          <span>이번 주 인기</span>
          <span id="countTrending"></span>
        </div>
        <ul id="listTrending" class="item-list"></ul>

        <div class="section-header hdr-sponsor">
          <span>추천 스폰서</span>
          <span id="countSponsor"></span>
        </div>
        <ul id="listSponsor" class="item-list"></ul>

        <div class="section-header hdr-new">
          <span>새로 추가된 도구</span>
          <span id="countNew"></span>
        </div>
        <ul id="listNew" class="item-list"></ul>
      </div>

      <!-- 오른쪽 열 -->
      <div class="col">
        <div class="section-header hdr-fav">
          <span>즐겨찾기</span>
          <span id="countFav"></span>
        </div>
        <ul id="listFav" class="item-list"></ul>

        <div class="section-header hdr-writing">
          <span>글쓰기 · 콘텐츠</span>
          <span id="countWriting"></span>
        </div>
        <ul id="listWriting" class="item-list"></ul>

        <div class="section-header hdr-image">
          <span>이미지 생성</span>
          <span id="countImage"></span>
        </div>
        <ul id="listImage" class="item-list"></ul>
      </div>
    </main>
  </div>

  <script>
    const 저장키_항목 = "kr_link_board_items_v1";
    const 저장키_즐겨찾기 = "kr_link_board_favs_v1";
    const 저장키_테마 = "kr_link_board_theme_v1";

    const 기본항목들 = [
      { id: "t1", name: "챗지피티 (ChatGPT)", url: "https://chatgpt.com", category: "이번 주 인기", note: "대화·요약·아이디어 정리" },
      { id: "t2", name: "런웨이 (Runway)", url: "https://runwayml.com", category: "이번 주 인기", note: "영상 제작 도구" },
      { id: "t3", name: "깃허브 코파일럿 (GitHub Copilot)", url: "https://github.com/features/copilot", category: "이번 주 인기", note: "코드 작성 보조" },

      { id: "s1", name: "퍼플렉시티 프로 (Perplexity)", url: "https://www.perplexity.ai", category: "추천 스폰서", note: "출처 기반 검색" },
      { id: "s2", name: "프레이머 AI (Framer)", url: "https://www.framer.com", category: "추천 스폰서", note: "웹사이트 제작" },

      { id: "n1", name: "애드크리에이티브 AI", url: "https://www.adcreative.ai", category: "새로 추가된 도구", note: "2026년 4월 27일 추가" },
      { id: "n2", name: "오코야 (Ocoya)", url: "https://www.ocoya.com", category: "새로 추가된 도구", note: "2026년 4월 26일 추가" },
      { id: "n3", name: "갈릴레오 AI", url: "https://www.usegalileo.ai", category: "새로 추가된 도구", note: "2026년 4월 25일 추가" },
      { id: "n4", name: "릴룸 AI (Relume)", url: "https://www.relume.io", category: "새로 추가된 도구", note: "2026년 4월 24일 추가" },

      { id: "w1", name: "클로드 (Claude)", url: "https://claude.ai", category: "글쓰기 · 콘텐츠", note: "긴 글 작성 및 분석" },
      { id: "w2", name: "제미나이 (Gemini)", url: "https://gemini.google.com", category: "글쓰기 · 콘텐츠", note: "검색·문서·창작 보조" },
      { id: "w3", name: "그래머리 (Grammarly)", url: "https://www.grammarly.com", category: "글쓰기 · 콘텐츠", note: "문장 교정" },
      { id: "w4", name: "노션 (Notion)", url: "https://www.notion.so", category: "글쓰기 · 콘텐츠", note: "노트 및 프로젝트 관리" },

      { id: "i1", name: "달리 (DALL-E)", url: "https://openai.com/dall-e", category: "이미지 생성", note: "텍스트로 그림 생성" },
      { id: "i2", name: "미드저니 (Midjourney)", url: "https://www.midjourney.com", category: "이미지 생성", note: "고화질 아트 생성" }
    ];

    let 항목목록 = JSON.parse(localStorage.getItem(저장키_항목) || "null");
    if (!Array.isArray(항목목록)) {
      항목목록 = 기본항목들;
      localStorage.setItem(저장키_항목, JSON.stringify(항목목록));
    }

    let 즐겨찾기목록 = JSON.parse(localStorage.getItem(저장키_즐겨찾기) || "[]");
    if (!Array.isArray(즐겨찾기목록)) 즐겨찾기목록 = [];

    // 테마 전환
    const 테마버튼 = document.getElementById("themeBtn");
    function 테마적용(모드) {
      if (모드 === "dark") {
        document.body.classList.add("dark");
        테마버튼.textContent = "라이트 모드";
      } else {
        document.body.classList.remove("dark");
        테마버튼.textContent = "다크 모드";
      }
      localStorage.setItem(저장키_테마, 모드);
    }
    테마적용(localStorage.getItem(저장키_테마) === "dark" ? "dark" : "light");
    테마버튼.addEventListener("click", () => {
      테마적용(document.body.classList.contains("dark") ? "light" : "dark");
    });

    // 새 링크 추가 폼 제어
    const 추가패널 = document.getElementById("addPanel");
    const 추가토글버튼 = document.getElementById("toggleAddBtn");
    const 취소버튼 = document.getElementById("cancelAddBtn");
    const 저장버튼 = document.getElementById("saveNewBtn");

    추가토글버튼.addEventListener("click", () => {
      추가패널.classList.toggle("open");
    });
    취소버튼.addEventListener("click", () => {
      추가패널.classList.remove("open");
    });

    저장버튼.addEventListener("click", () => {
      const 이름 = document.getElementById("newName").value.trim();
      let 주소 = document.getElementById("newUrl").value.trim();
      const 카테고리 = document.getElementById("newCategory").value;
      const 메모 = document.getElementById("newNote").value.trim();

      if (!이름 || !주소) {
        alert("이름과 주소를 모두 입력해 주세요.");
        return;
      }
      if (!/^https?:\/\//i.test(주소)) {
        주소 = "https://" + 주소;
      }

      const 새항목 = {
        id: "custom_" + Date.now(),
        name: 이름,
        url: 주소,
        category: 카테고리,
        note: 메모 || "사용자 추가 링크",
        custom: true
      };

      항목목록.unshift(새항목);
      localStorage.setItem(저장키_항목, JSON.stringify(항목목록));

      document.getElementById("newName").value = "";
      document.getElementById("newUrl").value = "";
      document.getElementById("newNote").value = "";
      추가패널.classList.remove("open");
      화면그리기();
    });

    // 검색 및 필터
    const 검색창 = document.getElementById("searchInput");
    const 카테고리필터 = document.getElementById("categoryFilter");
    const 필터초기화버튼 = document.getElementById("resetFilterBtn");

    검색창.addEventListener("input", 화면그리기);
    카테고리필터.addEventListener("change", 화면그리기);
    필터초기화버튼.addEventListener("click", () => {
      검색창.value = "";
      카테고리필터.value = "전체";
      화면그리기();
    });

    function 즐겨찾기토글(id) {
      if (즐겨찾기목록.includes(id)) {
        즐겨찾기목록 = 즐겨찾기목록.filter((item) => item !== id);
      } else {
        즐겨찾기목록.push(id);
      }
      localStorage.setItem(저장키_즐겨찾기, JSON.stringify(즐겨찾기목록));
      화면그리기();
    }

    function 항목삭제(id) {
      항목목록 = 항목목록.filter((item) => item.id !== id);
      즐겨찾기목록 = 즐겨찾기목록.filter((favId) => favId !== id);
      localStorage.setItem(저장키_항목, JSON.stringify(항목목록));
      localStorage.setItem(저장키_즐겨찾기, JSON.stringify(즐겨찾기목록));
      화면그리기();
    }

    function 목록그리기(대상울, 카운트영역, 목록데이터, 빈문구, 추가버튼보이기 = false) {
      대상울.innerHTML = "";
      카운트영역.textContent = 목록데이터.length ? `${목록데이터.length}개` : "";

      if (목록데이터.length === 0) {
        const li = document.createElement("li");
        li.className = "empty-box";
        const span = document.createElement("span");
        span.textContent = 빈문구;
        li.appendChild(span);

        if (추가버튼보이기) {
          const plus = document.createElement("button");
          plus.className = "plus-btn";
          plus.textContent = "+";
          plus.title = "링크 추가 열기";
          plus.addEventListener("click", () => 추가패널.classList.add("open"));
          li.appendChild(plus);
        }
        대상울.appendChild(li);
        return;
      }

      목록데이터.forEach((항목) => {
        const li = document.createElement("li");
        li.className = "item-row";

        const 왼쪽 = document.createElement("div");
        const 링크 = document.createElement("a");
        링크.className = "item-link";
        링크.href = 항목.url;
        링크.target = "_blank";
        링크.rel = "noopener noreferrer";
        링크.textContent = 항목.name;

        const 설명 = document.createElement("div");
        설명.className = "item-meta";
        설명.textContent = 항목.note || 항목.category;

        왼쪽.appendChild(링크);
        왼쪽.appendChild(설명);

        const 오른쪽 = document.createElement("div");
        오른쪽.className = "item-actions";

        const 찜여부 = 즐겨찾기목록.includes(항목.id);
        const 찜버튼 = document.createElement("button");
        찜버튼.className = 찜여부 ? "mini-btn active" : "mini-btn";
        찜버튼.textContent = 찜여부 ? "저장됨" : "즐겨찾기";
        찜버튼.addEventListener("click", () => 즐겨찾기토글(항목.id));
        오른쪽.appendChild(찜버튼);

        if (항목.custom) {
          const 삭제버튼 = document.createElement("button");
          삭제버튼.className = "mini-btn";
          삭제버튼.textContent = "삭제";
          삭제버튼.addEventListener("click", () => 항목삭제(항목.id));
          오른쪽.appendChild(삭제버튼);
        }

        li.appendChild(왼쪽);
        li.appendChild(오른쪽);
        대상울.appendChild(li);
      });
    }

    function 화면그리기() {
      const 검색어 = 검색창.value.trim().toLowerCase();
      const 선택카테고리 = 카테고리필터.value;

      const 필터링된항목 = 항목목록.filter((항목) => {
        const 카테고리일치 = 선택카테고리 === "전체" || 항목.category === 선택카테고리;
        const 검색일치 =
          !검색어 ||
          항목.name.toLowerCase().includes(검색어) ||
          (항목.note && 항목.note.toLowerCase().includes(검색어)) ||
          항목.category.toLowerCase().includes(검색어);
        return 카테고리일치 && 검색일치;
      });

      const 즐겨찾기항목들 = 항목목록.filter((항목) => {
        if (!즐겨찾기목록.includes(항목.id)) return false;
        if (!검색어) return true;
        return (
          항목.name.toLowerCase().includes(검색어) ||
          (항목.note && 항목.note.toLowerCase().includes(검색어))
        );
      });

      목록그리기(
        document.getElementById("listFav"),
        document.getElementById("countFav"),
        즐겨찾기항목들,
        "아직 즐겨찾기가 없어요",
        true
      );
      목록그리기(
        document.getElementById("listTrending"),
        document.getElementById("countTrending"),
        필터링된항목.filter((x) => x.category === "이번 주 인기"),
        "표시할 항목이 없어요"
      );
      목록그리기(
        document.getElementById("listSponsor"),
        document.getElementById("countSponsor"),
        필터링된항목.filter((x) => x.category === "추천 스폰서"),
        "표시할 항목이 없어요"
      );
      목록그리기(
        document.getElementById("listNew"),
        document.getElementById("countNew"),
        필터링된항목.filter((x) => x.category === "새로 추가된 도구"),
        "표시할 항목이 없어요"
      );
      목록그리기(
        document.getElementById("listWriting"),
        document.getElementById("countWriting"),
        필터링된항목.filter((x) => x.category === "글쓰기 · 콘텐츠"),
        "표시할 항목이 없어요"
      );
      목록그리기(
        document.getElementById("listImage"),
        document.getElementById("countImage"),
        필터링된항목.filter((x) => x.category === "이미지 생성"),
        "표시할 항목이 없어요"
      );
    }

    화면그리기();
  </script>
</body>
</html>
