"use strict";

/*** 1. 서버 초기 설정 (TOKEN만 발급받아 수정하세요) ***/
const ROOMNAME    = "4vs4 승자 잔류 봇방";
const DESCRIPTION = "8명 자동 시작 / 승자 잔류 시스템 (Powered by UMUX)";
const MAXLIMIT    = 16;
const HOSTNAME    = "서버 매니저";
const PUBLIC      = true;
const TOKEN       = "여기에_발급받은_토큰을_입력하세요";
const NOPLAYER    = true;
const PASSWORD    = " ";

// 본인 닉네임 설정
const ADMIN_NAME  = "탐욕없는 아델 타랍은 신이다";
let   adminAuth   = null; // 최초 입장 시 본인 Auth 키 자동 저장용

/*** 2. 시스템 및 맵 초기화 (UMUX 가이드라인 준수) ***/
const ROOM = HBInit({
    roomName: ROOMNAME,
    maxPlayers: MAXLIMIT,
    playerName: HOSTNAME,
    public: PUBLIC,
    token: TOKEN,
    noPlayer: NOPLAYER,
    password: PASSWORD.trim().length === 0 ? null : PASSWORD,
    geo: { code: "kr", lat: 37.5666, lon: 126.9784 }
});

// CROP-900M 기본 맵 데이터
const CROP_900M_MAP = JSON.stringify({
    "name": "Basic",
    "width": 470, "height": 210,
    "bg": { "type": "grass", "width": 420, "height": 180, "kickOffRadius": 76, "cornerRadius": 10, "color": "1A2125" },
    "vertexes": [
        { "x": -420, "y": -64, "trait": "ballArea", "p0": [-420, -64], "p1": [-420, 64], "curve": -90 },
        { "x": 420, "y": 64, "trait": "ballArea", "p0":, "p1": [420, -64], "curve": 90 },
        { "x": 420, "y": -64, "trait": "ballArea", "p0":, "p1": [420, -64], "curve": 90 },
        { "x": 0, "y": 210, "trait": "kickOffBarrier" }, { "x": 0, "y": 76, "trait": "kickOffBarrier" },
        { "x": 0, "y": -76, "trait": "kickOffBarrier" }, { "x": 0, "y": -210, "trait": "kickOffBarrier" },
        { "x": -350, "y": 1830, "cMask": ["wall"], "cGroup": ["wall"] }, { "x": 350, "y": 1830, "cMask": ["wall"], "cGroup": ["wall"] },
        { "x": -420, "y": -180, "vis": false, "bias": -1 }, { "x": -420, "y": -64, "color": "F6CECE", "curve": 120, "vis": false, "bias": -1 },
        { "x": 420, "y": -180, "vis": false, "bias": -1 }, { "x": 420, "y": -64, "color": "CECEF6", "curve": 120, "vis": false, "bias": -1 },
        { "x": -420, "y": 180, "vis": false, "bias": -1 }, { "x": -420, "y": 64, "color": "F6CECE", "curve": 120, "vis": false, "bias": -1 },
        { "x": 420, "y": 180, "vis": false, "bias": -1 }, { "x": 420, "y": 64, "color": "CECEF6", "curve": 120, "vis": false, "bias": -1 }
    ],
    "segments": [
        { "v0": 3, "v1": 4, "trait": "kickOffBarrier" },
        { "v0": 4, "v1": 5, "curve": 180, "cGroup": ["blueKO"], "trait": "kickOffBarrier" },
        { "v0": 4, "v1": 5, "curve": -180, "cGroup": ["redKO"], "trait": "kickOffBarrier" },
        { "v0": 5, "v1": 6, "trait": "kickOffBarrier" },
        { "v0": 14, "v1": 10, "curve": 0, "color": "F6CECE", "cMask": ["red", "blue"], "cGroup": ["wall"], "bias": -1 },
        { "v0": 13, "v1": 14, "bias": -1, "vis": false }, { "v0": 10, "v1": 9, "bias": -1, "vis": false },
        { "v0": 11, "v1": 12, "bias": -1, "vis": false }, { "v0": 16, "v1": 15, "bias": -1, "vis": false },
        { "v0": 12, "v1": 16, "curve": 0, "color": "CECEF6", "cMask": ["red", "blue"], "cGroup": ["wall"], "bias": -1 },
        { "v0": 9, "v1": 11, "bias": -1, "vis": false }, { "v0": 15, "v1": 13, "bias": -1, "vis": false }
    ],
    "goals": [
        { "p0": [-420, -64], "p1": [-420, 64], "team": "red", "x": -420 },
        { "p0":, "p1": [420, -64], "team": "blue", "x": 420 }
    ],
    "discs": [
        { "pos": [-420, 64], "color": "F6CECE", "trait": "goalPost" }, { "pos": [-420, -64], "color": "F6CECE", "trait": "goalPost" },
        { "pos":, "color": "CECEF6", "trait": "goalPost" }, { "pos": [420, -64], "color": "CECEF6", "trait": "goalPost" }
    ],
    "planes": [
        { "normal":, "dist": -210, "bCoef": 0.1 }, { "normal": [0, -1], "dist": -210, "bCoef": 0.1 },
        { "normal":, "dist": -470, "bCoef": 0.1 }, { "normal": [-1, 0], "dist": -470, "bCoef": 0.1 }
    ],
    "traits": {
        "ballArea": { "vis": false, "bCoef": 1, "cMask": ["ball"] },
        "goalPost": { "radius": 8, "invMass": 0, "bCoef": 0.5 },
        "goalNet": { "vis": true, "bCoef": 0.1, "cMask": ["ball"] },
        "kickOffBarrier": { "vis": false, "bCoef": 0.1, "cGroup": ["redKO", "blueKO"], "cMask": ["red", "blue"] }
    }
});

ROOM.setCustomStadium(CROP_900M_MAP);
ROOM.setScoreLimit(3);
ROOM.setTimeLimit(3);

/*** 3. 대기열 및 4vs4 로테이션 로직 ***/
let queue = [];
let isGameRunning = false;

function checkAndStartMatch() {
    if (isGameRunning) return;

    const players = ROOM.getPlayerList();
    let red = players.filter(p => p.team === 1);
    let blue = players.filter(p => p.team === 2);

    while (red.length < 4 && queue.length > 0) {
        const nextId = queue.shift();
        if (ROOM.getPlayer(nextId)) {
            ROOM.setPlayerTeam(nextId, 1);
            red.push(ROOM.getPlayer(nextId));
        }
    }
    while (blue.length < 4 && queue.length > 0) {
        const nextId = queue.shift();
        if (ROOM.getPlayer(nextId)) {
            ROOM.setPlayerTeam(nextId, 2);
            blue.push(ROOM.getPlayer(nextId));
        }
    }

    if (red.length === 4 && blue.length === 4) {
        ROOM.sendAnnouncement("8명이 모여 4vs4 경기를 자동으로 시작합니다! (Powered by UMUX)", null, 0x8ED2AB, "bold", 1);
        setTimeout(() => ROOM.startGame(), 1500);
    } else {
        const currentCount = red.length + blue.length + queue.length;
        ROOM.sendAnnouncement(`인원 대기 중 (${currentCount}/8명) - 8명이 되면 자동 시작됩니다.`, null, 0xFFE7CC, "normal", 0);
    }
}

/*** 4. 이벤트 핸들러 ***/
ROOM.onPlayerJoin = function(player) {
    // 1) 최초 1회 본인 닉네임 입장 시 고유 Auth 키 자동 등록
    if (adminAuth === null && player.name === ADMIN_NAME) {
        adminAuth = player.auth;
    }

    // 2) 등록된 본인 Auth 키와 일치할 때만 어드민 지급 (닉네임 사칭 차단)
    if (adminAuth !== null && player.auth === adminAuth) {
        ROOM.setPlayerAdmin(player.id, true);
        ROOM.sendAnnouncement("관리자 권한이 자동으로 지급되었습니다.", player.id, 0xFFD700, "bold", 2);
    } else {
        ROOM.setPlayerAdmin(player.id, false);
    }

    queue.push(player.id);
    ROOM.sendAnnouncement(`${player.name}님 환영합니다! (Base on UMUX)`, player.id, 0x8ED2AB, "normal", 1);
    checkAndStartMatch();
};

ROOM.onPlayerLeave = function(player) {
    queue = queue.filter(id => id !== player.id);

    if (isGameRunning && (player.team === 1 || player.team === 2) && queue.length > 0) {
        const nextId = queue.shift();
        const nextPlayer = ROOM.getPlayer(nextId);
        if (nextPlayer) {
            ROOM.setPlayerTeam(nextId, player.team);
            ROOM.sendAnnouncement(`${nextPlayer.name}님이 빈자리에 자동 투입되었습니다.`, null, 0x00D8FF, "bold", 1);
        }
    } else if (!isGameRunning) {
        checkAndStartMatch();
    }
};

ROOM.onGameStart = function() {
    isGameRunning = true;
};

ROOM.onGameStop = function() {
    isGameRunning = false;
};

ROOM.onTeamVictory = function(scores) {
    isGameRunning = false;
    const losingTeam = scores.red > scores.blue ? 2 : 1;
    const winTeamName = losingTeam === 2 ? "레드팀" : "블루팀";

    ROOM.sendAnnouncement(`${winTeamName} 승리! 승리 팀은 잔류하며 패배 팀은 대기열 맨 뒤로 이동합니다.`, null, 0xFFD700, "bold", 2);

    setTimeout(() => {
        ROOM.stopGame();

        const losers = ROOM.getPlayerList().filter(p => p.team === losingTeam);
        losers.forEach(p => {
            ROOM.setPlayerTeam(p.id, 0);
            queue.push(p.id);
        });

        checkAndStartMatch();
    }, 2000);
};
