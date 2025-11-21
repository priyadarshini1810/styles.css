# styles.css
:root {
  --bg: #0b0f14;
  --panel: rgba(18, 22, 28, 0.6);
  --glass-border: rgba(255, 255, 255, 0.08);
  --text: #dfe7f5;
  --muted: #a3afc2;
  --neon: #00e5ff;
  --accent: #7c4dff;
  --success: #00d68f;
  --warning: #ff9f0a;
  --danger: #ff5252;

  --car: #ff3b3b;    /* Red */
  --bike: #ff8c1a;   /* Orange */
  --truck: #b26bff;  /* Purple */

  --radius: 16px;
  --shadow: 0 20px 40px rgba(0,0,0,0.35);
  --blur: blur(12px);
}

* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: 'Poppins', system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  color: var(--text);
  background: radial-gradient(circle at 10% 10%, #0b0f14, #06080c 50%, #04070a 100%);
  overflow: hidden;
}

/* Loader */
#loader {
  position: fixed; inset: 0;
  display: grid; place-items: center;
  background: linear-gradient(180deg, #04070a, #0b0f14);
  z-index: 9999;
}
.spinner {
  width: 64px; height: 64px;
  border: 6px solid rgba(255,255,255,0.1);
  border-top-color: var(--neon);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
.loader-text {
  margin-top: 12px; letter-spacing: 1px;
  color: var(--muted);
}
@keyframes spin { to { transform: rotate(360deg); } }

/* Layout */
.app { display: grid; grid-template-columns: 280px 1fr; height: 100vh; }
.sidebar {
  background: linear-gradient(180deg, rgba(12, 16, 22, 0.7), rgba(8, 12, 18, 0.8));
  border-right: 1px solid var(--glass-border);
  backdrop-filter: var(--blur);
  padding: 20px;
}
.brand {
  display: flex; align-items: center; gap: 12px;
  font-weight: 700; font-size: 20px;
}
.brand i { color: var(--neon); text-shadow: 0 0 8px var(--neon); }
.sidebar nav { margin-top: 24px; display: grid; gap: 8px; }
.nav-link {
  display: flex; align-items: center; gap: 12px;
  padding: 12px 14px; border-radius: 12px;
  color: var(--text); text-decoration: none;
  border: 1px solid transparent;
  transition: all .2s ease;
}
.nav-link i { width: 22px; text-align: center; color: var(--muted); }
.nav-link:hover { background: rgba(255,255,255,0.04); border-color: var(--glass-border); transform: translateX(2px); }
.nav-link.active { background: rgba(0,229,255,0.08); border-color: rgba(0,229,255,0.25); }
.sidebar-footer { margin-top: auto; }
.content { position: relative; overflow: auto; }
.topbar {
  position: sticky; top: 0; z-index: 20;
  display: flex; justify-content: space-between; align-items: center;
  padding: 16px 24px;
  background: rgba(10, 14, 20, 0.6);
  backdrop-filter: var(--blur);
  border-bottom: 1px solid var(--glass-border);
}
.page-title { font-size: 18px; font-weight: 600; }
.theme-toggle {
  width: 40px; height: 40px; border-radius: 12px;
  border: 1px solid var(--glass-border);
  background: rgba(255,255,255,0.04); color: var(--text);
  cursor: pointer; transition: all .2s ease;
}
.theme-toggle:hover { transform: scale(1.05); }
#view { padding: 24px; }

/* Cards / glassmorphism */
.glass {
  background: var(--panel);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  backdrop-filter: var(--blur);
}

/* Buttons */
.btn {
  padding: 10px 14px; border-radius: 12px;
  border: none; cursor: pointer;
  font-weight: 600; letter-spacing: .2px;
  transition: transform .2s ease, box-shadow .2s ease, background .2s ease, opacity .2s ease;
}
.btn:hover { transform: translateY(-1px); }
.btn:active { transform: translateY(0); opacity: .9; }
.btn-primary {
  background: linear-gradient(90deg, var(--neon), #4be1ff);
  color: #021014;
}
.btn-outline {
  background: transparent; color: var(--text);
  border: 1px solid var(--glass-border);
}
.icon-btn {
  width: 36px; height: 36px; border-radius: 10px;
  border: 1px solid var(--glass-border);
  background: rgba(255,255,255,0.03); color: var(--text);
  cursor: pointer;
}

/* Grid slots */
.slot-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 14px;
}
.slot {
  position: relative; padding: 16px;
  display: grid; gap: 10px;
  border-radius: 16px; overflow: hidden;
  transition: transform .2s ease, box-shadow .2s ease, background .3s ease;
}
.slot:hover { transform: translateY(-2px); }
.slot .slot-header { display: flex; justify-content: space-between; align-items: center; }
.slot .slot-type { display: inline-flex; align-items: center; gap: 8px; font-weight: 600; }
.slot .slot-type i { filter: drop-shadow(0 0 6px rgba(255,255,255,0.2)); }
.badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 6px 10px; border-radius: 999px;
  font-size: 13px; font-weight: 600;
  background: rgba(255,255,255,0.08);
  border: 1px solid var(--glass-border);
}

/* Slot color accents */
.slot.car { border-left: 6px solid var(--car); }
.slot.bike { border-left: 6px solid var(--bike); }
.slot.truck { border-left: 6px solid var(--truck); }
.slot.empty { border-left: 6px solid rgba(255,255,255,0.2); opacity: .9; }

/* Info rows */
.info-row { display: flex; align-items: center; gap: 10px; font-size: 14px; color: var(--muted); }
.info-row .label { width: 120px; color: var(--text); font-weight: 600; }

/* Actions */
.slot-actions { display: flex; gap: 8px; }
.slot-actions .btn { font-size: 13px; padding: 8px 12px; }
.btn-remove { background: linear-gradient(90deg, var(--danger), #ff7b7b); color: #160303; }
.btn-details { background: rgba(255,255,255,0.06); border: 1px solid var(--glass-border); color: var(--text); }

/* Forms */
.form { display: grid; gap: 14px; max-width: 640px; }
.form-row { display: grid; gap: 8px; }
.input, select {
  width: 100%; padding: 12px 14px; border-radius: 12px;
  border: 1px solid var(--glass-border);
  background: rgba(255,255,255,0.03); color: var(--text);
}
.input:focus, select:focus { outline: none; border-color: rgba(0,229,255,0.35); }

/* Validation */
.error { color: var(--danger); font-size: 13px; }
.invalid { border-color: rgba(255,82,82,0.6) !important; }

/* Table */
.table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 16px; }
.table th, .table td { padding: 12px 14px; border-bottom: 1px solid var(--glass-border); text-align: left; }
.table th { background: rgba(255,255,255,0.04); font-weight: 700; }
.table tr:hover td { background: rgba(255,255,255,0.03); }

/* Analytics */
.kpis { display: grid; grid-template-columns: repeat(4, minmax(200px, 1fr)); gap: 12px; margin-bottom: 16px; }
.kpi { padding: 14px; display: grid; gap: 6px; }
.kpi .label { color: var(--muted); font-size: 13px; }
.kpi .value { font-size: 22px; font-weight: 700; }

/* Charts */
.charts { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.chart { padding: 14px; overflow: hidden; }

/* Modal */
.modal { position: fixed; inset: 0; display: grid; place-items: center; background: rgba(0,0,0,0.5); z-index: 100; }
.modal.hidden { display: none; }
.modal-content { width: min(720px, 92vw); padding: 16px; }
.modal-header { display: flex; justify-content: space-between; align-items: center; }
.modal-body { margin-top: 12px; }
.modal-footer { margin-top: 16px; display: flex; justify-content: flex-end; gap: 10px; }

/* Toasts */
#toasts { position: fixed; top: 20px; right: 20px; display: grid; gap: 8px; z-index: 1000; }
.toast {
  padding: 12px 14px; border-radius: 12px;
  background: rgba(255,255,255,0.06); border: 1px solid var(--glass-border);
  color: var(--text); box-shadow: var(--shadow);
  animation: slideIn .2s ease;
}
.toast.success { border-color: rgba(0,214,143,0.45); }
.toast.error { border-color: rgba(255,82,82,0.45); }
@keyframes slideIn { from { transform: translateY(-8px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }

/* Home hero */
.hero {
  display: grid; gap: 16px; grid-template-columns: 1.4fr 1fr; align-items: center;
}
.hero-card { padding: 18px; }
.hero h1 { font-size: 32px; margin: 0; }
.hero p { color: var(--muted); }

/* Responsive */
@media (max-width: 1024px) {
  .app { grid-template-columns: 88px 1fr; }
  .brand span { display: none; }
  .nav-link span { display: none; }
  .kpis { grid-template-columns: repeat(2, 1fr); }
  .charts { grid-template-columns: 1fr; }
}
@media (max-width: 720px) {
  .hero { grid-template-columns: 1fr; }
  .slot-grid { grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); }
  .kpis { grid-template-columns: 1fr 1fr; }
}
