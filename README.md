
준비물 (내 컴퓨터 웹 브라우저에서 1분 컷)

• haxball.com 에 접속해 로봇 인증 후 나오는 토큰(thr1.AAAA...)을 복사해 둡니다.
1단계: 오라클 서버 접속 및 프로그램 한 방에 설치

오라클 서버 검은 창(SSH)을 열고 아래 명령어를 통째로 복사해 붙여넣고 Enter를 누릅니다. (약 2분 소요)
sudo apt update && sudo apt install -y chromium-browser fonts-nanum curl && curl -fsSL https://nodesource.com | sudo -E bash - && sudo apt install -y nodejs && sudo npm install -g pm2 && mkdir -p ~/haxball && cd ~/haxball && npm init -y && PUPPETEER_SKIP_DOWNLOAD=true npm install puppeteer
2단계: 방 코드 파일(server.js) 자동 생성 (긴 코드 볼 필요 없음)

터미널에서 빈 편집기를 열고 코드를 집어넣는 대신, 아래 명령어에서 토큰붙여넣기 부분만 아까 복사한 토큰으로 바꿔서 통째로 붙여넣고 Enter를 누르세요.
cat << 'EOF' > ~/haxball/server.js
const puppeteer = require('puppeteer');
const HEADLESS_TOKEN = "토큰붙여넣기";
const ADMIN_PASSWORD = "523";
const MAX_ACTIVE_PLAYERS = 8;

(async () => {
  const browser = await puppeteer.launch({
    executablePath: '/usr/bin/chromium-browser',
    headless: "new",
    args: ['--no-sandbox', '--disable-setuid-sandbox', '--disable-dev-shm-usage', '--disable-gpu']
  });
  const hostPage = await browser.newPage();
  let roomLink = null, botPages = [], isAdjustingBots = false;

  hostPage.on('console', async (msg) => {
    const text = msg.text();
    if (text.startsWith('ROOM_LINK:')) {
      roomLink = text.replace('ROOM_LINK:', '').trim();
      console.log(`✅ 방 생성 완료: ${roomLink}`);
      adjustBots(0);
    } else if (text.startsWith('HUMAN_COUNT:')) {
      adjustBots(parseInt(text.replace('HUMAN_COUNT:', '').trim()));
    }
  });

  async function adjustBots(humanCount) {
    if (!roomLink || isAdjustingBots) return;
    isAdjustingBots = true;
    try {
      const target = humanCount >= MAX_ACTIVE_PLAYERS ? 0 : Math.min(7, MAX_ACTIVE_PLAYERS - humanCount);
      while (botPages.length < target) {
        botPages.push(await spawnAiBot(browser, roomLink, `[AI] 봇_${botPages.length + 1}`));
        console.log(`🤖 AI 투입 (${botPages.length}/${target})`);
      }
      while (botPages.length > target) {
        await botPages.pop().close();
        console.log(`👋 AI 퇴장 (남은 AI: ${botPages.length})`);
      }
    } catch (e) {} finally { isAdjustingBots = false; }
  }

  await hostPage.goto('https://haxball.com', { waitUntil: 'networkidle2' });
  await hostPage.evaluate((token, adminPw) => {
    const room = HBInit({
      roomName: "🇰🇷 4v4 자동 로테이션 | 5초 잠수킥 | AI자동투입 | !도움",
      maxPlayers: 16, public: true, noPlayer: true, token: token,
      geo: { code: "KR", lat: 37.5665, lon: 126.9780 }
    });
    const TEAM_SIZE = 4, AFK_LIMIT_SEC = 5;
    room.setDefaultStadium("Big"); room.setScoreLimit(3); room.setTimeLimit(3);
    let queue = [], lastActive = {}, isGoalCelebration = false, voteKick = { active: false, targetId: null, voters: new Set() };
    const isBot = p => p.name.startsWith("[AI]");
    const reportHumans = () => console.log(`HUMAN_COUNT:${room.getPlayerList().filter(p => !isBot(p)).length}`);

    room.onRoomLink = link => console.log(`ROOM_LINK:${link}`);
    room.onPlayerJoin = p => {
      lastActive[p.id] = Date.now();
      if (!isBot(p)) {
        const aiIdx = queue.findIndex(id => room.getPlayer(id) && isBot(room.getPlayer(id)));
        aiIdx !== -1 ? queue.splice(aiIdx, 0, p.id) : queue.push(p.id);
        room.sendAnnouncement(`👋 ${p.name}님 환영합니다! (!도움 입력 시 명령어 확인)`, p.id, 0x00FF00);
      } else queue.push(p.id);
      reportHumans(); balanceTeams();
    };
    room.onPlayerLeave = p => { queue = queue.filter(id => id !== p.id); delete lastActive[p.id]; reportHumans(); balanceTeams(); };
    room.onPlayerInput = (p, input) => { if (input !== 0) lastActive[p.id] = Date.now(); };
    room.onTeamGoal = () => isGoalCelebration = true;
    room.onPositionsReset = room.onGameStart = () => { isGoalCelebration = false; const now = Date.now(); room.getPlayerList().forEach(p => lastActive[p.id] = now); };

    room.onTeamVictory = scores => {
      const win = scores.red > scores.blue ? 1 : 2, lose = win === 1 ? 2 : 1;
      room.sendAnnouncement(`🏆 ${win === 1 ? "RED" : "BLUE"} 승리! 패배 팀은 대기열 맨 뒤로 이동합니다.`, null, 0x00FFFF, "bold");
      setTimeout(() => {
        room.stopGame();
        room.getPlayerList().filter(p => p.team === lose).forEach(p => { room.setPlayerTeam(p.id, 0); queue = queue.filter(id => id !== p.id); queue.push(p.id); });
        fillTeam(lose, TEAM_SIZE); balanceTeams();
      }, 3000);
    };

    function fillTeam(team, count) {
      for (let i = 0; i < count; i++) {
        if (!queue.length) break;
        const id = queue.shift(), p = room.getPlayer(id);
        if (p && p.team === 0) { room.setPlayerTeam(id, team); lastActive[id] = Date.now(); } else i--;
      }
    }

    function balanceTeams() {
      let r = room.getPlayerList().filter(p => p.team === 1).length, b = room.getPlayerList().filter(p => p.team === 2).length;
      while (r < TEAM_SIZE && queue.length) { fillTeam(1, 1); r++; }
      while (b < TEAM_SIZE && queue.length) { fillTeam(2, 1); b++; }
      if (r > 0 && b > 0 && !room.getScores()) room.startGame();
    }

    setInterval(() => {
      if (!room.getScores() || isGoalCelebration) return;
      const now = Date.now();
      room.getPlayerList().filter(p => (p.team === 1 || p.team === 2) && !isBot(p)).forEach(p => {
        if (lastActive[p.id] && now - lastActive[p.id] >= AFK_LIMIT_SEC * 1000) {
          const t = p.team; room.kickPlayer(p.id, "5초 잠수 자동 퇴장", false); fillTeam(t, 1);
        }
      });
    }, 1000);

    setInterval(() => {
      const ball = room.getBallPosition(); if (!ball) return;
      room.getPlayerList().filter(p => (p.team === 1 || p.team === 2) && isBot(p) && p.position).forEach(p => {
        room.sendAnnouncement(`AI_DATA:${JSON.stringify({ bx: Math.round(ball.x), by: Math.round(ball.y), px: Math.round(p.position.x), py: Math.round(p.position.y), t: p.team })}`, p.id, 0x000000);
      });
    }, 100);

    room.onPlayerChat = (p, msg) => {
      if (msg === "!도움") {
        room.sendAnnouncement("📌 !목록 | !대기열 | !투표킥 #번호 | !어드민 비밀번호", p.id, 0x00FFFF, "bold"); return false;
      }
      if (msg.startsWith("!어드민 ")) {
        if (msg.replace("!어드민 ", "").trim() === adminPw) { room.setPlayerAdmin(p.id, true); room.sendAnnouncement("👑 관리자 지급", p.id, 0xFFD700); }
        else room.sendAnnouncement("❌ 비밀번호 오류", p.id, 0xFF5555);
        return false;
      }
      if (msg === "!목록") { room.sendAnnouncement("📋 " + room.getPlayerList().map(x => `[#${x.id}]${x.name}`).join(", "), p.id, 0xFFFF00); return false; }
      if (msg === "!대기열") { room.sendAnnouncement("⏳ " + (queue.length ? queue.map((id, i) => `${i+1}.${room.getPlayer(id)?.name}`).join("→") : "없음"), p.id, 0xFFFF00); return false; }
      if (msg.startsWith("!투표킥 ")) {
        const tid = parseInt(msg.replace("!투표킥 ", "").replace("#", "").trim()), target = room.getPlayer(tid);
        if (!target || target.admin || isBot(target)) { room.sendAnnouncement("❌ 대상 번호 오류", p.id, 0xFF5555); return false; }
        if (!voteKick.active || voteKick.targetId !== tid) {
          voteKick = { active: true, targetId: tid, voters: new Set([p.id]) };
          room.sendAnnouncement(`🚨 [${target.name}] 추방 투표! '!투표킥 #${tid}' 입력`, null, 0xFF8800, "bold");
        } else voteKick.voters.add(p.id);
        const need = Math.floor(room.getPlayerList().filter(x => !isBot(x)).length / 2) + 1;
        if (voteKick.voters.size >= need) { room.kickPlayer(tid, "투표 추방", false); voteKick = { active: false, targetId: null, voters: new Set() }; }
        else room.sendAnnouncement(`🗳️ 투표: ${voteKick.voters.size}/${need}`, null, 0xFF8800);
        return false;
      }
    };
  }, HEADLESS_TOKEN, ADMIN_PASSWORD);
})();

async function spawnAiBot(browser, roomLink, botName) {
  const page = await browser.newPage();
  await page.goto(roomLink, { waitUntil: 'networkidle2' });
  await page.waitForSelector('iframe');
  const frame = page.frames().find(f => f.url().includes('game.html'));
  await frame.waitForSelector('input[type="text"]');
  await frame.type('input[type="text"]', botName);
  await frame.click('button');
  await frame.evaluate(() => {
    const keys = { ArrowUp: false, ArrowDown: false, ArrowLeft: false, ArrowRight: false, KeyX: false };
    const setKey = (c, v) => { if (keys[c] !== v) { keys[c] = v; window.dispatchEvent(new KeyboardEvent(v ? 'keydown' : 'keyup', { code: c })); } };
    const obs = new MutationObserver(ms => ms.forEach(m => m.addedNodes.forEach(n => {
      const t = n.textContent || "";
      if (t.startsWith("AI_DATA:")) {
        try {
          const d = JSON.parse(t.replace("AI_DATA:", "")); n.remove();
          const dx = (d.bx + (d.t === 1 ? -18 : 18)) - d.px, dy = d.by - d.py;
          setKey('ArrowRight', dx > 10); setKey('ArrowLeft', dx < -10); setKey('ArrowDown', dy > 10); setKey('ArrowUp', dy < -10);
          setKey('KeyX', Math.hypot(d.bx - d.px, d.by - d.py) < 32);
        } catch (e) {}
      }
    })));
    const iv = setInterval(() => { const b = document.querySelector('.log'); if (b) { obs.observe(b, { childList: true }); clearInterval(iv); } }, 500);
  });
  return page;
}
EOF
3단계: 24시간 실행 시작 (마지막 명령어)

아래 명령어를 붙여넣으면 방이 켜지고, 내 컴퓨터를 꺼도 24시간 유지됩니다
pm2 start ~/haxball/server.js --name "haxball-room" && pm2 save && pm2 logs haxball-room
화면에 ✅ 방 생성 완료가 뜨면 Ctrl + C로 로그 창만 닫고, 헥스볼 게임 방 목록에서 내 방에 들어가 !어드민 523을 치시면 됩니다.
이 3단계 순서대로 진행하실 때 막히는 부분이 생기면 어느 단계에서 어떤 메시지가 뜨는지만 말씀해 주세요!
