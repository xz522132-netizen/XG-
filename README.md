<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>XG · 阅后即焚私密聊天</title>
  <style>
    :root {
      --bg-deep: #070507;
      --bg-panel: rgba(18, 12, 16, 0.78);
      --border-glow: rgba(255, 42, 85, 0.28);
      --crimson: #ff2a55;
      --crimson-dark: #a80e31;
      --ember: #ff6b35;
      --text-main: #f5eff2;
      --text-muted: #9e8f96;
      --radius-lg: 16px;
      --radius-md: 12px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at 50% 10%, #1d0a12 0%, #0b0609 48%, #040304 100%);
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      position: relative;
    }

    #ember-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    .app-window {
      position: relative;
      z-index: 2;
      width: min(94vw, 880px);
      height: min(88vh, 660px);
      background: var(--bg-panel);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid var(--border-glow);
      border-radius: var(--radius-lg);
      box-shadow:
        0 24px 80px rgba(0, 0, 0, 0.8),
        0 0 40px rgba(255, 42, 85, 0.12),
        inset 0 1px 0 rgba(255, 255, 255, 0.06);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transition: transform 0.35s ease, opacity 0.35s ease, filter 0.35s ease;
    }

    .app-window.destroying {
      transform: scale(0.95);
      opacity: 0;
      filter: blur(12px) brightness(1.8);
    }

    .window-bar {
      height: 44px;
      padding: 0 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid rgba(255, 42, 85, 0.18);
      background: rgba(12, 8, 11, 0.72);
      user-select: none;
    }

    .window-dots {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
    }
    .dot.red { background: #ff4b5c; box-shadow: 0 0 8px rgba(255, 75, 92, 0.6); }
    .dot.amber { background: #ffb830; opacity: 0.85; }
    .dot.green { background: #2dd46f; opacity: 0.85; }

    .window-title {
      font-size: 12px;
      letter-spacing: 0.18em;
      color: var(--text-muted);
      font-weight: 600;
    }

    .window-badge {
      font-size: 11px;
      color: var(--crimson);
      background: rgba(255, 42, 85, 0.12);
      border: 1px solid rgba(255, 42, 85, 0.32);
      padding: 2px 8px;
      border-radius: 999px;
      letter-spacing: 0.08em;
    }

    .view {
      flex: 1;
      display: none;
      flex-direction: column;
      min-height: 0;
    }

    .view.active {
      display: flex;
    }

    .login-view {
      align-items: center;
      justify-content: center;
      padding: 32px 24px;
      text-align: center;
      gap: 22px;
    }

    .logo-badge {
      width: 78px;
      height: 78px;
      border-radius: 22px;
      background: linear-gradient(135deg, rgba(255, 42, 85, 0.25), rgba(168, 14, 49, 0.12));
      border: 1px solid rgba(255, 42, 85, 0.55);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      font-weight: 800;
      letter-spacing: 2px;
      color: #fff;
      text-shadow: 0 0 18px rgba(255, 42, 85, 0.9);
      box-shadow: 0 0 36px rgba(255, 42, 85, 0.35), inset 0 0 18px rgba(255, 42, 85, 0.2);
      animation: pulseGlow 3s ease-in-out infinite;
    }

    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 28px rgba(255, 42, 85, 0.3), inset 0 0 14px rgba(255, 42, 85, 0.18); }
      50% { box-shadow: 0 0 46px rgba(255, 42, 85, 0.55), inset 0 0 24px rgba(255, 42, 85, 0.3); }
    }

    .login-title h1 {
      font-size: 28px;
      font-weight: 700;
      letter-spacing: 0.14em;
      margin-bottom: 6px;
      background: linear-gradient(90deg, #fff, #ffb3c1);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .login-title p {
      font-size: 12px;
      letter-spacing: 0.26em;
      color: var(--crimson);
      opacity: 0.9;
    }

    .login-card {
      width: min(100%, 360px);
      display: flex;
      flex-direction: column;
      gap: 14px;
      text-align: left;
    }

    .field label {
      display: block;
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 6px;
      letter-spacing: 0.06em;
    }

    .input-row {
      display: flex;
      gap: 8px;
    }

    input[type="text"],
    select {
      width: 100%;
      background: rgba(8, 5, 8, 0.8);
      border: 1px solid rgba(255, 42, 85, 0.28);
      border-radius: 10px;
      padding: 11px 14px;
      color: var(--text-main);
      font-size: 14px;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    input[type="text"]:focus,
    select:focus {
      border-color: var(--crimson);
      box-shadow: 0 0 0 3px rgba(255, 42, 85, 0.16);
    }

    .btn {
      border: none;
      border-radius: 10px;
      padding: 11px 16px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.2s ease, background 0.2s ease;
      white-space: nowrap;
    }

    .btn:active { transform: scale(0.97); }

    .btn-primary {
      background: linear-gradient(135deg, var(--crimson), var(--crimson-dark));
      color: #fff;
      box-shadow: 0 6px 22px rgba(255, 42, 85, 0.38);
      letter-spacing: 0.08em;
    }

    .btn-primary:hover {
      box-shadow: 0 8px 28px rgba(255, 42, 85, 0.56);
    }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.05);
      color: var(--text-main);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .btn-ghost:hover {
      background: rgba(255, 42, 85, 0.14);
      border-color: rgba(255, 42, 85, 0.4);
    }

    .btn-danger {
      background: rgba(255, 42, 85, 0.14);
      color: #ff7a96;
      border: 1px solid rgba(255, 42, 85, 0.38);
      font-size: 12px;
      padding: 7px 12px;
    }

    .btn-danger:hover {
      background: rgba(255, 42, 85, 0.28);
      color: #fff;
    }

    .chat-header {
      padding: 12px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border-bottom: 1px solid rgba(255, 42, 85, 0.16);
      background: rgba(14, 9, 12, 0.55);
      flex-wrap: wrap;
    }

    .room-info {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .room-tag {
      font-size: 13px;
      font-weight: 700;
      color: #fff;
    }

    .room-tag span {
      color: var(--crimson);
      font-family: monospace;
      margin-left: 4px;
    }

    .online-pill {
      position: relative;
      font-size: 12px;
      color: #9bf6bb;
      background: rgba(45, 212, 111, 0.12);
      border: 1px solid rgba(45, 212, 111, 0.32);
      padding: 3px 10px;
      border-radius: 999px;
      cursor: default;
    }

    .online-pill:hover .online-tooltip {
      opacity: 1;
      pointer-events: auto;
      transform: translateY(0);
    }

    .online-tooltip {
      position: absolute;
      top: calc(100% + 8px);
      left: 0;
      min-width: 150px;
      background: #140c11;
      border: 1px solid var(--border-glow);
      border-radius: 10px;
      padding: 8px 10px;
      color: var(--text-main);
      font-size: 12px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.7);
      opacity: 0;
      pointer-events: none;
      transform: translateY(-4px);
      transition: all 0.18s ease;
      z-index: 20;
    }

    .online-tooltip div {
      padding: 2px 0;
      color: var(--text-muted);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .messages {
      flex: 1;
      overflow-y: auto;
      padding: 20px 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      scroll-behavior: smooth;
    }

    .messages::-webkit-scrollbar {
      width: 6px;
    }

    .messages::-webkit-scrollbar-thumb {
      background: rgba(255, 42, 85, 0.28);
      border-radius: 999px;
    }

    .system-notice {
      align-self: center;
      font-size: 11px;
      color: var(--text-muted);
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.07);
      padding: 4px 12px;
      border-radius: 999px;
      letter-spacing: 0.05em;
    }

    .msg-row {
      display: flex;
      flex-direction: column;
      max-width: 78%;
      animation: msgIn 0.24s ease;
    }

    @keyframes msgIn {
      from { opacity: 0; transform: translateY(10px) scale(0.98); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .msg-row.self {
      align-self: flex-end;
      align-items: flex-end;
    }

    .msg-row.peer {
      align-self: flex-start;
      align-items: flex-start;
    }

    .msg-meta {
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 4px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .burn-now-btn {
      background: none;
      border: none;
      color: var(--ember);
      font-size: 11px;
      cursor: pointer;
      padding: 0;
      opacity: 0.78;
    }

    .burn-now-btn:hover { opacity: 1; text-decoration: underline; }

    .msg-bubble {
      position: relative;
      padding: 11px 14px 14px;
      border-radius: var(--radius-md);
      font-size: 14px;
      line-height: 1.5;
      word-break: break-word;
      overflow: hidden;
      min-width: 120px;
    }

    .msg-row.self .msg-bubble {
      background: linear-gradient(135deg, rgba(255, 42, 85, 0.28), rgba(168, 14, 49, 0.24));
      border: 1px solid rgba(255, 42, 85, 0.45);
      box-shadow: 0 4px 20px rgba(255, 42, 85, 0.14);
    }

    .msg-row.peer .msg-bubble {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .burn-track {
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      height: 3px;
      background: rgba(255, 255, 255, 0.08);
    }

    .burn-bar {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, var(--ember), var(--crimson));
      transform-origin: left center;
      transition: transform 0.2s linear;
    }

    .msg-row.burning {
      animation: burnToAsh 0.78s cubic-bezier(0.55, 0.06, 0.68, 0.19) forwards;
      pointer-events: none;
    }

    .msg-row.burning .msg-bubble {
      border-color: var(--ember) !important;
      box-shadow: 0 0 28px rgba(255, 107, 53, 0.85), inset 0 0 18px rgba(255, 42, 85, 0.75) !important;
      background: linear-gradient(135deg, rgba(255, 107, 53, 0.45), rgba(40, 8, 8, 0.9)) !important;
    }

    @keyframes burnToAsh {
      0% {
        opacity: 1;
        filter: brightness(1) contrast(1);
        transform: translateY(0) scale(1);
      }
      40% {
        opacity: 0.95;
        filter: brightness(1.65) contrast(1.3) sepia(0.6) hue-rotate(-20deg);
        transform: translateY(-4px) scale(1.01);
      }
      100% {
        opacity: 0;
        filter: blur(8px) grayscale(1) brightness(0.4);
        transform: translateY(-28px) scale(0.86);
        max-height: 0;
        margin: 0;
        padding: 0;
      }
    }

    .chat-input-area {
      padding: 12px 16px;
      border-top: 1px solid rgba(255, 42, 85, 0.16);
      background: rgba(12, 8, 11, 0.78);
      display: flex;
      gap: 10px;
      align-items: center;
    }

    .ttl-select {
      width: 112px;
      flex-shrink: 0;
      padding: 10px 8px;
      font-size: 13px;
    }

    .toast {
      position: fixed;
      top: 22px;
      left: 50%;
      transform: translateX(-50%) translateY(-16px);
      background: rgba(20, 12, 17, 0.94);
      border: 1px solid var(--crimson);
      color: #fff;
      padding: 8px 18px;
      border-radius: 999px;
      font-size: 13px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.65);
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 99;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    @media (max-width: 600px) {
      .app-window {
        width: 100vw;
        height: 100vh;
        border-radius: 0;
        border: none;
      }
      .ttl-select { width: 88px; }
      .msg-row { max-width: 88%; }
    }
  </style>
</head>
<body>
  <canvas id="ember-canvas"></canvas>
  <div id="toast" class="toast"></div>

  <div class="app-window" id="appWindow">
    <div class="window-bar">
      <div class="window-dots">
        <span class="dot red"></span>
        <span class="dot amber"></span>
        <span class="dot green"></span>
      </div>
      <div class="window-title">XG · BURN AFTER READING</div>
      <div class="window-badge">Supabase Realtime</div>
    </div>

    <!-- 登录页 -->
    <section class="view login-view active" id="loginView">
      <div class="logo-badge">XG</div>
      <div class="login-title">
        <h1>阅后即焚</h1>
        <p>BURN AFTER READING</p>
      </div>
      <div class="login-card">
        <div class="field">
          <label for="nicknameInput">代号 / 昵称</label>
          <input type="text" id="nicknameInput" placeholder="输入你的特工代号，例如：夜鹰" maxlength="16" />
        </div>
        <div class="field">
          <label for="roomInput">密室房间号</label>
          <div class="input-row">
            <input type="text" id="roomInput" value="default" placeholder="例如：xg-8k2p9a" maxlength="32" />
            <button type="button" class="btn btn-ghost" id="randomRoomBtn">随机</button>
          </div>
        </div>
        <button type="button" class="btn btn-primary" id="enterBtn">进入加密频道</button>
      </div>
    </section>

    <!-- 聊天室 -->
    <section class="view" id="chatView">
      <div class="chat-header">
        <div class="room-info">
          <div class="room-tag">房间:<span id="currentRoomLabel">default</span></div>
          <div class="online-pill">
            ● <span id="onlineCount">1</span> 在线
            <div class="online-tooltip" id="onlineList"></div>
          </div>
        </div>
        <div class="header-actions">
          <button type="button" class="btn btn-ghost" id="copyLinkBtn" style="font-size:12px;padding:7px 12px;">复制邀请链接</button>
          <button type="button" class="btn btn-danger" id="exitDestroyBtn">退出并销毁</button>
        </div>
      </div>

      <div class="messages" id="messages"></div>

      <form class="chat-input-area" id="chatForm">
        <select class="ttl-select" id="ttlSelect" title="阅后即焚时间">
          <option value="5">5 秒焚毁</option>
          <option value="10" selected>10 秒焚毁</option>
          <option value="30">30 秒焚毁</option>
          <option value="60">60 秒焚毁</option>
        </select>
        <input type="text" id="msgInput" placeholder="输入机密消息，发送后全员同步倒计时焚毁..." autocomplete="off" />
        <button type="submit" class="btn btn-primary">发送</button>
      </form>
    </section>
  </div>

  <script type="module">
    import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

    // =========================================================
    // 1. 填入你的 Supabase 项目信息（Project Settings -> API）
    // =========================================================
    const SUPABASE_URL = "https://你的项目ID.supabase.co";
    const SUPABASE_KEY = "你的_ANON_或_PUBLISHABLE_KEY";

    const sb = createClient(SUPABASE_URL, SUPABASE_KEY);

    // =========================================================
    // 2. 火星余烬粒子背景动画
    // =========================================================
    const canvas = document.getElementById("ember-canvas");
    const ctx = canvas.getContext("2d");
    let width = 0, height = 0;
    const embers = [];

    function resizeCanvas() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    for (let i = 0; i < 65; i++) {
      embers.push({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 2.2 + 0.6,
        vy: Math.random() * 0.75 + 0.25,
        vx: (Math.random() - 0.5) * 0.35,
        alpha: Math.random() * 0.7 + 0.2,
        hue: Math.random() > 0.45 ? "255,42,85" : "255,107,53"
      });
    }

    function animateEmbers() {
      ctx.clearRect(0, 0, width, height);
      for (const e of embers) {
        e.y -= e.vy;
        e.x += e.vx + Math.sin(e.y * 0.015) * 0.18;
        if (e.y < -10) {
          e.y = height + 10;
          e.x = Math.random() * width;
        }
        ctx.beginPath();
        ctx.arc(e.x, e.y, e.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(${e.hue}, ${e.alpha})`;
        ctx.shadowBlur = 10;
        ctx.shadowColor = `rgba(${e.hue}, 0.85)`;
        ctx.fill();
      }
      requestAnimationFrame(animateEmbers);
    }
    animateEmbers();

    // =========================================================
    // 3. 工具函数 & DOM 引用
    // =========================================================
    const toastEl = document.getElementById("toast");
    let toastTimer = null;
    function showToast(text) {
      toastEl.textContent = text;
      toastEl.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toastEl.classList.remove("show"), 2200);
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, m => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[m]));
    }

    function randomRoomId() {
      return "xg-" + Math.random().toString(36).slice(2, 10);
    }

    const params = new URLSearchParams(window.location.search);
    const appWindow = document.getElementById("appWindow");
    const loginView = document.getElementById("loginView");
    const chatView = document.getElementById("chatView");
    const nicknameInput = document.getElementById("nicknameInput");
    const roomInput = document.getElementById("roomInput");
    const currentRoomLabel = document.getElementById("currentRoomLabel");
    const onlineCountEl = document.getElementById("onlineCount");
    const onlineListEl = document.getElementById("onlineList");
    const messagesEl = document.getElementById("messages");
    const chatForm = document.getElementById("chatForm");
    const msgInput = document.getElementById("msgInput");
    const ttlSelect = document.getElementById("ttlSelect");

    if (params.get("room")) {
      roomInput.value = params.get("room").trim();
    }

    // =========================================================
    // 4. 实时聊天核心逻辑 (Supabase Broadcast + Presence)
    // =========================================================
    let user = "";
    let clientId = Math.random().toString(36).slice(2, 10);
    let room = "default";
    let sbChannel = null;
    const onlineMembers = new Map();
    const messageTimers = new Map();

    function updateOnlineUI() {
      const names = Array.from(onlineMembers.values());
      onlineCountEl.textContent = Math.max(1, names.length);
      onlineListEl.innerHTML = (names.length ? names : [user])
        .map(name => `<div>• ${escapeHtml(name)}</div>`)
        .join("");
    }

    function addSystemNotice(text) {
      const div = document.createElement("div");
      div.className = "system-notice";
      div.textContent = text;
      messagesEl.appendChild(div);
      messagesEl.scrollTop = messagesEl.scrollHeight;
    }

    function renderMessage({ id, sender, text, ttl, expiresAt, isSelf }) {
      if (document.getElementById(`msg-${id}`)) return;

      const row = document.createElement("div");
      row.className = `msg-row ${isSelf ? "self" : "peer"}`;
      row.id = `msg-${id}`;

      const remainSec = Math.max(1, Math.ceil((expiresAt - Date.now()) / 1000));
      row.innerHTML = `
        <div class="msg-meta">
          <span>${escapeHtml(sender)}</span>
          <span id="timer-${id}">${remainSec}s 后焚毁</span>
          <button type="button" class="burn-now-btn" data-id="${id}">立即焚毁</button>
        </div>
        <div class="msg-bubble">
          <div>${escapeHtml(text)}</div>
          <div class="burn-track"><div class="burn-bar" id="bar-${id}"></div></div>
        </div>
      `;

      row.querySelector(".burn-now-btn").addEventListener("click", () => {
        burnMessage(id, true);
      });

      messagesEl.appendChild(row);
      messagesEl.scrollTop = messagesEl.scrollHeight;

      const totalMs = Math.max(1000, ttl * 1000);
      const tick = setInterval(() => {
        const left = expiresAt - Date.now();
        const bar = document.getElementById(`bar-${id}`);
        const timerLabel = document.getElementById(`timer-${id}`);
        if (left <= 0) {
          clearInterval(tick);
          burnMessage(id, false);
          return;
        }
        const ratio = Math.max(0, Math.min(1, left / totalMs));
        if (bar) bar.style.transform = `scaleX(${ratio})`;
        if (timerLabel) timerLabel.textContent = `${Math.ceil(left / 1000)}s 后焚毁`;
      }, 150);

      messageTimers.set(id, tick);
    }

    async function burnMessage(id, shouldBroadcast) {
      const row = document.getElementById(`msg-${id}`);
      if (!row || row.classList.contains("burning")) return;

      const tick = messageTimers.get(id);
      if (tick) clearInterval(tick);
      messageTimers.delete(id);

      row.classList.add("burning");
      setTimeout(() => row.remove(), 800);

      if (shouldBroadcast && sbChannel) {
        await sbChannel.send({
          type: "broadcast",
          event: "burn",
          payload: { id }
        });
      }
    }

    async function leaveRoom() {
      if (sbChannel) {
        try {
          await sbChannel.untrack();
          await sb.removeChannel(sbChannel);
        } catch (err) {
          console.warn("leave error:", err);
        }
        sbChannel = null;
      }
    }

    async function joinRoom() {
      user = nicknameInput.value.trim() || "匿名特工";
      room = roomInput.value.trim() || "default";

      if (SUPABASE_URL.includes("你的项目ID") || SUPABASE_KEY.includes("你的_ANON")) {
        showToast("请先在代码顶部填入 Supabase URL 和 Key");
        return;
      }

      const nextUrl = new URL(window.location.href);
      nextUrl.searchParams.set("room", room);
      window.history.replaceState({}, "", nextUrl);

      currentRoomLabel.textContent = room;
      loginView.classList.remove("active");
      chatView.classList.add("active");
      messagesEl.innerHTML = "";
      onlineMembers.clear();
      onlineMembers.set(clientId, user);
      updateOnlineUI();

      await leaveRoom();

      addSystemNotice(`正在连接实时频道「${room}」...`);

      sbChannel = sb.channel(`xg-burn-${room}`, {
        config: {
          broadcast: { self: false },
          presence: { key: clientId }
        }
      });

      sbChannel
        .on("broadcast", { event: "msg" }, ({ payload }) => {
          renderMessage({ ...payload, isSelf: false });
        })
        .on("broadcast", { event: "burn" }, ({ payload }) => {
          burnMessage(payload.id, false);
        })
        .on("presence", { event: "sync" }, () => {
          const state = sbChannel.presenceState();
          onlineMembers.clear();
          Object.entries(state).forEach(([key, metas]) => {
            const latest = metas[metas.length - 1];
            if (latest?.user) onlineMembers.set(key, latest.user);
          });
          updateOnlineUI();
        })
        .on("presence", { event: "join" }, ({ newPresences }) => {
          newPresences.forEach(p => {
            if (p.user && p.user !== user) addSystemNotice(`${p.user} 已进入频道`);
          });
        })
        .on("presence", { event: "leave" }, ({ leftPresences }) => {
          leftPresences.forEach(p => {
            if (p.user && p.user !== user) addSystemNotice(`${p.user} 已销毁密钥并退出`);
          });
        })
        .subscribe(async (status) => {
          if (status === "SUBSCRIBED") {
            await sbChannel.track({ user, joinedAt: Date.now() });
            addSystemNotice(`已连接房间「${room}」，消息到期全员同步焚毁`);
          } else if (status === "CHANNEL_ERROR") {
            addSystemNotice("连接失败，请检查 Supabase URL / Key 或网络");
          }
        });

      msgInput.focus();
    }

    // =========================================================
    // 5. 事件绑定
    // =========================================================
    document.getElementById("randomRoomBtn").addEventListener("click", () => {
      roomInput.value = randomRoomId();
    });

    document.getElementById("enterBtn").addEventListener("click", joinRoom);
    nicknameInput.addEventListener("keydown", (e) => { if (e.key === "Enter") joinRoom(); });
    roomInput.addEventListener("keydown", (e) => { if (e.key === "Enter") joinRoom(); });

    chatForm.addEventListener("submit", async (e) => {
      e.preventDefault();
      const text = msgInput.value.trim();
      if (!text) return;

      const ttl = Number(ttlSelect.value) || 10;
      const msg = {
        id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
        sender: user,
        text,
        ttl,
        expiresAt: Date.now() + ttl * 1000
      };

      renderMessage({ ...msg, isSelf: true });
      msgInput.value = "";

      if (sbChannel) {
        await sbChannel.send({
          type: "broadcast",
          event: "msg",
          payload: msg
        });
      }
    });

    document.getElementById("copyLinkBtn").addEventListener("click", async () => {
      const inviteUrl = window.location.href;
      try {
        await navigator.clipboard.writeText(inviteUrl);
        showToast("邀请链接已复制");
      } catch {
        showToast("请直接复制浏览器地址栏链接");
      }
    });

    document.getElementById("exitDestroyBtn").addEventListener("click", async () => {
      await leaveRoom();
      for (const tick of messageTimers.values()) clearInterval(tick);
      messageTimers.clear();

      appWindow.classList.add("destroying");
      setTimeout(() => {
        messagesEl.innerHTML = "";
        chatView.classList.remove("active");
        loginView.classList.add("active");
        appWindow.classList.remove("destroying");
        showToast("会话密钥已销毁");
      }, 360);
    });

    window.addEventListener("beforeunload", () => {
      if (sbChannel) sb.removeChannel(sbChannel);
    });
  </script>
</body>
</html>
