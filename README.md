# Fitstreak- <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FitStreak — Fitness & Activity Tracker</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --bg: #0a0e17;
      --card: rgba(20, 27, 45, 0.85);
      --border: rgba(255, 255, 255, 0.09);
      --mint: #00f5a0;
      --cyan: #00d9f5;
      --amber: #ffb800;
      --coral: #ff4d6d;
      --text: #f3f6fc;
      --muted: #9aa6bf;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at 15% 15%, rgba(0, 217, 245, 0.14), transparent 40%),
                  radial-gradient(circle at 85% 10%, rgba(0, 245, 160, 0.12), transparent 35%),
                  var(--bg);
      color: var(--text);
      padding: 20px;
    }
    .app { max-width: 1120px; margin: 0 auto; display: grid; gap: 16px; }
    header {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 12px;
      background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 16px 20px;
    }
    .goal-box { display: flex; align-items: center; gap: 8px; }
    .alerts { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 12px; }
    .alert { padding: 12px 16px; border-radius: 12px; border: 1px solid var(--border); font-weight: 500; }
    .alert.warn { background: rgba(255, 184, 0, 0.14); border-color: rgba(255, 184, 0, 0.45); color: #ffd466; }
    .alert.info { background: rgba(0, 217, 245, 0.14); border-color: rgba(0, 217, 245, 0.45); color: #8ceeff; }
    .alert.ok { background: rgba(0, 245, 160, 0.14); border-color: rgba(0, 245, 160, 0.45); color: #7dffcf; }
    .kpis { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 12px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 16px;
      transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .kpi-val { font-size: 28px; font-weight: 700; color: var(--mint); margin-top: 6px; }
    .bar-wrap { height: 12px; background: rgba(255,255,255,0.08); border-radius: 999px; overflow: hidden; margin-top: 10px; }
    .bar-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--cyan), var(--mint)); transition: width 0.7s ease; }
    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 16px; }
    form { display: grid; gap: 10px; }
    label { font-size: 13px; color: var(--muted); display: grid; gap: 4px; }
    input, select, button {
      background: rgba(10, 14, 23, 0.85); color: var(--text); border: 1px solid var(--border);
      border-radius: 10px; padding: 10px 12px; font-size: 14px;
    }
    button { cursor: pointer; font-weight: 600; }
    button.primary { background: var(--mint); color: #06131a; border: none; }
    button.danger { background: rgba(255, 77, 109, 0.18); color: #ff94a8; border-color: rgba(255, 77, 109, 0.4); }
    .error { color: #ff7b93; font-size: 13px; min-height: 18px; }
    .filters { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; margin-bottom: 12px; }
    table { width: 100%; border-collapse: collapse; font-size: 14px; }
    th, td { padding: 10px 8px; border-bottom: 1px solid var(--border); text-align: left; }
    .actions { display: flex; gap: 6px; flex-wrap: wrap; }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div>
        <h1 style="margin:0;font-size:22px;">FitStreak</h1>
        <div style="color:var(--muted);font-size:13px;">Student Fitness &amp; Activity Tracker (Last 7 Days)</div>
      </div>
      <div class="goal-box">
        <label style="margin:0;">Weekly Goal (min)</label>
        <input id="goalInput" type="number" min="1" step="1" style="width:95px;" />
      </div>
    </header>

    <section class="alerts">
      <div id="inactivityAlert" class="alert info"></div>
      <div id="goalAlert" class="alert info"></div>
    </section>

    <section class="kpis">
      <div class="card">
        <div style="color:var(--muted);font-size:13px;">Total Active Minutes (7d)</div>
        <div id="totalMinutes" class="kpi-val">0</div>
      </div>
      <div class="card">
        <div style="color:var(--muted);font-size:13px;">Active Days (7d)</div>
        <div id="activeDays" class="kpi-val">0 / 7</div>
      </div>
      <div class="card">
        <div style="color:var(--muted);font-size:13px;">Goal Progress</div>
        <div id="goalPct" class="kpi-val">0%</div>
        <div class="bar-wrap"><div id="goalBar" class="bar-fill"></div></div>
      </div>
    </section>

    <section class="grid-2">
      <div class="card">
        <h2 id="formTitle" style="margin:0 0 12px;font-size:17px;">Log Activity</h2>
        <form id="entryForm" novalidate>
          <input type="hidden" id="editId" />
          <label>Date <input type="date" id="dateInput" required /></label>
          <label>Activity
            <select id="activityInput">
              <option value="Walking">Walking</option>
              <option value="Cycling">Cycling</option>
              <option value="Running">Running</option>
              <option value="Sports">Sports</option>
              <option value="Yoga">Yoga</option>
            </select>
          </label>
          <label>Minutes <input type="number" id="minutesInput" min="1" step="1" placeholder="e.g. 30" required /></label>
          <label>Energy after (1–5) <input type="number" id="energyInput" min="1" max="5" step="1" value="4" required /></label>
          <div id="formError" class="error"></div>
          <div class="actions">
            <button type="submit" class="primary" id="submitBtn">Save Entry</button>
            <button type="button" id="cancelEditBtn" style="display:none;">Cancel</button>
          </div>
        </form>
      </div>

      <div class="card">
        <h2 style="margin:0 0 12px;font-size:17px;">Minutes by Activity Type (7d)</h2>
        <canvas id="activityChart" height="210"></canvas>
      </div>
    </section>

    <section class="card">
      <h2 style="margin:0 0 12px;font-size:17px;">Saved History</h2>
      <div class="filters">
        <input id="searchInput" type="search" placeholder="Search activity..." />
        <select id="categoryFilter">
          <option value="ALL">All Activities</option>
          <option value="Walking">Walking</option>
          <option value="Cycling">Cycling</option>
          <option value="Running">Running</option>
          <option value="Sports">Sports</option>
          <option value="Yoga">Yoga</option>
        </select>
        <input id="startDateFilter" type="date" />
        <input id="endDateFilter" type="date" />
      </div>
      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr><th>Date</th><th>Activity</th><th>Minutes</th><th>Energy</th><th>Actions</th></tr>
          </thead>
          <tbody id="historyBody"></tbody>
        </table>
      </div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "fitstreak_entries_v1";
    const GOAL_KEY = "fitstreak_goal_v1";

    function todayISO() {
      const d = new Date();
      return d.toISOString().slice(0, 10);
    }

    function daysAgoISO(n) {
      const d = new Date();
      d.setDate(d.getDate() - n);
      return d.toISOString().slice(0, 10);
    }

    const seedEntries = [
      { id: "1", date: daysAgoISO(1), activity: "Cycling", minutes: 45, energy: 5 },
      { id: "2", date: daysAgoISO(2), activity: "Walking", minutes: 30, energy: 4 },
      { id: "3", date: daysAgoISO(4), activity: "Sports", minutes: 60, energy: 4 },
      { id: "4", date: daysAgoISO(6), activity: "Yoga", minutes: 45, energy: 5 }
    ];

    let entries = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null") || seedEntries;
    let weeklyGoal = Number(localStorage.getItem(GOAL_KEY)) || 300;
    let chart;

    const goalInput = document.getElementById("goalInput");
    const dateInput = document.getElementById("dateInput");
    const activityInput = document.getElementById("activityInput");
    const minutesInput = document.getElementById("minutesInput");
    const energyInput = document.getElementById("energyInput");
    const editIdInput = document.getElementById("editId");
    const formError = document.getElementById("formError");

    goalInput.value = weeklyGoal;
    dateInput.value = todayISO();
    dateInput.max = todayISO();

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
      localStorage.setItem(GOAL_KEY, String(weeklyGoal));
    }

    function validateEntry(date, activity, minutes, energy) {
      const today = todayISO();
      if (!date || date > today) return "Enter a valid date on or before today.";
      if (!activity) return "Select an activity.";
      if (!Number.isInteger(minutes) || minutes <= 0) return "Minutes must be a positive whole number.";
      if (!Number.isInteger(energy) || energy < 1 || energy > 5) return "Energy must be between 1 and 5.";
      return "";
    }

    function render() {
      const sorted = [...entries].sort((a, b) => b.date.localeCompare(a.date));
      const cutoff = daysAgoISO(6);
      const today = todayISO();
      const last7 = sorted.filter(e => e.date >= cutoff && e.date <= today);

      const totalMins = last7.reduce((sum, e) => sum + e.minutes, 0);
      const activeDaysCount = new Set(last7.map(e => e.date)).size;
      const pct = Math.min(100, Math.round((totalMins / weeklyGoal) * 100));

      document.getElementById("totalMinutes").textContent = totalMins;
      document.getElementById("activeDays").textContent = `${activeDaysCount} / 7`;
      document.getElementById("goalPct").textContent = `${pct}%`;
      document.getElementById("goalBar").style.width = `${pct}%`;

      const inactivityEl = document.getElementById("inactivityAlert");
      if (!sorted.length) {
        inactivityEl.className = "alert warn";
        inactivityEl.textContent = "No activity logged for 3 days. Time to move!";
      } else {
        const latest = new Date(sorted[0].date + "T00:00:00");
        const now = new Date(today + "T00:00:00");
        const diffDays = Math.floor((now - latest) / 86400000);
        if (diffDays >= 3) {
          inactivityEl.className = "alert warn";
          inactivityEl.textContent = "No activity logged for 3 days. Time to move!";
        } else {
          inactivityEl.className = "alert ok";
          inactivityEl.textContent = `Active recently — last workout logged ${diffDays === 0 ? "today" : diffDays + " day(s) ago"}.`;
        }
      }

      const gap = weeklyGoal - totalMins;
      const goalEl = document.getElementById("goalAlert");
      if (gap > 0) {
        goalEl.className = "alert info";
        goalEl.textContent = `You’re ${gap} minutes short of this week’s goal.`;
      } else {
        goalEl.className = "alert ok";
        goalEl.textContent = `Weekly goal reached! ${Math.abs(gap)} minutes above target.`;
      }

      const byActivity = {};
      for (const e of last7) byActivity[e.activity] = (byActivity[e.activity] || 0) + e.minutes;
      const labels = Object.keys(byActivity);
      const values = Object.values(byActivity);
      if (chart) chart.destroy();
      chart = new Chart(document.getElementById("activityChart"), {
        type: "doughnut",
        data: {
          labels,
          datasets: [{ data: values, backgroundColor: ["#00f5a0", "#00d9f5", "#ffb800", "#ff4d6d", "#9b8cff"] }]
        },
        options: { plugins: { legend: { labels: { color: "#f3f6fc" } } } }
      });

      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const cat = document.getElementById("categoryFilter").value;
      const start = document.getElementById("startDateFilter").value;
      const end = document.getElementById("endDateFilter").value;

      const filtered = sorted.filter(e => {
        if (cat !== "ALL" && e.activity !== cat) return false;
        if (start && e.date < start) return false;
        if (end && e.date > end) return false;
        if (q && !e.activity.toLowerCase().includes(q) && !e.date.includes(q)) return false;
        return true;
      });

      const tbody = document.getElementById("historyBody");
      tbody.innerHTML = filtered.map(e => `
        <tr>
          <td>${e.date}</td>
          <td>${e.activity}</td>
          <td>${e.minutes} min</td>
          <td>${e.energy}/5</td>
          <td class="actions">
            <button type="button" onclick="startEdit('${e.id}')">Edit</button>
            <button type="button" class="danger" onclick="deleteEntry('${e.id}')">Delete</button>
          </td>
        </tr>
      `).join("") || `<tr><td colspan="5" style="color:var(--muted);">No matching records.</td></tr>`;
    }

    document.getElementById("entryForm").addEventListener("submit", (ev) => {
      ev.preventDefault();
      const date = dateInput.value;
      const activity = activityInput.value;
      const minutes = Number(minutesInput.value);
      const energy = Number(energyInput.value);
      const err = validateEntry(date, activity, minutes, energy);
      if (err) { formError.textContent = err; return; }
      formError.textContent = "";

      const editId = editIdInput.value;
      if (editId) {
        entries = entries.map(e => e.id === editId ? { id: editId, date, activity, minutes, energy } : e);
        resetForm();
      } else {
        entries.push({ id: String(Date.now()), date, activity, minutes, energy });
        minutesInput.value = "";
        dateInput.value = todayISO();
      }
      saveState();
      render();
    });

    window.startEdit = (id) => {
      const item = entries.find(e => e.id === id);
      if (!item) return;
      editIdInput.value = item.id;
      dateInput.value = item.date;
      activityInput.value = item.activity;
      minutesInput.value = item.minutes;
      energyInput.value = item.energy;
      document.getElementById("formTitle").textContent = "Edit Activity";
      document.getElementById("submitBtn").textContent = "Update Entry";
      document.getElementById("cancelEditBtn").style.display = "inline-block";
    };

    function resetForm() {
      editIdInput.value = "";
      document.getElementById("formTitle").textContent = "Log Activity";
      document.getElementById("submitBtn").textContent = "Save Entry";
      document.getElementById("cancelEditBtn").style.display = "none";
      minutesInput.value = "";
      dateInput.value = todayISO();
      formError.textContent = "";
    }

    document.getElementById("cancelEditBtn").addEventListener("click", resetForm);
    window.deleteEntry = (id) => {
      entries = entries.filter(e => e.id !== id);
      saveState();
      render();
    };

    goalInput.addEventListener("change", () => {
      const val = Number(goalInput.value);
      if (Number.isInteger(val) && val > 0) {
        weeklyGoal = val;
        saveState();
        render();
      } else {
        goalInput.value = weeklyGoal;
      }
    });

    ["searchInput", "categoryFilter", "startDateFilter", "endDateFilter"].forEach(id => {
      document.getElementById(id).addEventListener("input", render);
      document.getElementById(id).addEventListener("change", render);
    });

    render();
  </script>
</body>
</html>
