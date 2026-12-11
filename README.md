"use strict";

const ROOMNAME = "4v4 Hot Huge 봇방";
const DESCRIPTION = "4대4 Hot Huge 자동 로테이션 봇방입니다.";
const MAXLIMIT = 12;
const HOSTNAME = "서버 매니저";
const PUBLIC = true;
const TOKEN = "thr1.AAAAAGdvqUFlFv-2Qahimg.Uz2kVFJ-XN8";
const NOPLAYER = true;

// 본인 닉네임 일치 시에만 어드민 자동 지급
const MY_NICKNAME = "탐욕없는 아델 타랍은 신이다";

const REGION_CODE = "kr";
const LAT = 37.5665;
const LON = 126.9780;

const TEAM = Object.freeze({
  SPECTATOR: 0,
  RED: 1,
  BLUE: 2
});

const MATCH_SIZE_PER_TEAM = 4; // 레드 4 + 블루 4 = 총 8명
const MAXPLAYERS = Math.min(30, Math.max(2, MAXLIMIT));
const DEFAULT_PASSWORD = null; // 비밀번호 해제 상태

const room = HBInit({
  roomName: ROOMNAME,
  maxPlayers: MAXPLAYERS,
  playerName: HOSTNAME,
  public: PUBLIC,
  token: TOKEN,
  noPlayer: NOPLAYER,
  password: DEFAULT_PASSWORD,
  geo: { code: REGION_CODE, lat: LAT, lon: LON }
});

function getValidPlayers() {
  return room.getPlayerList().filter((p) => p.id !== 0);
}

function getPlayersByTeam(teamId) {
  return getValidPlayers().filter((p) => p.team === teamId);
}

function hasFull4v4() {
  return (
    getPlayersByTeam(TEAM.RED).length === MATCH_SIZE_PER_TEAM &&
    getPlayersByTeam(TEAM.BLUE).length === MATCH_SIZE_PER_TEAM
  );
}

function tryStart4v4Match() {
  const red = getPlayersByTeam(TEAM.RED);
  const blue = getPlayersByTeam(TEAM.BLUE);
  const queue = [...getPlayersByTeam(TEAM.SPECTATOR)];

  while (red.length < MATCH_SIZE_PER_TEAM && queue.length > 0) {
    const next = queue.shift();
    room.setPlayerTeam(next.id, TEAM.RED);
    red.push(next);
  }

  while (blue.length < MATCH_SIZE_PER_TEAM && queue.length > 0) {
    const next = queue.shift();
    room.setPlayerTeam(next.id, TEAM.BLUE);
    blue.push(next);
  }

  if (hasFull4v4() && room.getScores() === null) {
    room.stopGame();
    room.setDefaultStadium("Huge");
    room.startGame();
    room.sendAnnouncement("8명이 모여 4v4 경기를 자동으로 시작합니다!", null, 0x8ed2ab, "bold", 1);
  }
}

function rotateAfterVictory(winningTeamId) {
  const losingTeamId = winningTeamId === TEAM.RED ? TEAM.BLUE : TEAM.RED;
  const losers = getPlayersByTeam(losingTeamId);

  room.stopGame();

  // 패배 팀을 대기열(관전석) 맨 뒤로 이동
  for (const p of losers) {
    room.setPlayerTeam(p.id, TEAM.SPECTATOR);
  }

  // 대기열 맨 앞 4명을 패배 팀 자리에 투입
  const specQueue = getPlayersByTeam(TEAM.SPECTATOR);
  const incoming = specQueue.slice(0, MATCH_SIZE_PER_TEAM);
  for (const p of incoming) {
    room.setPlayerTeam(p.id, losingTeamId);
  }

  if (hasFull4v4()) {
    room.setDefaultStadium("Huge");
    room.startGame();
    room.sendAnnouncement("다음 4v4 경기가 시작되었습니다!", null, 0x8ed2ab, "bold", 1);
  } else {
    room.sendAnnouncement("승리 팀이 잔류했습니다. 인원이 8명이 되면 다음 경기가 시작됩니다.", null, 0xffd700, "normal", 1);
  }
}

function sendHelpMessage(targetPlayerId) {
  const lines = [
    "[4v4 명령어 안내]",
    "!도움 : 명령어 및 게임 규칙 보기",
    "!비번해제 (!pw off) : 방 비밀번호 해제 (어드민 전용)",
    "!비번 [암호] (!pw [암호]) : 비밀번호 설정 (어드민 전용)",
    "규칙: 8명(4v4) 충족 시 자동 시작 / 승리 팀 잔류 / 패배 팀 대기열 후순위 이동 및 선두 4명 투입"
  ];
  for (const line of lines) {
    room.sendAnnouncement(line, targetPlayerId, 0x00d8ff, "normal", 1);
  }
}

room.onRoomLink = function (url) {
  console.log("[방 생성 완료] 링크:", url);
  console.log("[비밀번호 상태]: 해제됨(null)");
};

room.onPlayerJoin = function (player) {
  if (player.id === 0) return;

  // 본인 닉네임과 일치할 때만 어드민 자동 지급
  if (player.name === MY_NICKNAME) {
    room.setPlayerAdmin(player.id, true);
    room.sendAnnouncement("본인 확인 완료: 관리자(어드민) 권한이 자동 지급되었습니다.", player.id, 0xffd700, "bold", 2);
  }

  room.sendAnnouncement(
    `${player.name}님 환영합니다! 명령어는 !도움 을 입력하세요. (현재 ${getValidPlayers().length}/8명)`,
    player.id,
    0x8ed2ab,
    "normal",
    1
  );

  tryStart4v4Match();
};

room.onPlayerLeave = function (player) {
  if (player.id === 0) return;
  if (getValidPlayers().length === 0) {
    room.stopGame();
    return;
  }
  if (!hasFull4v4()) {
    tryStart4v4Match();
  }
};

room.onPlayerChat = function (player, message) {
  const trimmed = message.trim();

  if (trimmed === "!도움") {
    sendHelpMessage(player.id);
    return false;
  }

  if (trimmed === "!비번해제" || trimmed === "!pw off") {
    if (!player.admin) {
      room.sendAnnouncement("비밀번호 해제는 관리자(어드민)만 사용할 수 있습니다.", player.id, 0xc61d24, "normal", 1);
      return false;
    }
    room.setPassword(null);
    room.sendAnnouncement("방 비밀번호가 해제되었습니다.", null, 0x8ed2ab, "bold", 1);
    return false;
  }

  if (trimmed.startsWith("!비번 ") || trimmed.startsWith("!pw ")) {
    if (!player.admin) {
      room.sendAnnouncement("비밀번호 변경은 관리자(어드민)만 사용할 수 있습니다.", player.id, 0xc61d24, "normal", 1);
      return false;
    }
    const nextPw = trimmed.replace(/^(!비번|!pw)\s+/, "").trim();
    room.setPassword(nextPw.length > 0 ? nextPw : null);
    room.sendAnnouncement(
      nextPw.length > 0 ? `방 비밀번호가 "${nextPw}"(으)로 설정되었습니다.` : "방 비밀번호가 해제되었습니다.",
      null,
      0x8ed2ab,
      "bold",
      1
    );
    return false;
  }

  return true;
};

room.onTeamVictory = function (scores) {
  if (scores.red === scores.blue) return;
  const winnerTeamId = scores.red > scores.blue ? TEAM.RED : TEAM.BLUE;
  const winnerName = winnerTeamId === TEAM.RED ? "레드팀" : "블루팀";

  room.sendAnnouncement(
    `${winnerName} 승리! 승리 팀은 잔류하고 패배 팀은 대기열 맨 뒤로 이동합니다.`,
    null,
    0xffd700,
    "bold",
    2
  );
  rotateAfterVictory(winnerTeamId);
};
