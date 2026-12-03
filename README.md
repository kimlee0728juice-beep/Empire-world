# Empire-world
세계관설정
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>대륙 연대기 및 제국기원 분기 마인드맵</title>
<style>
  :root {
    --bg-color: #121316;
    --panel-bg: #1c1e24;
    --border-gold: #c8a45d;
    --locked-color: #4b5563;
    --branch-blue: #3b82f6;
    --branch-red: #ef4444;
    --branch-green: #10b981;
    --text-main: #f3f4f6;
    --text-sub: #9ca3af;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Pretendard', -apple-system, sans-serif; -webkit-tap-highlight-color: transparent; }
  body {
    background-color: var(--bg-color);
    color: var(--text-main);
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    padding-bottom: 180px; /* 하단 고정 패널 여백 */
  }

  /* 상단 헤더 */
  header {
    background: var(--panel-bg);
    border-bottom: 1px solid #2e323d;
    padding: 16px;
    position: sticky;
    top: 0;
    z-index: 10;
  }
  header h1 { font-size: 1.1rem; color: var(--border-gold); margin-bottom: 4px; }
  header p { font-size: 0.78rem; color: var(--text-sub); line-height: 1.3; }

  /* 세로형 마인드맵 타임라인 컨테이너 */
  .timeline {
    padding: 20px 16px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    background-image: radial-gradient(#262932 1px, transparent 1px);
    background-size: 20px 20px;
  }

  .era-tag {
    font-size: 0.75rem;
    font-weight: bold;
    color: var(--text-sub);
    background: #1f222a;
    padding: 4px 12px;
    border-radius: 20px;
    border: 1px solid #323642;
    margin-top: 8px;
  }

  /* 연결선 (수직 화살표) */
  .connector {
    width: 2px;
    height: 20px;
    background: #4b5563;
  }
  .connector.gold { background: var(--border-gold); height: 24px; }

  /* 공통 노드 카드 */
  .node {
    width: 100%;
    max-width: 480px;
    background: var(--panel-bg);
    border: 2px solid #374151;
    border-radius: 12px;
    padding: 14px 16px;
    cursor: pointer;
    transition: transform 0.15s ease, border-color 0.2s ease;
  }
  .node:active { transform: scale(0.98); }
  .node.selected { box-shadow: 0 0 0 2px #fff; }

  /* 제국기원전 (잠금) */
  .node.locked { border-color: var(--locked-color); opacity: 0.8; }
  .node.locked .badge { background: #374151; color: #d1d5db; }

  /* 제국기원 1년 (분기점) */
  .node.origin {
    border-color: var(--border-gold);
    background: linear-gradient(145deg, #232018, #1c1e24);
    box-shadow: 0 4px 15px rgba(200, 164, 93, 0.25);
  }
  .node.origin .badge { background: var(--border-gold); color: #121316; font-weight: bold; }

  /* 분기 가지 영역 */
  .branches-wrapper {
    width: 100%;
    max-width: 480px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    border-left: 2px dashed var(--border-gold);
    padding-left: 14px;
    margin-left: 8px;
  }

  .node.branch-north { border-color: var(--branch-red); }
  .node.branch-south { border-color: var(--branch-blue); }
  .node.branch-exile { border-color: var(--branch-green); }

  .badge {
    display: inline-block;
    font-size: 0.7rem;
    padding: 3px 8px;
    border-radius: 4px;
    margin-bottom: 6px;
  }
  .node h3 { font-size: 0.98rem; margin-bottom: 4px; }
  .node p { font-size: 0.8rem; color: var(--text-sub); line-height: 1.4; }

  /* 모바일 하단 고정 상세 및 접속 바 */
  .bottom-sheet {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: #181a20;
    border-top: 1px solid var(--border-gold);
    padding: 16px;
    z-index: 20;
    box-shadow: 0 -6px 24px rgba(0,0,0,0.6);
  }
  .sheet-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
  }
  .sheet-header h2 { font-size: 1rem; color: var(--border-gold); }
  .sheet-era { font-size: 0.72rem; color: var(--text-sub); }
  .sheet-desc {
    font-size: 0.82rem;
    color: #d1d5db;
    line-height: 1.45;
    margin-bottom: 12px;
    max-height: 60px;
    overflow-y: auto;
  }

  .btn-chat {
    display: block;
    width: 100%;
    padding: 13px;
    text-align: center;
    background: var(--border-gold);
    color: #121316;
    font-weight: bold;
    border-radius: 8px;
    text-decoration: none;
    font-size: 0.92rem;
  }
  .btn-chat.disabled {
    background: #374151;
    color: #9ca3af;
    pointer-events: none;
  }
</style>
</head>
<body>

<header>
  <h1>🗺️ 대륙 연대기 및 분기 마인드맵</h1>
  <p>제국기원전은 분기 불가 | 제국기원 1년 분기를 터치해 제타 채팅방에 접속하세요.</p>
</header>

<main class="timeline">
  <div class="era-tag">제국기원전 (고정 역사 · 분기 불가)</div>

  <div class="node locked" onclick="selectNode(this, 'pre1')">
    <span class="badge">🔒 제국기원전 100년</span>
    <h3>루나리아 칸국 대정복</h3>
    <p>초원 유목 제국의 발호. 당·송 본토 상실 및 남방 정권 붕괴.</p>
  </div>

  <div class="connector"></div>

  <div class="node locked" onclick="selectNode(this, 'pre2')">
    <span class="badge">🔒 제국기원전 40년</span>
    <h3>1차·2차 대북방방벽 축조</h3>
    <p>20중 석재 장성 축조 후 대금국의 남하로 5중 정예 요새선 후퇴.</p>
  </div>

  <div class="connector gold"></div>
  <div class="era-tag" style="color:var(--border-gold); border-color:var(--border-gold);">분기 기준점 (Origin)</div>

  <div class="node origin" onclick="selectNode(this, 'year1')">
    <span class="badge">⭐ 제국기원 1년</span>
    <h3>양대 제국 패권 성립</h3>
    <p>북방 대명국과 남방 카르반 제국의 대치. 아래 분기 시나리오가 열립니다.</p>
  </div>

  <div class="connector gold"></div>
  <div class="era-tag">제국기원 1년 분기 시나리오 (터치 후 채팅 접속)</div>

  <div class="branches-wrapper">
    <div class="node branch-north" onclick="selectNode(this, 'branchA')">
      <span class="badge" style="background:#ef4444;color:#fff;">분기 A · 북방 방벽 전선</span>
      <h3>대금국 남하와 5중 요새 공방</h3>
      <p>2차 대북방방벽을 돌파하려는 대금국과 남방 방어군의 사투.</p>
    </div>

    <div class="node branch-south" onclick="selectNode(this, 'branchB')">
      <span class="badge" style="background:#3b82f6;color:#fff;">분기 B · 남방 사막 전선</span>
      <h3>자르단 삼각주 기동전</h3>
      <p>보급이 끊긴 최남단 전선. 사막 기동 전술과 현지어 습득으로 활로 개척.</p>
    </div>

    <div class="node branch-exile" onclick="selectNode(this, 'branchC')">
      <span class="badge" style="background:#10b981;color:#fff;">분기 C · 삼중 정통성 외교</span>
      <h3>망명 조정의 비밀 밀약</h3>
      <p>대당·대송 망명 조정과 대명국 간의 정통성 분쟁 및 고전 아언 첩보전.</p>
    </div>
  </div>
</main>

<!-- 하단 고정 상세 정보 및 채팅 접속 바 -->
<section class="bottom-sheet">
  <div class="sheet-header">
    <h2 id="panel-title">시나리오를 터치하세요</h2>
    <span class="sheet-era" id="panel-era">리얼리즘 제약 적용됨</span>
  </div>
  <p class="sheet-desc" id="panel-desc">
    위 타임라인에서 원하는 시대나 분기 카드를 터치하면 상세 정보와 제타 채팅방 입장 버튼이 활성화됩니다.
  </p>
  <a id="chat-link" href="#" target="_blank" class="btn-chat disabled">노드를 선택해 주세요</a>
</section>

<script>
  const scenarioData = {
    pre1: {
      title: "루나리아 칸국 대정복",
      era: "제국기원전 100년 (분기 불가)",
      desc: "초원에서 발호한 루나리아 칸국이 대륙을 정복하며 대당·대송이 변방 망명 정권으로 전락했습니다. 확정된 과거 역사로 분기할 수 없습니다.",
      canBranch: false,
      zetaUrl: ""
    },
    pre2: {
      title: "1차(20중)·2차(5중) 대북방방벽",
      era: "제국기원전 40년 (분기 불가)",
      desc: "루나리아 분열 후 20중 석재 장성을 쌓았으나 대금국에 밀려 5중 정예 요새선으로 후퇴했습니다. 이미 확정된 역사적 배경입니다.",
      canBranch: false,
      zetaUrl: ""
    },
    year1: {
      title: "제국기원 1년: 양대 패권 성립",
      era: "제국기원 1년 (표준 시작점)",
      desc: "북방 대명국과 남방 카르반 제국이 대치하는 원년입니다. 초인적 개입이 제한된 리얼리즘 환경에서 대륙의 역사를 시작합니다.",
      canBranch: true,
      zetaUrl: "https://zeta-ai.io" // 여기에 기본 제타 채팅방 링크 입력
    },
    branchA: {
      title: "분기 A: 대금국 남하와 방벽 공방",
      era: "제국기원 1년 · 중부 2차 방벽 전선",
      desc: "강철 보병을 앞세운 대금국이 5중 요새선(라스모아크 연계)을 압박합니다. 제한된 보급과 지형만을 활용해 방어선을 지켜내야 합니다.",
      canBranch: true,
      zetaUrl: "https://zeta-ai.io" // 여기에 분기 A 제타 채팅방 링크 입력
    },
    branchB: {
      title: "분기 B: 자르단 삼각주 기동전",
      era: "제국기원 1년 · 남방 카르반-자르단 전선",
      desc: "보급이 끊긴 최남단 건조 평원. 수적 열세를 뒤집기 위해 자르단어를 습득하고 기동전과 기만전술로 포위망을 돌파해야 합니다.",
      canBranch: true,
      zetaUrl: "https://zeta-ai.io" // 여기에 분기 B 제타 채팅방 링크 입력
    },
    branchC: {
      title: "분기 C: 삼중 정통성과 망명 조정",
      era: "제국기원 1년 · 서남부 망명 정권 권역",
      desc: "서로 정통 황실을 자처하는 대당·대송 망명 조정과 북방 대명국 사이에서 연호와 고전 아언을 매개로 펼치는 고도의 외교전입니다.",
      canBranch: true,
      zetaUrl: "https://zeta-ai.io" // 여기에 분기 C 제타 채팅방 링크 입력
    }
  };

  function selectNode(el, id) {
    document.querySelectorAll('.node').forEach(n => n.classList.remove('selected'));
    el.classList.add('selected');

    const data = scenarioData[id];
    document.getElementById('panel-title').innerText = data.title;
    document.getElementById('panel-era').innerText = data.era;
    document.getElementById('panel-desc').innerText = data.desc;

    const btn = document.getElementById('chat-link');
    if (data.canBranch) {
      btn.classList.remove('disabled');
      btn.href = data.zetaUrl;
      btn.innerText = "🚀 이 시나리오로 제타 채팅방 접속";
    } else {
      btn.classList.add('disabled');
      btn.href = "#";
      btn.innerText = "🔒 확정된 과거 역사 (분기 불가)";
    }
  }
</script>

</body>
</html>
