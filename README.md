<!DOCTYPE html>
<html lang="kn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KundaFresh - Pro Delivery Partner App</title>
  <style>
    :root { --primary: #0f766e; --primary-dark: #115e59; --accent: #f97316; --bg: #f1f5f9; --card: #ffffff; --text: #0f172a; --muted: #64748b; --border: #cbd5e1; --success: #16a34a; --danger: #dc2626; --blue: #0284c7; --purple: #6d28d9; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 70px; }
    header { background: linear-gradient(135deg, #0f766e 0%, #0f172a 100%); color: white; padding: 13px 16px; position: sticky; top: 0; z-index: 120; box-shadow: 0 4px 14px rgba(15,23,42,0.24); }
    .header-inner { max-width: 780px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .brand h1 { font-size: 1.15rem; font-weight: 800; }
    .brand small { font-size: 0.7rem; color: #99f6e4; display: block; }

    .duty-pill { display: inline-flex; align-items: center; gap: 7px; padding: 6px 12px; border-radius: 999px; font-size: 0.76rem; font-weight: 800; border: none; cursor: pointer; transition: 0.2s; }
    .duty-on { background: #16a34a; color: #fff; box-shadow: 0 0 0 3px rgba(22,163,74,0.25); }
    .duty-off { background: #334155; color: #e2e8f0; }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: #fff; }
    .duty-off .dot { background: #94a3b8; }

    .container { max-width: 780px; margin: 0 auto; padding: 14px; }
    .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; margin-bottom: 12px; }
    @media(min-width:600px){ .stats-grid { grid-template-columns: repeat(4, 1fr); } }
    .stat-box { background: white; padding: 11px 10px; border-radius: 13px; text-align: center; border: 1px solid #e2e8f0; box-shadow: 0 1px 4px rgba(0,0,0,0.03); }
    .stat-box small { font-size: 0.67rem; color: var(--muted); display: block; font-weight: 700; }
    .stat-box b { font-size: 1.14rem; display: block; margin-top: 3px; color: var(--primary); }

    .card { background: var(--card); border-radius: 15px; padding: 14px; margin-bottom: 12px; border: 1px solid #e2e8f0; box-shadow: 0 2px 6px rgba(0,0,0,0.04); }
    label { font-size: 0.75rem; font-weight: 700; color: var(--primary); display: block; margin-top: 8px; margin-bottom: 4px; }
    label:first-child { margin-top: 0; }
    select, input { width: 100%; padding: 9px 11px; border: 1.5px solid var(--border); border-radius: 10px; font-size: 0.88rem; background: #fff; outline: none; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

    .tabs { display: flex; gap: 6px; margin-bottom: 12px; overflow-x: auto; padding-bottom: 2px; }
    .tab-btn { padding: 8px 13px; border-radius: 10px; border: 1px solid #cbd5e1; background: white; font-weight: 800; font-size: 0.78rem; cursor: pointer; white-space: nowrap; }
    .tab-btn.active { background: var(--primary); color: white; border-color: var(--primary); }

    .btn { background: var(--primary); color: white; border: none; padding: 9px 12px; border-radius: 10px; font-weight: 700; cursor: pointer; font-size: 0.8rem; text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: 4px; }
    .btn-accent { background: var(--accent); }
    .btn-success { background: var(--success); }
    .btn-danger { background: var(--danger); }
    .btn-blue { background: var(--blue); }
    .btn-purple { background: var(--purple); }
    .btn-sm { padding: 6px 10px; font-size: 0.74rem; }

    .pill { padding: 3px 9px; border-radius: 14px; font-size: 0.7rem; font-weight: 800; background: #fef3c7; color: #92400e; }
    .pill.ok { background: #dcfce7; color: #166534; }
    .pill.warn { background: #ffedd5; color: #9a3412; }
    .pill.bad { background: #fee2e2; color: #991b1b; }
    .pill.cash { background: #ede9fe; color: #5b21b6; }
    .pill.online { background: #e0f2fe; color: #075985; }
    .pill.svc { background: #fef9c3; color: #854d0e; }

    .order-card { border: 1px solid #cbd5e1; border-radius: 13px; padding: 12px; margin-top: 10px; background: #f8fafc; font-size: 0.85rem; }
    .svc-hint { margin-top: 4px; font-size: 0.75rem; font-weight: 700; color: #854d0e; background: #fef9c3; padding: 4px 8px; border-radius: 7px; display: inline-block; }
    .note-hint { margin-top: 4px; font-size: 0.75rem; font-weight: 700; color: #9a3412; background: #ffedd5; padding: 4px 8px; border-radius: 7px; display: inline-block; }
    .row-flex { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
    .alert-box { padding: 11px 12px; border-radius: 12px; font-size: 0.84rem; font-weight: 700; margin-top: 10px; }
    .alert-bad { background: #fee2e2; color: #991b1b; border: 1px solid #fca5a5; }
    .alert-warn { background: #fef3c7; color: #92400e; border: 1px solid #fcd34d; }
    .alert-off { background: #e2e8f0; color: #334155; border: 1px solid #cbd5e1; }
    .alert-ring-banner { padding: 11px 13px; border-radius: 12px; background: #fef08a; color: #713f12; border: 2px solid #eab308; font-size: 0.85rem; font-weight: 900; margin-bottom: 12px; display: none; animation: pulseAlert 1s infinite alternate; }
    @keyframes pulseAlert { from { transform: scale(1); } to { transform: scale(1.015); } }
    .locked-id-box { padding: 10px 12px; border-radius: 10px; background: #f0fdfa; border: 1.5px solid #99f6e4; font-weight: 800; color: var(--primary-dark); font-size: 0.9rem; }
    .toast { position: fixed; top: 72px; left: 50%; transform: translateX(-50%); background: #0f172a; color: white; padding: 9px 16px; border-radius: 22px; font-size: 0.84rem; font-weight: 700; z-index: 500; display: none; }
  </style>
</head>
<body>

<div id="toast" class="toast"></div>

<header>
  <div class="header-inner">
    <div class="brand">
      <h1>🛵 KundaFresh Partner Pro</h1>
      <small id="hdrSub">Firebase RTDB • Delivery & Services • Duty & Hand Cash</small>
    </div>
    <div style="display:flex; gap:6px; align-items:center;">
      <button type="button" id="riderSoundToggleBtn" class="btn btn-sm btn-success" onclick="toggleRiderAlertSound()">🔔 Sound ON</button>
      <button type="button" id="dutyToggleBtn" class="duty-pill duty-off" onclick="toggleDutyStatus()">
        <span class="dot"></span>
        <span id="dutyLabel">OFFLINE</span>
      </button>
      <button type="button" class="btn btn-sm btn-accent" onclick="pullRiderCloud(true)">🔄</button>
    </div>
  </div>
</header>

<div class="container">
  <div id="riderAlertBanner" class="alert-ring-banner" onclick="stopRiderVisualAlert()">
    🚨 ಹೊಸ ಆರ್ಡರ್ / ಸೇವೆ ಅಲರ್ಟ್! ತಕ್ಷಣ ಗಮನಿಸಿ. (Stop Alert)
  </div>

  <div id="loginCard" class="card">
    <h3 style="font-size:1rem;">🔐 Rider Login (Zone ಪ್ರಕಾರ Rider ಆಯ್ಕೆ ಮಾಡಿ)</h3>
    <label>ನಿಮ್ಮ Rider ID ಆಯ್ಕೆ ಮಾಡಿ</label>
    <select id="loginRiderSelect"></select>
    <button type="button" class="btn btn-success" style="width:100%; margin-top:12px;" onclick="loginRider()">✓ Confirm & Lock Rider ID</button>
  </div>

  <div id="activeDashboard" style="display:none;">
    <div class="stats-grid">
      <div class="stat-box">
        <small>Order Earnings</small>
        <b id="rEarnVal" style="color:var(--success);">₹0</b>
      </div>
      <div class="stat-box">
        <small>Hand Cash (Due)</small>
        <b id="rHandCashVal" style="color:var(--purple);">₹0</b>
      </div>
      <div class="stat-box">
        <small>Cash Settled</small>
        <b id="rSettledCashVal" style="color:var(--blue);">₹0</b>
      </div>
      <div class="stat-box">
        <small>Delivered / Active</small>
        <b id="rCountSummary" style="color:var(--accent);">0 / 0</b>
      </div>
    </div>

    <div class="card">
      <div class="grid-2">
        <div>
          <label>🛵 Zone Rider ID</label>
          <div id="loggedRiderBadge" class="locked-id-box"></div>
        </div>
        <div>
          <label>📍 Delivery / Service Zone</label>
          <select id="riderZoneSelect" onchange="onZoneChanged()"></select>
        </div>
      </div>
      <div id="riderStatusBanner"></div>
    </div>

    <div class="tabs">
      <button type="button" class="tab-btn active" id="tab-active" onclick="setRiderTab('active', this)">📦 Live & Assigned</button>
      <button type="button" class="tab-btn" id="tab-cash" onclick="setRiderTab('cash', this)">💵 Hand Cash & Settle</button>
      <button type="button" class="tab-btn" id="tab-history" onclick="setRiderTab('history', this)">✅ Completed History</button>
    </div>

    <div id="view-active">
      <div class="card">
        <div class="row-flex">
          <h3 style="font-size:1rem;">📦 ಆರ್ಡರ್‌ಗಳು & ಸೇವೆಗಳು</h3>
          <input type="text" id="riderSearch" placeholder="🔍 Order ID / ಹೆಸರು ಹುಡುಕಿ..." oninput="renderRiderView()" style="max-width:220px; padding:6px 10px; font-size:0.8rem;">
        </div>
        <div id="riderOrdersBox"></div>
      </div>
    </div>

    <div id="view-cash" style="display:none;">
      <div class="card">
        <div class="row-flex">
          <div>
            <h3 style="font-size:1rem;">💵 Hand Cash Ledger</h3>
            <small style="color:var(--muted);">ಗ್ರಾಹಕರಿಂದ ಪಡೆದ Hand Cash ವಿವರ ಮತ್ತು Hub/Admin settlement</small>
          </div>
          <button type="button" class="btn btn-sm btn-purple" onclick="settleAllHandCash()">✓ Mark Pending Cash Settled</button>
        </div>
        <div id="cashLedgerBox" style="margin-top:8px;"></div>
      </div>
    </div>

    <div id="view-history" style="display:none;">
      <div class="card">
        <h3 style="font-size:1rem;">✅ Delivered / Completed Orders & Payout</h3>
        <div id="historyOrdersBox"></div>
      </div>
    </div>
  </div>
</div>

<script>
  const RTDB_BASE = "https://hudkoreels-22c3d-default-rtdb.firebaseio.com/kundafresh_rtdb";
  const ORDERS_KEY = "kundafresh_pro_orders_v1";
  const ZONES_KEY = "kundafresh_master_zones_v1";
  const RIDERS_KEY = "kundafresh_master_riders_v1";
  const RATE_KEY = "kundafresh_rider_rates_v1";
  const LOCKED_RIDER_KEY = "kundafresh_locked_rider_id";
  const RIDER_SOUND_KEY = "kundafresh_rider_sound_enabled";

  const SERVICE_CATS = ["electric", "plumbing", "climber", "grass_cutting"];

  const DEFAULT_ZONES = ["Bagvadi - Hemmadi - Noojadi - Haklady", "Kundapura - Koteshwara - Tekkatte"];
  const DEFAULT_RIDERS = [
    { id: "RIDER_1", code: "KF-R01", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", verified: true, blocked: false, dutyOnline: true, cashSettled: 0 },
    { id: "RIDER_2", code: "KF-R02", zone: "Bagvadi - Hemmadi - Noojadi - Haklady", verified: true, blocked: false, dutyOnline: true, cashSettled: 0 },
    { id: "RIDER_3", code: "KF-R03", zone: "Kundapura - Koteshwara - Tekkatte", verified: true, blocked: false, dutyOnline: true, cashSettled: 0 }
  ];
  const DEFAULT_RATES = { base: 20, perKm: 6 };

  let currentRiderTab = "active";
  let lastRiderHash = "";
  let seenRiderAlertKeys = null;
  let audioCtx = null;

  function isServiceOrder(order) {
    if (!order) return false;
    if (SERVICE_CATS.includes(String(order.cat || "").toLowerCase())) return true;
    const items = Array.isArray(order.items) ? order.items : [];
    return items.some(it => SERVICE_CATS.includes(String(it?.cat || "").toLowerCase()));
  }

  function getOrderKindBadge(order) {
    const cat = String(order?.cat || (Array.isArray(order?.items) && order.items[0]?.cat) || "").toLowerCase();
    if (cat === "electric") return { text: "⚡ Electric Service", cls: "pill svc" };
    if (cat === "plumbing") return { text: "🚰 Plumbing Service", cls: "pill svc" };
    if (cat === "climber") return { text: "🌴 Tree Climber", cls: "pill svc" };
    if (cat === "grass_cutting") return { text: "🌿 Grass Cutting", cls: "pill svc" };
    return { text: "📦 Item Delivery", cls: "pill online" };
  }

  function isRiderSoundEnabled() {
    const raw = localStorage.getItem(RIDER_SOUND_KEY);
    return raw === null ? true : raw === "true";
  }

  function updateRiderSoundBtnUI() {
    const btn = document.getElementById("riderSoundToggleBtn");
    if (!btn) return;
    const on = isRiderSoundEnabled();
    btn.className = `btn btn-sm ${on ? "btn-success" : "btn-danger"}`;
    btn.textContent = on ? "🔔 Sound ON" : "🔕 Sound OFF";
  }

  function unlockAudioContext() {
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") {
        audioCtx.resume().catch(() => {});
      }
    } catch (e) {}
  }

  function playBigSirenAlert(repeats = 3) {
    if (!isRiderSoundEnabled()) return;
    unlockAudioContext();
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === "suspended") {
        audioCtx.resume().catch(() => {});
      }

      const now = audioCtx.currentTime;
      for (let r = 0; r < repeats; r++) {
        const start = now + r * 0.48;
        const osc1 = audioCtx.createOscillator();
        const osc2 = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        osc1.type = "sawtooth";
        osc2.type = "square";
        osc1.frequency.setValueAtTime(820, start);
        osc1.frequency.linearRampToValueAtTime(1240, start + 0.18);
        osc1.frequency.linearRampToValueAtTime(820, start + 0.36);

        osc2.frequency.setValueAtTime(550, start);
        osc2.frequency.linearRampToValueAtTime(920, start + 0.18);
        osc2.frequency.linearRampToValueAtTime(550, start + 0.36);

        gain.gain.setValueAtTime(0.001, start);
        gain.gain.exponentialRampToValueAtTime(0.45, start + 0.04);
        gain.gain.exponentialRampToValueAtTime(0.001, start + 0.4);

        osc1.connect(gain);
        osc2.connect(gain);
        gain.connect(audioCtx.destination);

        osc1.start(start);
        osc2.start(start);
        osc1.stop(start + 0.42);
        osc2.stop(start + 0.42);
      }

      if (navigator.vibrate) {
        navigator.vibrate([350, 150, 350, 150, 450]);
      }
    } catch (e) {}
  }

  function toggleRiderAlertSound() {
    unlockAudioContext();
    const next = !isRiderSoundEnabled();
    localStorage.setItem(RIDER_SOUND_KEY, String(next));
    updateRiderSoundBtnUI();
    if (next) {
      playBigSirenAlert(2);
      toast("🔔 Big Alert Sound ON ಆಗಿದೆ!");
    } else {
      toast("🔕 Alert Sound OFF ಆಗಿದೆ.");
    }
  }

  function stopRiderVisualAlert() {
    const b = document.getElementById("riderAlertBanner");
    if (b) b.style.display = "none";
  }

  function safeNum(v, fallback = 0) {
    const n = Number(v);
    return Number.isFinite(n) ? n : fallback;
  }

  function isUserTyping() {
    const active = document.activeElement;
    if (!active) return false;
    return active.id === "riderSearch";
  }

  function toast(msg) {
    const el = document.getElementById("toast");
    if (!el) return;
    el.textContent = msg;
    el.style.display = "block";
    clearTimeout(window._rt);
    window._rt = setTimeout(() => { el.style.display = "none"; }, 2300);
  }

  async function rtdbPut(path, val) {
    try {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 5000);
      await fetch(`${RTDB_BASE}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(val),
        signal: controller.signal
      });
      clearTimeout(timer);
    } catch (e) {}
  }

  async function rtdbGet(path) {
    try {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 5000);
      const res = await fetch(`${RTDB_BASE}/${path}.json`, { signal: controller.signal });
      clearTimeout(timer);
      if (!res.ok) return null;
      return await res.json();
    } catch (e) { return null; }
  }

  function mergeArraysById(localArr, cloudArr, idKey = "id") {
    const map = new Map();
    if (Array.isArray(cloudArr)) {
      cloudArr.forEach(item => {
        if (item && typeof item === "object") {
          const k = item[idKey] || JSON.stringify(item);
          map.set(k, item);
        }
      });
    }
    if (Array.isArray(localArr)) {
      localArr.forEach(item => {
        if (item && typeof item === "object") {
          const k = item[idKey] || JSON.stringify(item);
          map.set(k, { ...(map.get(k) || {}), ...item });
        }
      });
    }
    return Array.from(map.values());
  }

  function getRiderForZone(zone, ridersList) {
    const list = Array.isArray(ridersList) ? ridersList : readList(RIDERS_KEY, DEFAULT_RIDERS);
    const exactMatch = list.find(r => r && r.zone === zone && !r.blocked);
    if (exactMatch) return exactMatch;
    const anyZoneMatch = list.find(r => r && r.zone === zone);
    if (anyZoneMatch) return anyZoneMatch;
    return list.find(r => r && !r.blocked) || list[0] || null;
  }

  function getActiveRiderId() {
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const zone = document.getElementById("riderZoneSelect")?.value;
    if (zone) {
      const matched = getRiderForZone(zone, riders);
      if (matched && matched.id) return matched.id;
    }
    return localStorage.getItem(LOCKED_RIDER_KEY) || "";
  }

  function checkAndTriggerRiderAlerts(ordersList) {
    const riderId = getActiveRiderId();
    if (!riderId || !Array.isArray(ordersList)) return;

    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const rider = riders.find(r => r && r.id === riderId);
    const zone = document.getElementById("riderZoneSelect")?.value || rider?.zone || "";
    const allowed = Boolean(rider && rider.verified && !rider.blocked);
    const dutyOnline = Boolean(allowed && rider.dutyOnline !== false);

    const alertEvents = [];

    ordersList.forEach(o => {
      if (!o || !o.id) return;
      const rej = Array.isArray(o.rejectedBy) ? o.rejectedBy : [];
      if (rej.includes(riderId)) return;

      const isNewAvailable = allowed && dutyOnline && !o.assignedRider && o.zone === zone && !["Delivered", "Rejected by Shop"].includes(o.status);
      const isAssignedToMe = o.assignedRider === riderId && !["Delivered", "Rejected by Shop"].includes(o.status);

      if (isNewAvailable || isAssignedToMe) {
        alertEvents.push({ key: `NEW_${o.id}`, label: `🚨 ಹೊಸ ಆರ್ಡರ್ / ಸೇವೆ #${o.id} ಲಭ್ಯವಿದೆ!` });
      }

      const matchesMyZoneOrMe = o.assignedRider === riderId || (!o.assignedRider && o.zone === zone);
      if (allowed && dutyOnline && matchesMyZoneOrMe && o.status === "Ready for Pickup") {
        alertEvents.push({ key: `READY_${o.id}`, label: `📦 ಆರ್ಡರ್ #${o.id} Ready for Pickup ಆಗಿದೆ! ತಕ್ಷಣ ಪಿಕ್-ಅಪ್ ಮಾಡಿ.` });
      }
    });

    const currentKeys = alertEvents.map(e => e.key);
    if (seenRiderAlertKeys === null) {
      seenRiderAlertKeys = new Set(currentKeys);
      return;
    }

    const newlyTriggered = alertEvents.filter(e => !seenRiderAlertKeys.has(e.key));
    seenRiderAlertKeys = new Set(currentKeys);

    if (newlyTriggered.length > 0) {
      const msg = newlyTriggered[0].label;
      const banner = document.getElementById("riderAlertBanner");
      if (banner) {
        banner.textContent = `${msg} (Stop Alert)`;
        banner.style.display = "block";
      }
      playBigSirenAlert(3);
      toast(msg);
    }
  }

  async function pullRiderCloud(forceRender = false) {
    if (!forceRender && isUserTyping()) return;
    const [orders, zones, riders, rates] = await Promise.all([
      rtdbGet("orders"), rtdbGet("zones"), rtdbGet("riders"), rtdbGet("rates")
    ]);
    if (Array.isArray(orders)) {
      localStorage.setItem(ORDERS_KEY, JSON.stringify(orders));
      checkAndTriggerRiderAlerts(orders);
    }
    if (Array.isArray(zones) && zones.length) localStorage.setItem(ZONES_KEY, JSON.stringify(zones));
    if (Array.isArray(riders) && riders.length) localStorage.setItem(RIDERS_KEY, JSON.stringify(riders));
    if (rates && typeof rates === "object") localStorage.setItem(RATE_KEY, JSON.stringify(rates));

    const snap = JSON.stringify({ orders, zones, riders, rates, locked: getActiveRiderId(), tab: currentRiderTab });
    if (forceRender || snap !== lastRiderHash) {
      lastRiderHash = snap;
      syncSessionUI();
    }
  }

  function readList(key, fallback) {
    const raw = localStorage.getItem(key);
    if (!raw) { localStorage.setItem(key, JSON.stringify(fallback)); return [...fallback]; }
    try { const a = JSON.parse(raw); return Array.isArray(a) && a.length ? a : [...fallback]; } catch (e) { return [...fallback]; }
  }

  async function saveRiders(list) {
    const cloudR = await rtdbGet("riders");
    const merged = mergeArraysById(list, cloudR, "id");
    localStorage.setItem(RIDERS_KEY, JSON.stringify(merged));
    await rtdbPut("riders", merged);
  }

  function getOrders() {
    try { const a = JSON.parse(localStorage.getItem(ORDERS_KEY) || "[]"); return Array.isArray(a) ? a : []; } catch (e) { return []; }
  }

  async function saveOrders(a) {
    const cloudO = await rtdbGet("orders");
    const merged = mergeArraysById(a, cloudO, "id");
    localStorage.setItem(ORDERS_KEY, JSON.stringify(merged));
    await rtdbPut("orders", merged);
  }

  function getRates() {
    try {
      const parsed = JSON.parse(localStorage.getItem(RATE_KEY) || "{}");
      return {
        base: Math.max(0, safeNum(parsed.base, DEFAULT_RATES.base)),
        perKm: Math.max(0, safeNum(parsed.perKm, DEFAULT_RATES.perKm))
      };
    } catch (e) { return { ...DEFAULT_RATES }; }
  }

  function calcRiderPayout(distKm) {
    const r = getRates();
    const d = Math.max(0, safeNum(distKm, 3.5));
    return Math.round(r.base + d * r.perKm);
  }

  function loginRider() {
    unlockAudioContext();
    const sel = document.getElementById("loginRiderSelect");
    if (!sel || !sel.value) return;
    localStorage.setItem(LOCKED_RIDER_KEY, sel.value);
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === sel.value);
    const zones = readList(ZONES_KEY, DEFAULT_ZONES);
    const zSel = document.getElementById("riderZoneSelect");
    zSel.innerHTML = zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
    if (r && r.zone && [...zSel.options].some(op => op.value === r.zone)) {
      zSel.value = r.zone;
    }
    seenRiderAlertKeys = null;
    syncSessionUI();
    toast(`${sel.value} ಸಕ್ರಿಯವಾಗಿದೆ!`);
  }

  function onZoneChanged() {
    unlockAudioContext();
    const zone = document.getElementById("riderZoneSelect")?.value;
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const matchedRider = getRiderForZone(zone, riders);
    if (matchedRider && matchedRider.id) {
      localStorage.setItem(LOCKED_RIDER_KEY, matchedRider.id);
    }
    seenRiderAlertKeys = null;
    syncSessionUI();
    if (matchedRider) {
      toast(`📍 Zone ಬದಲಾಗಿದೆ • Rider: ${matchedRider.code} (${matchedRider.id})`);
    }
  }

  function setRiderTab(tab, btn) {
    unlockAudioContext();
    currentRiderTab = tab;
    ["active", "cash", "history"].forEach(t => {
      document.getElementById("view-" + t).style.display = t === tab ? "block" : "none";
    });
    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
    if (btn) btn.classList.add("active");
    renderRiderView();
  }

  async function toggleDutyStatus() {
    unlockAudioContext();
    const riderId = getActiveRiderId();
    if (!riderId) return;
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === riderId);
    if (!r) return;
    if (r.blocked || !r.verified) {
      toast("Verify ಅಥವಾ Active ಇದ್ದಾಗ ಮಾತ್ರ Duty ON ಮಾಡಬಹುದು.");
      return;
    }
    r.dutyOnline = !(r.dutyOnline !== false);
    await saveRiders(riders);
    syncSessionUI();
    toast(r.dutyOnline ? "🟢 Duty ONLINE (ಆರ್ಡರ್‌ಗಳು ಲಭ್ಯ)" : "⚫ Duty OFFLINE (ಹೊಸ ಆರ್ಡರ್‌ಗಳು ನಿಂತಿವೆ)");
  }

  async function togglePaymentMode(oid) {
    unlockAudioContext();
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    const cur = o.paymentMode || "CASH";
    o.paymentMode = cur === "CASH" ? "ONLINE" : "CASH";
    await saveOrders(orders);
    renderRiderView();
    toast(`#${oid} Payment: ${o.paymentMode}`);
  }

  async function settleAllHandCash() {
    unlockAudioContext();
    const riderId = getActiveRiderId();
    if (!riderId) return;
    const orders = getOrders();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const r = riders.find(x => x && x.id === riderId);

    const cashOrders = orders.filter(o =>
      o &&
      o.assignedRider === riderId &&
      o.status === "Delivered" &&
      (o.paymentMode || "CASH") === "CASH" &&
      !o.cashSettled
    );
    const pendingSum = cashOrders.reduce((s, o) => s + Math.max(0, safeNum(o.total, 0)), 0);
    if (!pendingSum) {
      toast("Settle ಮಾಡಲು ಬಾಕಿ Hand Cash ಇಲ್ಲ.");
      return;
    }
    cashOrders.forEach(o => { o.cashSettled = true; });
    if (r) {
      r.cashSettled = Math.max(0, safeNum(r.cashSettled, 0)) + pendingSum;
      await saveRiders(riders);
    }
    await saveOrders(orders);
    renderRiderView();
    toast(`₹${pendingSum} Hand Cash Settled ಎಂದು ದಾಖಲಾಗಿದೆ!`);
  }

  function syncSessionUI() {
    updateRiderSoundBtnUI();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const lockedId = localStorage.getItem(LOCKED_RIDER_KEY) || "";
    const loginCard = document.getElementById("loginCard");
    const dash = document.getElementById("activeDashboard");

    if (!lockedId) {
      loginCard.style.display = "block";
      dash.style.display = "none";
      document.getElementById("loginRiderSelect").innerHTML = riders
        .map(r => `<option value="${esc(r.id)}">${esc(r.code)} (${esc(r.id)} • ${esc(r.zone)})</option>`)
        .join("");
      return;
    }

    loginCard.style.display = "none";
    dash.style.display = "block";

    const zones = readList(ZONES_KEY, DEFAULT_ZONES);
    const zSel = document.getElementById("riderZoneSelect");
    const currentLockedRider = riders.find(r => r && r.id === lockedId);
    const prevZone = zSel.value;

    zSel.innerHTML = zones.map(z => `<option value="${esc(z)}">${esc(z)}</option>`).join("");
    if (prevZone && [...zSel.options].some(op => op.value === prevZone)) {
      zSel.value = prevZone;
    } else if (currentLockedRider && currentLockedRider.zone && [...zSel.options].some(op => op.value === currentLockedRider.zone)) {
      zSel.value = currentLockedRider.zone;
    }

    const activeRiderId = getActiveRiderId();
    const rider = riders.find(r => r && r.id === activeRiderId);

    const isOnline = Boolean(rider && rider.verified && !rider.blocked && rider.dutyOnline !== false);
    const dutyBtn = document.getElementById("dutyToggleBtn");
    const dutyLbl = document.getElementById("dutyLabel");
    dutyBtn.className = `duty-pill ${isOnline ? "duty-on" : "duty-off"}`;
    dutyLbl.textContent = isOnline ? "DUTY ON" : "DUTY OFF";

    document.getElementById("loggedRiderBadge").textContent = rider
      ? `${rider.code} • ${rider.id}`
      : activeRiderId;

    renderRiderView();
  }

  function canRiderWork(rider) {
    return Boolean(rider && rider.verified && !rider.blocked);
  }

  async function acceptOrder(oid) {
    unlockAudioContext();
    stopRiderVisualAlert();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const riderId = getActiveRiderId();
    const rider = riders.find(x => x && x.id === riderId);
    if (!canRiderWork(rider)) { toast("Rider Verify ಅಥವಾ Active ಆಗಿಲ್ಲ!"); return; }
    if (rider.dutyOnline === false) { toast("ಮೊದಲು Duty ON ಮಾಡಿ!"); return; }

    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    if (o.assignedRider && o.assignedRider !== rider.id) {
      toast("ಈ ಆರ್ಡರ್ ಈಗಾಗಲೇ ಬೇರೆ Rider ಗೆ ಅಸೈನ್ ಆಗಿದೆ.");
      renderRiderView();
      return;
    }
    o.assignedRider = rider.id;
    o.status = "Accepted";
    if (!o.paymentMode) o.paymentMode = "CASH";
    await saveOrders(orders);
    renderRiderView();
    toast(`ಆರ್ಡರ್ #${oid} Accept ಆಗಿದೆ!`);
  }

  async function rejectOrder(oid) {
    unlockAudioContext();
    stopRiderVisualAlert();
    const riderId = getActiveRiderId();
    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.rejectedBy = Array.isArray(o.rejectedBy) ? o.rejectedBy : [];
    if (!o.rejectedBy.includes(riderId)) o.rejectedBy.push(riderId);
    if (o.assignedRider === riderId) o.assignedRider = null;
    await saveOrders(orders);
    renderRiderView();
    toast(`ಆರ್ಡರ್ #${oid} Reject ಆಗಿದೆ.`);
  }

  async function updateRiderOrderStatus(oid, nextStatus) {
    unlockAudioContext();
    stopRiderVisualAlert();
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const riderId = getActiveRiderId();
    const rider = riders.find(x => x && x.id === riderId);
    if (!canRiderWork(rider)) { toast("Rider Verify ಅಥವಾ Active ಆಗಿಲ್ಲ!"); return; }

    const orders = getOrders();
    const o = orders.find(x => x && x.id === oid);
    if (!o) return;
    o.assignedRider = rider.id;
    o.status = nextStatus;
    if (!o.paymentMode) o.paymentMode = "CASH";
    if (nextStatus === "Delivered" && o.cashSettled === undefined) o.cashSettled = false;
    await saveOrders(orders);
    renderRiderView();
    toast(`#${oid} -> ${nextStatus}`);
  }

  function renderRiderView() {
    const riders = readList(RIDERS_KEY, DEFAULT_RIDERS);
    const riderId = getActiveRiderId();
    if (!riderId) return;

    const rider = riders.find(r => r && r.id === riderId);
    const zone = document.getElementById("riderZoneSelect").value;
    const allowed = canRiderWork(rider);
    const dutyOnline = Boolean(allowed && rider.dutyOnline !== false);

    const banner = document.getElementById("riderStatusBanner");
    if (!rider) {
      banner.innerHTML = "";
    } else if (rider.blocked) {
      banner.innerHTML = `<div class="alert-box alert-bad">🚫 ಈ Rider ID (${esc(rider.code)}) Admin ನಿಂದ BLOCK ಆಗಿದೆ. ಆರ್ಡರ್ ತೆಗೆದುಕೊಳ್ಳಲು ಸಾಧ್ಯವಿಲ್ಲ.</div>`;
    } else if (!rider.verified) {
      banner.innerHTML = `<div class="alert-box alert-warn">⏳ ಈ Rider ID (${esc(rider.code)}) ಇನ್ನೂ Admin ನಿಂದ VERIFY ಆಗಿಲ್ಲ. Verify ಆದ ನಂತರವೇ ಆರ್ಡರ್ ಸಿಗುತ್ತದೆ.</div>`;
    } else if (!dutyOnline) {
      banner.innerHTML = `<div class="alert-box alert-off">⚫ ನೀವು ಈಗ OFFLINE (Duty OFF) ಇದ್ದೀರಿ. ಹೊಸ ಆರ್ಡರ್ ತೆಗೆದುಕೊಳ್ಳಲು ಮೇಲಿನ DUTY ON ಬಟನ್ ಒತ್ತಿ.</div>`;
    } else {
      banner.innerHTML = `<div class="row-flex" style="margin-top:10px;"><span class="pill ok">🟢 Duty ON • Verified (${esc(rider.id)})</span><small style="color:var(--muted);">Zone: ${esc(zone)}</small></div>`;
    }

    const orders = getOrders().filter(Boolean);
    const myDelivered = orders.filter(o => o.assignedRider === riderId && o.status === "Delivered");
    const myActive = orders.filter(o => o.assignedRider === riderId && o.status !== "Delivered" && o.status !== "Rejected by Shop");

    const earnTotal = myDelivered.reduce((s, o) => s + calcRiderPayout(o.distanceKm), 0);
    const pendingHandCash = myDelivered
      .filter(o => (o.paymentMode || "CASH") === "CASH" && !o.cashSettled)
      .reduce((s, o) => s + Math.max(0, safeNum(o.total, 0)), 0);
    const settledCash = myDelivered
      .filter(o => (o.paymentMode || "CASH") === "CASH" && o.cashSettled)
      .reduce((s, o) => s + Math.max(0, safeNum(o.total, 0)), 0) + Math.max(0, safeNum(rider?.cashSettled, 0));

    document.getElementById("rEarnVal").textContent = "₹" + earnTotal;
    document.getElementById("rHandCashVal").textContent = "₹" + pendingHandCash;
    document.getElementById("rSettledCashVal").textContent = "₹" + settledCash;
    document.getElementById("rCountSummary").textContent = `${myDelivered.length} / ${myActive.length}`;

    const q = (document.getElementById("riderSearch")?.value || "").trim().toLowerCase();

    const visibleOrders = orders.filter(o => {
      if (o.status === "Rejected by Shop" || o.status === "Delivered") return false;
      const rej = Array.isArray(o.rejectedBy) ? o.rejectedBy : [];
      if (rej.includes(riderId)) return false;
      const matchesQuery = !q || String(o.id || "").toLowerCase().includes(q) || String(o.name || "").toLowerCase().includes(q);
      if (!matchesQuery) return false;
      if (o.assignedRider === riderId) return true;
      return (allowed && dutyOnline && !o.assignedRider && o.zone === zone);
    });

    const box = document.getElementById("riderOrdersBox");
    if (!allowed) {
      box.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>Rider Verified & Active ಇದ್ದಾಗ ಮಾತ್ರ ಆರ್ಡರ್‌ಗಳು ಲಭ್ಯವಾಗುತ್ತವೆ.</p>";
    } else if (!visibleOrders.length) {
      box.innerHTML = `<p style='color:var(--muted); margin-top:8px;'>${esc(riderId)} ಗೆ ಸದ್ಯಕ್ಕೆ ಯಾವುದೇ ಆಕ್ಟಿವ್ ಆರ್ಡರ್‌ಗಳಿಲ್ಲ.</p>`;
    } else {
      box.innerHTML = visibleOrders.map(o => {
        const dist = Math.max(0, safeNum(o.distanceKm, 3.5));
        const payout = calcRiderPayout(dist);
        const orderTotal = Math.max(0, safeNum(o.total, 0));
        const isMine = o.assignedRider === riderId;
        const payMode = o.paymentMode || "CASH";
        const isSvc = isServiceOrder(o);
        const kindBadge = getOrderKindBadge(o);
        const mapsUrl = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(o.addr || o.zone || "Kundapura")}`;
        const itemsList = Array.isArray(o.items) ? o.items : [];

        return `
          <div class="order-card">
            <div class="row-flex">
              <b>#${esc(o.id)} • ₹${orderTotal} <span style="color:var(--success);">(Earn: ₹${payout})</span></b>
              <div style="display:flex; gap:5px; align-items:center; flex-wrap:wrap;">
                <span class="${kindBadge.cls}">${esc(kindBadge.text)}</span>
                <span class="pill ${payMode === "CASH" ? "cash" : "online"}">${payMode === "CASH" ? "💵 Hand Cash" : "💳 Online"}</span>
                <span class="pill warn">${esc(o.status)}</span>
              </div>
            </div>
            ${isSvc ? `<div class="svc-hint">🏠 Direct Customer Visit (Shop Pickup ಇಲ್ಲ — ನೇರ ಸ್ಥಳಕ್ಕೆ ಹೋಗಿ ಕೆಲಸ ಮಾಡಿ)</div>` : ""}
            ${o.note ? `<div class="note-hint">📝 Note: ${esc(o.note)}</div>` : ""}
            <div style="margin-top:6px;"><b>ಗ್ರಾಹಕ:</b> ${esc(o.name)} • 📞 ${esc(o.phone)}</div>
            <div><b>ವಿಳಾಸ:</b> ${esc(o.addr)} (${dist} km • ${esc(o.zone)})</div>
            <small style="color:var(--muted); display:block; margin-top:4px;">
              ${itemsList.map(i => `${esc(i.name)}${i.cut ? ` (${esc(i.cut)})` : ""} ×${safeNum(i.qty, 1)}`).join(", ")}
            </small>
            <div style="display:flex; gap:7px; margin-top:10px; flex-wrap:wrap;">
              ${!isMine && dutyOnline ? `<button type="button" class="btn btn-sm btn-success" onclick="acceptOrder('${esc(o.id)}')">✓ Accept</button>` : ""}
              <button type="button" class="btn btn-sm btn-danger" onclick="rejectOrder('${esc(o.id)}')">✕ Reject</button>
              ${isMine && o.status !== "Out for Delivery" ? `<button type="button" class="btn btn-sm btn-blue" onclick="updateRiderOrderStatus('${esc(o.id)}', 'Out for Delivery')">🛵 ${isSvc ? "On Way to Visit" : "Out for Delivery"}</button>` : ""}
              ${isMine ? `<button type="button" class="btn btn-sm btn-success" onclick="updateRiderOrderStatus('${esc(o.id)}', 'Delivered')">✅ ${isSvc ? "Work Done / Delivered" : "Delivered"}</button>` : ""}
              <button type="button" class="btn btn-sm btn-purple" onclick="togglePaymentMode('${esc(o.id)}')">⇄ ${payMode === "CASH" ? "Set Online" : "Set Cash"}</button>
              ${o.phone ? `<a class="btn btn-sm" href="tel:${escAttr(o.phone)}">📞 Call</a>` : ""}
              <a class="btn btn-sm btn-accent" target="_blank" rel="noopener noreferrer" href="${escAttr(mapsUrl)}">🗺️ Map</a>
            </div>
          </div>
        `;
      }).join("");
    }

    const cashBox = document.getElementById("cashLedgerBox");
    const cashList = myDelivered.filter(o => (o.paymentMode || "CASH") === "CASH");
    if (!cashList.length) {
      cashBox.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಇನ್ನೂ ಯಾವುದೇ Hand Cash ಡೆಲಿವರಿ / ಸೇವೆ ದಾಖಲಾಗಿಲ್ಲ.</p>";
    } else {
      cashBox.innerHTML = cashList.map(o => `
        <div class="order-card row-flex">
          <div>
            <b>#${esc(o.id)} • ₹${Math.max(0, safeNum(o.total, 0))}</b> <small style="color:var(--muted);">(${esc(o.name)})</small><br>
            <small style="color:var(--muted);">Address: ${esc(o.addr)}</small>
          </div>
          <span class="pill ${o.cashSettled ? "ok" : "cash"}">${o.cashSettled ? "✓ Settled" : "💵 Pending Hand Cash"}</span>
        </div>
      `).join("");
    }

    const histBox = document.getElementById("historyOrdersBox");
    if (!myDelivered.length) {
      histBox.innerHTML = "<p style='color:var(--muted); margin-top:8px;'>ಇನ್ನೂ ಯಾವುದೇ ಆರ್ಡರ್ / ಸೇವೆ ಪೂರ್ಣಗೊಂಡಿಲ್ಲ.</p>";
    } else {
      histBox.innerHTML = myDelivered.map(o => {
        const dist = Math.max(0, safeNum(o.distanceKm, 3.5));
        const payout = calcRiderPayout(dist);
        const orderTotal = Math.max(0, safeNum(o.total, 0));
        const payMode = o.paymentMode || "CASH";
        return `
          <div class="order-card">
            <div class="row-flex">
              <b>#${esc(o.id)} • Order ₹${orderTotal} • <span style="color:var(--success);">Earned ₹${payout}</span></b>
              <span class="pill ok">Delivered</span>
            </div>
            <small style="color:var(--muted); display:block; margin-top:3px;">
              ${esc(o.name)} • ${dist} km • Mode: ${payMode === "CASH" ? "Hand Cash" : "Online"}
            </small>
          </div>
        `;
      }).join("");
    }
  }

  function esc(s) {
    return String(s || "").replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
  }
  function escAttr(s) { return esc(s); }

  document.addEventListener("pointerdown", unlockAudioContext, { passive: true });
  document.addEventListener("keydown", unlockAudioContext, { passive: true });
  window.addEventListener("error", () => {});
  window.addEventListener("unhandledrejection", () => {});
  syncSessionUI();
  pullRiderCloud(true);
  setInterval(() => pullRiderCloud(false), 5000);
</script>
</body>
</html>
