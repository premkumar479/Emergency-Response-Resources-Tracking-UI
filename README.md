<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Emergency Response & Resources Tracking UI</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0f172a;
    --navy-light: #1e293b;
    --navy-mid: #334155;
    --red: #ef4444;
    --red-dark: #b91c1c;
    --red-glow: rgba(239,68,68,0.18);
    --amber: #f59e0b;
    --green: #10b981;
    --blue: #3b82f6;
    --blue-dark: #1d4ed8;
    --sky: #0ea5e9;
    --white: #ffffff;
    --off-white: #f8fafc;
    --muted: #94a3b8;
    --border: rgba(255,255,255,0.07);
    --card-bg: rgba(30,41,59,0.95);
    --glass: rgba(255,255,255,0.04);
    --radius: 16px;
    --shadow: 0 8px 32px rgba(0,0,0,0.4);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--navy);
    color: var(--white);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ─── BACKGROUND ─── */
  .bg-grid {
    position: fixed; inset: 0; z-index: 0;
    background-image:
      linear-gradient(rgba(239,68,68,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(239,68,68,0.03) 1px, transparent 1px);
    background-size: 48px 48px;
    pointer-events: none;
  }
  .bg-glow {
    position: fixed; z-index: 0; pointer-events: none;
    border-radius: 50%; filter: blur(120px); opacity: 0.18;
  }
  .bg-glow-1 { width: 600px; height: 600px; background: #ef4444; top: -200px; right: -200px; }
  .bg-glow-2 { width: 500px; height: 500px; background: #3b82f6; bottom: -150px; left: -150px; }

  /* ─── PAGES ─── */
  .page { display: none !important; position: relative; z-index: 1; }
  .page.active { display: block !important; }
  .page.active#page-login { display: flex !important; }
  .page.fade-in { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: translateY(0); } }

  /* ─── LOGIN PAGE ─── */
  #page-login {
    min-height: 100vh;
    align-items: center; justify-content: center;
  }
  .login-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 24px;
    padding: 52px 44px;
    width: 100%; max-width: 420px;
    box-shadow: var(--shadow), 0 0 0 1px rgba(239,68,68,0.1);
    animation: fadeIn 0.5s ease;
    backdrop-filter: blur(12px);
  }
  .login-icon {
    width: 72px; height: 72px;
    background: linear-gradient(135deg, var(--red), var(--red-dark));
    border-radius: 20px;
    display: flex; align-items: center; justify-content: center;
    font-size: 36px;
    margin: 0 auto 24px;
    box-shadow: 0 0 32px var(--red-glow);
    animation: pulse-icon 2s ease-in-out infinite;
  }
  @keyframes pulse-icon {
    0%, 100% { box-shadow: 0 0 32px var(--red-glow); }
    50% { box-shadow: 0 0 52px rgba(239,68,68,0.4); }
  }
  .login-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 28px; font-weight: 700;
    text-align: center; letter-spacing: 1px;
    margin-bottom: 6px;
  }
  .login-subtitle {
    text-align: center; color: var(--muted); font-size: 13px;
    margin-bottom: 36px;
  }
  .form-group { margin-bottom: 18px; }
  .form-group label {
    display: block; font-size: 12px; font-weight: 600;
    color: var(--muted); letter-spacing: 0.8px; text-transform: uppercase;
    margin-bottom: 8px;
  }
  .form-control {
    width: 100%;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px;
    padding: 13px 16px;
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    transition: border-color 0.2s, box-shadow 0.2s;
    outline: none;
  }
  .form-control:focus {
    border-color: var(--blue);
    box-shadow: 0 0 0 3px rgba(59,130,246,0.15);
  }
  .form-control::placeholder { color: var(--muted); }
  select.form-control { cursor: pointer; }
  select.form-control option { background: var(--navy-light); }

  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 8px;
    padding: 13px 24px;
    border: none; border-radius: 10px;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px; font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    letter-spacing: 0.3px;
    text-decoration: none;
  }
  .btn-primary { background: var(--blue); color: white; width: 100%; margin-top: 8px; }
  .btn-primary:hover { background: var(--blue-dark); transform: translateY(-1px); box-shadow: 0 8px 20px rgba(59,130,246,0.3); }
  .btn-danger { background: var(--red); color: white; }
  .btn-danger:hover { background: var(--red-dark); transform: translateY(-1px); box-shadow: 0 8px 20px rgba(239,68,68,0.3); }
  .btn-ghost {
    background: transparent;
    color: var(--muted);
    border: 1px solid var(--border);
    font-size: 13px;
    padding: 9px 18px;
    border-radius: 8px;
  }
  .btn-ghost:hover { background: var(--glass); color: var(--white); border-color: rgba(255,255,255,0.15); }
  .btn-outline { background: transparent; border: 1px solid rgba(255,255,255,0.15); color: var(--white); }
  .btn-outline:hover { background: var(--glass); }

  .login-divider {
    text-align: center; color: var(--muted); font-size: 12px;
    margin: 20px 0;
    position: relative;
  }
  .login-divider::before, .login-divider::after {
    content: ''; position: absolute; top: 50%;
    width: 38%; height: 1px; background: var(--border);
  }
  .login-divider::before { left: 0; }
  .login-divider::after { right: 0; }

  /* ─── HOME PAGE ─── */
  #page-home { min-height: 100vh; padding: 0 0 60px; }

  .top-bar {
    display: flex; align-items: center; justify-content: space-between;
    padding: 20px 40px;
    border-bottom: 1px solid var(--border);
    background: rgba(15,23,42,0.8);
    backdrop-filter: blur(12px);
    position: sticky; top: 0; z-index: 100;
  }
  .top-bar-brand {
    display: flex; align-items: center; gap: 12px;
  }
  .top-bar-icon {
    width: 38px; height: 38px;
    background: linear-gradient(135deg, var(--red), var(--red-dark));
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
    box-shadow: 0 0 16px var(--red-glow);
  }
  .top-bar-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 18px; font-weight: 700; letter-spacing: 0.5px;
  }
  .top-bar-title span { color: var(--red); }
  .top-bar-right { display: flex; align-items: center; gap: 16px; }
  .user-chip {
    display: flex; align-items: center; gap: 10px;
    background: var(--glass);
    border: 1px solid var(--border);
    padding: 8px 14px;
    border-radius: 100px;
    font-size: 13px;
  }
  .user-avatar {
    width: 28px; height: 28px;
    background: linear-gradient(135deg, var(--blue), var(--sky));
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 12px; font-weight: 700;
  }

  .home-hero {
    text-align: center;
    padding: 60px 40px 48px;
  }
  .status-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(16,185,129,0.1);
    border: 1px solid rgba(16,185,129,0.25);
    color: var(--green);
    padding: 6px 14px;
    border-radius: 100px;
    font-size: 12px; font-weight: 600; letter-spacing: 0.5px;
    margin-bottom: 24px;
  }
  .status-dot {
    width: 7px; height: 7px;
    background: var(--green);
    border-radius: 50%;
    animation: blink 1.4s ease-in-out infinite;
  }
  @keyframes blink { 0%,100% { opacity: 1; } 50% { opacity: 0.3; } }

  .home-hero h1 {
    font-family: 'Rajdhani', sans-serif;
    font-size: clamp(28px, 4vw, 48px);
    font-weight: 700;
    line-height: 1.1;
    letter-spacing: 0.5px;
    margin-bottom: 16px;
  }
  .home-hero h1 em {
    font-style: normal;
    background: linear-gradient(90deg, var(--red), #f97316);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .home-hero p {
    color: var(--muted); font-size: 15px; max-width: 500px;
    margin: 0 auto;
  }

  /* ─── STAT STRIP ─── */
  .stat-strip {
    display: flex; gap: 1px;
    background: var(--border);
    border: 1px solid var(--border);
    border-radius: 14px;
    overflow: hidden;
    margin: 0 40px 52px;
  }
  .stat-item {
    flex: 1;
    background: var(--card-bg);
    padding: 20px 24px;
    display: flex; align-items: center; gap: 14px;
  }
  .stat-item:first-child { border-radius: 13px 0 0 13px; }
  .stat-item:last-child { border-radius: 0 13px 13px 0; }
  .stat-icon { font-size: 24px; flex-shrink: 0; }
  .stat-num {
    font-family: 'Rajdhani', sans-serif;
    font-size: 26px; font-weight: 700;
    line-height: 1;
  }
  .stat-label { color: var(--muted); font-size: 11px; margin-top: 2px; font-weight: 500; letter-spacing: 0.5px; }
  .stat-green .stat-num { color: var(--green); }
  .stat-blue .stat-num { color: var(--sky); }
  .stat-amber .stat-num { color: var(--amber); }
  .stat-red .stat-num { color: var(--red); }

  /* ─── CARDS GRID ─── */
  .cards-section { padding: 0 40px; }
  .section-label {
    font-size: 11px; font-weight: 700;
    color: var(--muted); letter-spacing: 1.5px;
    text-transform: uppercase; margin-bottom: 20px;
  }
  .cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 16px;
  }
  .feature-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 28px 24px;
    cursor: pointer;
    transition: all 0.25s ease;
    position: relative;
    overflow: hidden;
    backdrop-filter: blur(6px);
  }
  .feature-card::before {
    content: '';
    position: absolute; inset: 0;
    opacity: 0;
    transition: opacity 0.25s;
    border-radius: var(--radius);
  }
  .feature-card:hover { transform: translateY(-4px); box-shadow: 0 20px 48px rgba(0,0,0,0.4); }
  .feature-card:hover::before { opacity: 1; }
  .feature-card:hover .card-arrow { transform: translateX(4px); opacity: 1; }

  .card-red::before { background: linear-gradient(135deg, rgba(239,68,68,0.08), transparent); }
  .card-red:hover { border-color: rgba(239,68,68,0.3); }
  .card-blue::before { background: linear-gradient(135deg, rgba(59,130,246,0.08), transparent); }
  .card-blue:hover { border-color: rgba(59,130,246,0.3); }
  .card-green::before { background: linear-gradient(135deg, rgba(16,185,129,0.08), transparent); }
  .card-green:hover { border-color: rgba(16,185,129,0.3); }
  .card-amber::before { background: linear-gradient(135deg, rgba(245,158,11,0.08), transparent); }
  .card-amber:hover { border-color: rgba(245,158,11,0.3); }
  .card-sky::before { background: linear-gradient(135deg, rgba(14,165,233,0.08), transparent); }
  .card-sky:hover { border-color: rgba(14,165,233,0.3); }
  .card-purple::before { background: linear-gradient(135deg, rgba(168,85,247,0.08), transparent); }
  .card-purple:hover { border-color: rgba(168,85,247,0.3); }

  .card-header { display: flex; align-items: flex-start; justify-content: space-between; margin-bottom: 18px; }
  .card-icon-wrap {
    width: 52px; height: 52px;
    border-radius: 14px;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    flex-shrink: 0;
  }
  .icon-red { background: rgba(239,68,68,0.12); }
  .icon-blue { background: rgba(59,130,246,0.12); }
  .icon-green { background: rgba(16,185,129,0.12); }
  .icon-amber { background: rgba(245,158,11,0.12); }
  .icon-sky { background: rgba(14,165,233,0.12); }
  .icon-purple { background: rgba(168,85,247,0.12); }

  .card-badge {
    font-size: 10px; font-weight: 700;
    padding: 3px 8px; border-radius: 100px;
    letter-spacing: 0.5px; text-transform: uppercase;
  }
  .badge-live { background: rgba(239,68,68,0.15); color: var(--red); }
  .badge-track { background: rgba(59,130,246,0.15); color: var(--blue); }
  .badge-map { background: rgba(14,165,233,0.15); color: var(--sky); }
  .badge-info { background: rgba(245,158,11,0.15); color: var(--amber); }

  .card-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 20px; font-weight: 700;
    letter-spacing: 0.3px;
    margin-bottom: 6px;
  }
  .card-desc { color: var(--muted); font-size: 13px; line-height: 1.5; }
  .card-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 22px; }
  .card-tag {
    font-size: 11px; color: var(--muted);
    background: rgba(255,255,255,0.05);
    padding: 4px 10px; border-radius: 6px;
    font-weight: 500;
  }
  .card-arrow {
    font-size: 18px; color: var(--muted);
    opacity: 0; transition: all 0.25s;
  }

  /* ─── INNER PAGES ─── */
  .inner-page { min-height: 100vh; padding: 0 0 60px; }
  .inner-header {
    display: flex; align-items: center; gap: 16px;
    padding: 22px 40px;
    border-bottom: 1px solid var(--border);
    background: rgba(15,23,42,0.85);
    backdrop-filter: blur(12px);
    position: sticky; top: 0; z-index: 100;
  }
  .inner-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 20px; font-weight: 700;
    display: flex; align-items: center; gap: 10px;
  }
  .inner-body { max-width: 900px; margin: 0 auto; padding: 48px 40px; }

  /* ─── EMERGENCY REQUEST ─── */
  .form-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 40px;
    backdrop-filter: blur(8px);
  }
  .form-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 24px; font-weight: 700;
    margin-bottom: 6px;
    display: flex; align-items: center; gap: 10px;
  }
  .form-sub { color: var(--muted); font-size: 13px; margin-bottom: 32px; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .form-group { margin-bottom: 20px; }
  .alert-box {
    display: none;
    padding: 14px 18px;
    border-radius: 10px;
    font-size: 14px;
    margin-top: 20px;
    animation: fadeIn 0.3s ease;
  }
  .alert-success { background: rgba(16,185,129,0.12); border: 1px solid rgba(16,185,129,0.3); color: var(--green); }

  /* ─── AMBULANCE TRACKING ─── */
  .map-placeholder {
    background: linear-gradient(135deg, rgba(30,41,59,0.9), rgba(15,23,42,0.9));
    border: 1px solid var(--border);
    border-radius: 16px;
    height: 300px;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 12px;
    color: var(--muted);
    margin-bottom: 28px;
    position: relative; overflow: hidden;
  }
  .map-grid {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(59,130,246,0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(59,130,246,0.06) 1px, transparent 1px);
    background-size: 32px 32px;
  }
  .map-ping {
    position: absolute;
    width: 12px; height: 12px;
    background: var(--red);
    border-radius: 50%;
    box-shadow: 0 0 0 0 rgba(239,68,68,0.4);
    animation: ping 1.5s ease-out infinite;
  }
  @keyframes ping {
    0% { box-shadow: 0 0 0 0 rgba(239,68,68,0.4); }
    100% { box-shadow: 0 0 0 20px rgba(239,68,68,0); }
  }
  .map-label { position: relative; z-index: 1; font-size: 14px; font-weight: 500; }
  .map-sub { position: relative; z-index: 1; font-size: 12px; }

  .ambulance-list { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .ambulance-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 18px;
    display: flex; align-items: center; gap: 14px;
  }
  .amb-icon { font-size: 28px; }
  .amb-id {
    font-family: 'Rajdhani', sans-serif;
    font-size: 16px; font-weight: 700;
  }
  .amb-loc { color: var(--muted); font-size: 12px; }
  .amb-status {
    margin-left: auto;
    font-size: 11px; font-weight: 700; letter-spacing: 0.4px;
    padding: 4px 10px; border-radius: 100px;
  }
  .status-avail { background: rgba(16,185,129,0.12); color: var(--green); }
  .status-busy { background: rgba(239,68,68,0.12); color: var(--red); }
  .status-enroute { background: rgba(245,158,11,0.12); color: var(--amber); }

  /* ─── HOSPITALS ─── */
  .hospital-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .hospital-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 22px;
    transition: all 0.2s;
  }
  .hospital-card:hover { border-color: rgba(59,130,246,0.3); transform: translateY(-2px); }
  .hosp-name {
    font-family: 'Rajdhani', sans-serif;
    font-size: 17px; font-weight: 700; margin-bottom: 6px;
  }
  .hosp-meta { color: var(--muted); font-size: 12px; margin-bottom: 12px; line-height: 1.6; }
  .hosp-tags { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 14px; }
  .hosp-tag {
    font-size: 10px; font-weight: 600;
    padding: 3px 8px; border-radius: 6px;
    background: rgba(59,130,246,0.1); color: var(--sky);
    letter-spacing: 0.3px;
  }
  .call-btn {
    display: flex; align-items: center; gap: 6px;
    background: rgba(16,185,129,0.1);
    border: 1px solid rgba(16,185,129,0.2);
    color: var(--green);
    padding: 8px 14px; border-radius: 8px;
    font-size: 12px; font-weight: 600;
    cursor: pointer; width: fit-content;
    transition: all 0.2s;
  }
  .call-btn:hover { background: rgba(16,185,129,0.2); }

  /* ─── CONTACTS ─── */
  .contacts-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .contact-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 28px;
    display: flex; flex-direction: column;
    align-items: center; text-align: center;
    transition: all 0.25s;
  }
  .contact-icon { font-size: 44px; margin-bottom: 12px; }
  .contact-name {
    font-family: 'Rajdhani', sans-serif;
    font-size: 18px; font-weight: 700; margin-bottom: 4px;
  }
  .contact-num {
    font-family: 'Rajdhani', sans-serif;
    font-size: 36px; font-weight: 700;
    margin: 8px 0 4px;
    background: linear-gradient(90deg, var(--red), #f97316);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .contact-desc { color: var(--muted); font-size: 12px; margin-bottom: 18px; }
  .quick-call {
    display: flex; align-items: center; gap: 8px;
    background: var(--red); color: white;
    border: none; border-radius: 10px;
    padding: 10px 22px; font-size: 13px; font-weight: 600;
    cursor: pointer; font-family: 'DM Sans', sans-serif;
    transition: all 0.2s;
  }
  .quick-call:hover { background: var(--red-dark); transform: translateY(-1px); box-shadow: 0 8px 20px rgba(239,68,68,0.3); }

  /* ─── FIRST AID ─── */
  .aid-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .aid-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 14px;
    overflow: hidden;
    transition: all 0.2s;
  }
  .aid-card:hover { border-color: rgba(239,68,68,0.3); transform: translateY(-2px); }
  .aid-header {
    background: rgba(239,68,68,0.08);
    padding: 16px 20px;
    display: flex; align-items: center; gap: 12px;
    border-bottom: 1px solid var(--border);
  }
  .aid-icon { font-size: 24px; }
  .aid-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 16px; font-weight: 700;
  }
  .aid-body { padding: 18px 20px; }
  .aid-step {
    display: flex; gap: 10px;
    margin-bottom: 10px;
    font-size: 13px;
    color: #cbd5e1;
    line-height: 1.5;
  }
  .step-num {
    width: 20px; height: 20px; min-width: 20px;
    background: rgba(239,68,68,0.15);
    color: var(--red);
    border-radius: 50%;
    font-size: 11px; font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    margin-top: 1px;
  }

  /* ─── MAP PAGE ─── */
  .map-full {
    background: linear-gradient(135deg, rgba(15,23,42,1), rgba(30,41,59,0.98));
    border: 1px solid var(--border);
    border-radius: 16px;
    height: 420px;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 16px; position: relative; overflow: hidden;
    margin-bottom: 28px;
  }
  .map-controls {
    display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 20px;
  }
  .map-ctrl-btn {
    background: var(--card-bg);
    border: 1px solid var(--border);
    color: var(--white);
    padding: 9px 16px;
    border-radius: 8px;
    font-size: 12px; font-weight: 600;
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    display: flex; align-items: center; gap: 6px;
    transition: all 0.2s;
  }
  .map-ctrl-btn:hover { background: rgba(255,255,255,0.08); }
  .map-ctrl-btn.active { background: rgba(59,130,246,0.15); border-color: rgba(59,130,246,0.4); color: var(--sky); }

  /* ─── INFO PAGE (police/fire) ─── */
  .info-hero {
    display: flex; align-items: center; gap: 24px;
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 32px;
    margin-bottom: 24px;
  }
  .info-hero-icon { font-size: 60px; }
  .info-hero-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 28px; font-weight: 700; margin-bottom: 6px;
  }
  .info-hero-desc { color: var(--muted); font-size: 14px; }
  .info-cards { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; }
  .info-stat {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    text-align: center;
  }
  .info-stat-num {
    font-family: 'Rajdhani', sans-serif;
    font-size: 30px; font-weight: 700;
    color: var(--red);
  }
  .info-stat-label { color: var(--muted); font-size: 11px; margin-top: 4px; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 768px) {
    .top-bar { padding: 16px 20px; }
    .home-hero { padding: 40px 20px 36px; }
    .stat-strip { margin: 0 20px 36px; flex-wrap: wrap; }
    .stat-item { min-width: 45%; }
    .cards-section { padding: 0 20px; }
    .cards-grid { grid-template-columns: 1fr 1fr; gap: 12px; }
    .inner-body { padding: 32px 20px; }
    .form-row, .ambulance-list, .hospital-grid, .contacts-grid, .aid-grid, .info-cards { grid-template-columns: 1fr; }
    .inner-header { padding: 16px 20px; }
  }
  @media (max-width: 480px) {
    .cards-grid { grid-template-columns: 1fr; }
    .login-card { margin: 20px; padding: 36px 28px; }
  }
</style>
</head>
<body>

<div class="bg-grid"></div>
<div class="bg-glow bg-glow-1"></div>
<div class="bg-glow bg-glow-2"></div>

<!-- ══════════ LOGIN PAGE ══════════ -->
<div id="page-login" class="page active">
  <div style="min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px">
    <div class="login-card">
      <div class="login-icon">🚨</div>
      <div class="login-title">EMS Login</div>
      <div class="login-subtitle">Emergency Response & Resources Tracking UI</div>
      <div class="form-group">
        <label>Username</label>
        <input type="text" class="form-control" id="login-user" placeholder="Enter your username">
      </div>
      <div class="form-group">
        <label>Password</label>
        <input type="password" class="form-control" id="login-pass" placeholder="Enter your password">
      </div>
      <button class="btn btn-primary" onclick="doLogin()">🔐 &nbsp;Login / Sign Up</button>
      <div class="login-divider">secured access</div>
      <p style="text-align:center;color:var(--muted);font-size:12px">By logging in, you agree to our Emergency Protocol Standards</p>
    </div>
  </div>
</div>

<!-- ══════════ HOME PAGE ══════════ -->
<div id="page-home" class="page">
  <nav class="top-bar">
    <div class="top-bar-brand">
      <div class="top-bar-icon">🚨</div>
      <div class="top-bar-title">Emergency Response & <span>Resources Tracking UI</span></div>
    </div>
    <div class="top-bar-right">
      <div class="user-chip" id="user-chip" style="display:none">
        <div class="user-avatar" id="user-initial">?</div>
        <span id="user-name-display">Guest</span>
      </div>
      <button class="btn btn-ghost" id="btn-logout-top" onclick="logout()" style="display:none;font-size:13px">🚪 Logout</button>
    </div>
  </nav>

  <div class="home-hero">
    <div class="status-badge"><div class="status-dot"></div>All Systems Operational</div>
    <h1>Emergency Response &<br><em>Resources Tracking UI</em></h1>
    <p>Unified command center for real-time emergency coordination, dispatch, and resource management.</p>
  </div>

  <div class="stat-strip">
    <div class="stat-item stat-green">
      <div class="stat-icon">🚑</div>
      <div><div class="stat-num">12</div><div class="stat-label">Available Ambulances</div></div>
    </div>
    <div class="stat-item stat-red">
      <div class="stat-icon">🔥</div>
      <div><div class="stat-num">7</div><div class="stat-label">Fire Trucks Ready</div></div>
    </div>
    <div class="stat-item stat-blue">
      <div class="stat-icon">🚓</div>
      <div><div class="stat-num">24</div><div class="stat-label">Police Vehicles</div></div>
    </div>
    <div class="stat-item stat-amber">
      <div class="stat-icon">⚡</div>
      <div><div class="stat-num">3</div><div class="stat-label">Active Emergencies</div></div>
    </div>
  </div>

  <div class="cards-section">
    <div class="section-label">Quick Access — Feature Modules</div>
    <div class="cards-grid">

      <div class="feature-card card-red" onclick="navigate('page-emergency')">
        <div class="card-header">
          <div class="card-icon-wrap icon-red">🆘</div>
          <span class="card-badge badge-live">● LIVE</span>
        </div>
        <div class="card-title">Emergency Request</div>
        <div class="card-desc">Submit a distress call with incident type, location, and personal details.</div>
        <div class="card-footer"><span class="card-tag">Priority System</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-blue" onclick="navigate('page-ambulance')">
        <div class="card-header">
          <div class="card-icon-wrap icon-blue">🚑</div>
          <span class="card-badge badge-track">GPS</span>
        </div>
        <div class="card-title">Ambulance Tracking</div>
        <div class="card-desc">Monitor real-time ambulance positions, availability and dispatch status.</div>
        <div class="card-footer"><span class="card-tag">Live Updates</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-green" onclick="navigate('page-hospitals')">
        <div class="card-header">
          <div class="card-icon-wrap icon-green">🏥</div>
          <span class="card-badge badge-map">NEARBY</span>
        </div>
        <div class="card-title">Nearby Hospitals</div>
        <div class="card-desc">Find closest hospitals with bed availability, specialties, and contact info.</div>
        <div class="card-footer"><span class="card-tag">24/7 Directory</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-sky" onclick="navigate('page-map')">
        <div class="card-header">
          <div class="card-icon-wrap icon-sky">🗺️</div>
          <span class="card-badge badge-track">LIVE</span>
        </div>
        <div class="card-title">Emergency Map</div>
        <div class="card-desc">View live resource positions and incident zones on an integrated map.</div>
        <div class="card-footer"><span class="card-tag">Resource Map</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-blue" onclick="navigate('page-police')">
        <div class="card-header">
          <div class="card-icon-wrap icon-blue">👮</div>
          <span class="card-badge badge-info">100</span>
        </div>
        <div class="card-title">Police Contact</div>
        <div class="card-desc">Reach law enforcement with quick dial options and precinct directory.</div>
        <div class="card-footer"><span class="card-tag">Law Enforcement</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-amber" onclick="navigate('page-fire')">
        <div class="card-header">
          <div class="card-icon-wrap icon-amber">🚒</div>
          <span class="card-badge badge-info">101</span>
        </div>
        <div class="card-title">Fire Department</div>
        <div class="card-desc">Connect with fire stations for emergency response and hazard reporting.</div>
        <div class="card-footer"><span class="card-tag">Fire & Rescue</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-red" onclick="navigate('page-firstaid')">
        <div class="card-header">
          <div class="card-icon-wrap icon-red">🩹</div>
          <span class="card-badge badge-live">GUIDE</span>
        </div>
        <div class="card-title">First Aid Guide</div>
        <div class="card-desc">Step-by-step emergency protocols for CPR, burns, fractures, and more.</div>
        <div class="card-footer"><span class="card-tag">Offline Ready</span><span class="card-arrow">→</span></div>
      </div>

      <div class="feature-card card-purple" onclick="navigate('page-contacts')">
        <div class="card-header">
          <div class="card-icon-wrap icon-purple">📞</div>
          <span class="card-badge badge-info">HELP</span>
        </div>
        <div class="card-title">Contact & Help Center</div>
        <div class="card-desc">All emergency hotlines — 100, 101, 108, 112 — in one quick-access panel.</div>
        <div class="card-footer"><span class="card-tag">All Numbers</span><span class="card-arrow">→</span></div>
      </div>

    </div>
  </div>
</div>

<!-- ══════════ EMERGENCY REQUEST ══════════ -->
<div id="page-emergency" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">🆘 Emergency Request</div>
    </div>
    <div class="inner-body">
      <div class="form-card">
        <div class="form-title">🆘 Submit Emergency Request</div>
        <div class="form-sub">Fill in all details accurately. Your request will be prioritized and dispatched immediately.</div>
        <div class="form-row">
          <div class="form-group">
            <label>Full Name *</label>
            <input type="text" class="form-control" id="e-name" placeholder="Your full name">
          </div>
          <div class="form-group">
            <label>Phone Number *</label>
            <input type="tel" class="form-control" id="e-phone" placeholder="+91 xxxxxxxxxx">
          </div>
        </div>
        <div class="form-group">
          <label>Location / Address *</label>
          <input type="text" class="form-control" id="e-location" placeholder="Street address, area, city...">
        </div>
        <div class="form-row">
          <div class="form-group">
            <label>Incident Type *</label>
            <select class="form-control" id="e-type">
              <option value="">Select type...</option>
              <option>🏥 Medical Emergency</option>
              <option>🔥 Fire Incident</option>
              <option>🚗 Road Accident</option>
              <option>🌊 Natural Disaster</option>
              <option>⚡ Power / Gas Hazard</option>
              <option>👮 Security Threat</option>
              <option>🧪 Chemical / Industrial</option>
            </select>
          </div>
          <div class="form-group">
            <label>Severity Level *</label>
            <select class="form-control" id="e-severity">
              <option value="">Select level...</option>
              <option>🔴 Critical — Life Threatening</option>
              <option>🟠 High — Urgent Response</option>
              <option>🟡 Medium — Moderate Risk</option>
              <option>🟢 Low — Non-Critical</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label>Additional Details</label>
          <textarea class="form-control" id="e-details" rows="3" placeholder="Describe the situation in detail..."></textarea>
        </div>
        <button class="btn btn-danger" onclick="submitEmergency()" style="width:100%;padding:15px;font-size:15px">🚨 &nbsp;Submit Emergency Request</button>
        <div class="alert-box alert-success" id="e-success">✅ &nbsp;Emergency request submitted! Dispatching nearest units. Stay calm and stay on the line.</div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ AMBULANCE TRACKING ══════════ -->
<div id="page-ambulance" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">🚑 Ambulance Tracking</div>
    </div>
    <div class="inner-body">
      <div class="map-placeholder">
        <div class="map-grid"></div>
        <div class="map-ping" style="top:40%;left:55%"></div>
        <div class="map-ping" style="top:55%;left:30%;animation-delay:0.5s;background:var(--blue)"></div>
        <div class="map-ping" style="top:25%;left:70%;animation-delay:1s;background:var(--green)"></div>
        <div class="map-label">🗺️ Live Map Integration</div>
        <div class="map-sub">Connect Google Maps / Mapbox API for real-time tracking</div>
      </div>
      <div style="margin-bottom:20px">
        <div class="section-label">Fleet Status — 4 Vehicles</div>
      </div>
      <div class="ambulance-list">
        <div class="ambulance-card"><div class="amb-icon">🚑</div><div><div class="amb-id">AMB-001</div><div class="amb-loc">📍 Sector 14, North Zone</div></div><div class="amb-status status-avail">AVAILABLE</div></div>
        <div class="ambulance-card"><div class="amb-icon">🚑</div><div><div class="amb-id">AMB-002</div><div class="amb-loc">📍 City Hospital Rd</div></div><div class="amb-status status-busy">ON CALL</div></div>
        <div class="ambulance-card"><div class="amb-icon">🚑</div><div><div class="amb-id">AMB-003</div><div class="amb-loc">📍 Ring Road, South</div></div><div class="amb-status status-enroute">EN ROUTE</div></div>
        <div class="ambulance-card"><div class="amb-icon">🚑</div><div><div class="amb-id">AMB-004</div><div class="amb-loc">📍 Base Station Alpha</div></div><div class="amb-status status-avail">AVAILABLE</div></div>
        <div class="ambulance-card"><div class="amb-icon">🚑</div><div><div class="amb-id">AMB-005</div><div class="amb-loc">📍 Highway Checkpoint</div></div><div class="amb-status status-enroute">EN ROUTE</div></div>
        <div class="ambulance-card"><div class="amb-icon">🚑</div><div><div class="amb-id">AMB-006</div><div class="amb-loc">📍 East District Hub</div></div><div class="amb-status status-avail">AVAILABLE</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ NEARBY HOSPITALS ══════════ -->
<div id="page-hospitals" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">🏥 Nearby Hospitals</div>
    </div>
    <div class="inner-body">
      <div class="section-label" style="margin-bottom:20px">4 Hospitals Found Near You</div>
      <div class="hospital-grid">
        <div class="hospital-card">
          <div class="hosp-name">🏥 City General Hospital</div>
          <div class="hosp-meta">📍 MG Road, Central District<br>⏱ 2.4 km · ~6 min away<br>🛏 Beds: 38 available</div>
          <div class="hosp-tags"><span class="hosp-tag">Trauma</span><span class="hosp-tag">ICU</span><span class="hosp-tag">Emergency</span><span class="hosp-tag">Surgery</span></div>
          <div class="call-btn">📞 Call: 040-2345-6789</div>
        </div>
        <div class="hospital-card">
          <div class="hosp-name">🏥 St. Mary's Medical Center</div>
          <div class="hosp-meta">📍 Lake View, West Zone<br>⏱ 3.8 km · ~10 min away<br>🛏 Beds: 12 available</div>
          <div class="hosp-tags"><span class="hosp-tag">Cardiology</span><span class="hosp-tag">Pediatric</span><span class="hosp-tag">Burns</span></div>
          <div class="call-btn">📞 Call: 040-8765-4321</div>
        </div>
        <div class="hospital-card">
          <div class="hosp-name">🏥 Apollo Emergency Care</div>
          <div class="hosp-meta">📍 Jubilee Hills, Phase 3<br>⏱ 5.1 km · ~13 min away<br>🛏 Beds: 55 available</div>
          <div class="hosp-tags"><span class="hosp-tag">Neuro</span><span class="hosp-tag">Ortho</span><span class="hosp-tag">ICU</span><span class="hosp-tag">NICU</span></div>
          <div class="call-btn">📞 Call: 1800-XXX-XXXX</div>
        </div>
        <div class="hospital-card">
          <div class="hosp-name">🏥 Govt. District Hospital</div>
          <div class="hosp-meta">📍 Gandhi Nagar, East<br>⏱ 6.2 km · ~16 min away<br>🛏 Beds: 80+ available</div>
          <div class="hosp-tags"><span class="hosp-tag">General</span><span class="hosp-tag">Trauma</span><span class="hosp-tag">Free Care</span></div>
          <div class="call-btn">📞 Call: 104</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ MAP PAGE ══════════ -->
<div id="page-map" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">🗺️ Emergency Resource Map</div>
    </div>
    <div class="inner-body">
      <div class="map-controls">
        <button class="map-ctrl-btn active">🚑 Ambulances</button>
        <button class="map-ctrl-btn" onclick="toggleCtrl(this)">🚒 Fire Trucks</button>
        <button class="map-ctrl-btn" onclick="toggleCtrl(this)">🚓 Police</button>
        <button class="map-ctrl-btn" onclick="toggleCtrl(this)">🏥 Hospitals</button>
        <button class="map-ctrl-btn" onclick="toggleCtrl(this)">⚡ Incidents</button>
      </div>
      <div class="map-full">
        <div class="map-grid"></div>
        <div class="map-ping" style="top:35%;left:45%"></div>
        <div class="map-ping" style="top:60%;left:60%;animation-delay:0.6s;background:var(--blue)"></div>
        <div class="map-ping" style="top:20%;left:30%;animation-delay:1.1s;background:var(--amber)"></div>
        <div class="map-ping" style="top:70%;left:25%;animation-delay:0.3s;background:var(--green)"></div>
        <div style="position:relative;z-index:1;text-align:center">
          <div style="font-size:48px;margin-bottom:12px">🗺️</div>
          <div class="map-label" style="font-size:16px;color:var(--white)">Live Resource Map</div>
          <div class="map-sub" style="margin-top:6px">Integrate Google Maps API · Mapbox · OpenStreetMap</div>
          <div style="margin-top:20px;display:flex;gap:16px;justify-content:center;font-size:12px;color:var(--muted)">
            <span>🔴 Incidents</span><span>🔵 Ambulances</span><span>🟡 Fire</span><span>🟢 Safe Zones</span>
          </div>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px">
        <div class="info-stat"><div class="info-stat-num">3</div><div class="info-stat-label">Active Incidents</div></div>
        <div class="info-stat"><div class="info-stat-num" style="color:var(--blue)">6</div><div class="info-stat-label">Units Deployed</div></div>
        <div class="info-stat"><div class="info-stat-num" style="color:var(--green)">12</div><div class="info-stat-label">Units Available</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ POLICE CONTACT ══════════ -->
<div id="page-police" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">👮 Police Contact</div>
    </div>
    <div class="inner-body">
      <div class="info-hero">
        <div class="info-hero-icon">👮</div>
        <div>
          <div class="info-hero-title">Police Emergency Services</div>
          <div class="info-hero-desc">24/7 law enforcement assistance, crime reporting, and public safety support.</div>
          <button class="quick-call" style="margin-top:14px" onclick="alert('Calling 100...')">📞 Quick Call: 100</button>
        </div>
      </div>
      <div class="info-cards" style="margin-bottom:24px">
        <div class="info-stat"><div class="info-stat-num">24</div><div class="info-stat-label">Active Patrol Units</div></div>
        <div class="info-stat"><div class="info-stat-num" style="color:var(--amber)">3</div><div class="info-stat-label">Incidents In Progress</div></div>
        <div class="info-stat"><div class="info-stat-num" style="color:var(--green)">7</div><div class="info-stat-label">Min Avg. Response</div></div>
      </div>
      <div class="section-label" style="margin-bottom:16px">Station Directory</div>
      <div style="display:grid;gap:12px">
        <div class="ambulance-card"><div class="amb-icon">🏢</div><div><div class="amb-id">Central Police Station</div><div class="amb-loc">📍 MG Road HQ &nbsp;|&nbsp; 📞 040-2345-7890</div></div><button class="quick-call" onclick="alert('Calling...')">Call</button></div>
        <div class="ambulance-card"><div class="amb-icon">🏢</div><div><div class="amb-id">North District Station</div><div class="amb-loc">📍 Sector 12 &nbsp;|&nbsp; 📞 040-2345-1234</div></div><button class="quick-call" onclick="alert('Calling...')">Call</button></div>
        <div class="ambulance-card"><div class="amb-icon">🏢</div><div><div class="amb-id">Traffic Control Unit</div><div class="amb-loc">📍 Ring Road Junction &nbsp;|&nbsp; 📞 103</div></div><button class="quick-call" onclick="alert('Calling...')">Call</button></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ FIRE DEPARTMENT ══════════ -->
<div id="page-fire" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">🚒 Fire Department</div>
    </div>
    <div class="inner-body">
      <div class="info-hero">
        <div class="info-hero-icon">🚒</div>
        <div>
          <div class="info-hero-title">Fire & Rescue Services</div>
          <div class="info-hero-desc">Rapid fire suppression, search and rescue, and hazardous material response.</div>
          <button class="quick-call" style="margin-top:14px" onclick="alert('Calling 101...')">📞 Quick Call: 101</button>
        </div>
      </div>
      <div class="info-cards" style="margin-bottom:24px">
        <div class="info-stat"><div class="info-stat-num">7</div><div class="info-stat-label">Fire Trucks Ready</div></div>
        <div class="info-stat"><div class="info-stat-num" style="color:var(--amber)">1</div><div class="info-stat-label">Active Fires</div></div>
        <div class="info-stat"><div class="info-stat-num" style="color:var(--green)">5</div><div class="info-stat-label">Min Response Time</div></div>
      </div>
      <div class="section-label" style="margin-bottom:16px">Fire Station Directory</div>
      <div style="display:grid;gap:12px">
        <div class="ambulance-card"><div class="amb-icon">🏭</div><div><div class="amb-id">Central Fire Station</div><div class="amb-loc">📍 Industrial Zone &nbsp;|&nbsp; 📞 040-2222-3333</div></div><button class="quick-call" onclick="alert('Calling...')">Call</button></div>
        <div class="ambulance-card"><div class="amb-icon">🏭</div><div><div class="amb-id">West Fire Brigade</div><div class="amb-loc">📍 Lake Area &nbsp;|&nbsp; 📞 040-4444-5555</div></div><button class="quick-call" onclick="alert('Calling...')">Call</button></div>
        <div class="ambulance-card"><div class="amb-icon">🏭</div><div><div class="amb-id">Airport Fire Station</div><div class="amb-loc">📍 Airport Rd &nbsp;|&nbsp; 📞 040-6666-7777</div></div><button class="quick-call" onclick="alert('Calling...')">Call</button></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ FIRST AID GUIDE ══════════ -->
<div id="page-firstaid" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">🩹 First Aid Guide</div>
    </div>
    <div class="inner-body">
      <div class="section-label" style="margin-bottom:20px">Emergency Protocols — Step by Step</div>
      <div class="aid-grid">
        <div class="aid-card">
          <div class="aid-header"><div class="aid-icon">❤️</div><div class="aid-title">CPR (Adult)</div></div>
          <div class="aid-body">
            <div class="aid-step"><div class="step-num">1</div>Check scene safety and responsiveness. Call 108 immediately.</div>
            <div class="aid-step"><div class="step-num">2</div>Place heel of hand on center of chest. 30 compressions, hard and fast.</div>
            <div class="aid-step"><div class="step-num">3</div>Tilt head, lift chin. Give 2 rescue breaths.</div>
            <div class="aid-step"><div class="step-num">4</div>Continue 30:2 ratio until help arrives or AED is ready.</div>
          </div>
        </div>
        <div class="aid-card">
          <div class="aid-header"><div class="aid-icon">🔥</div><div class="aid-title">Burns Treatment</div></div>
          <div class="aid-body">
            <div class="aid-step"><div class="step-num">1</div>Cool burn under cool running water for at least 10 minutes.</div>
            <div class="aid-step"><div class="step-num">2</div>Remove clothing/jewelry around burn (not if stuck).</div>
            <div class="aid-step"><div class="step-num">3</div>Cover loosely with sterile non-fluffy dressing.</div>
            <div class="aid-step"><div class="step-num">4</div>Do NOT use ice, butter, or toothpaste. Seek medical help.</div>
          </div>
        </div>
        <div class="aid-card">
          <div class="aid-header"><div class="aid-icon">🦴</div><div class="aid-title">Fractures / Sprains</div></div>
          <div class="aid-body">
            <div class="aid-step"><div class="step-num">1</div>Immobilize the injured area. Do not straighten the limb.</div>
            <div class="aid-step"><div class="step-num">2</div>Apply ice pack wrapped in cloth for 20 minutes.</div>
            <div class="aid-step"><div class="step-num">3</div>Elevate the limb above heart level if possible.</div>
            <div class="aid-step"><div class="step-num">4</div>Call for help; transport carefully to nearest hospital.</div>
          </div>
        </div>
        <div class="aid-card">
          <div class="aid-header"><div class="aid-icon">🩸</div><div class="aid-title">Severe Bleeding</div></div>
          <div class="aid-body">
            <div class="aid-step"><div class="step-num">1</div>Apply firm, direct pressure with clean cloth or bandage.</div>
            <div class="aid-step"><div class="step-num">2</div>If blood soaks through, add more material on top — do not remove.</div>
            <div class="aid-step"><div class="step-num">3</div>Elevate wound above heart level if possible.</div>
            <div class="aid-step"><div class="step-num">4</div>Apply tourniquet only for limb injuries if bleeding is severe.</div>
          </div>
        </div>
        <div class="aid-card">
          <div class="aid-header"><div class="aid-icon">🫁</div><div class="aid-title">Choking (Adult)</div></div>
          <div class="aid-body">
            <div class="aid-step"><div class="step-num">1</div>Encourage coughing. If ineffective, lean person forward.</div>
            <div class="aid-step"><div class="step-num">2</div>Give up to 5 firm back blows between shoulder blades.</div>
            <div class="aid-step"><div class="step-num">3</div>If not cleared, perform up to 5 abdominal thrusts (Heimlich).</div>
            <div class="aid-step"><div class="step-num">4</div>Alternate back blows and thrusts. Call 108 if unresponsive.</div>
          </div>
        </div>
        <div class="aid-card">
          <div class="aid-header"><div class="aid-icon">⚡</div><div class="aid-title">Electric Shock</div></div>
          <div class="aid-body">
            <div class="aid-step"><div class="step-num">1</div>DO NOT touch the person if still in contact with power source.</div>
            <div class="aid-step"><div class="step-num">2</div>Switch off power at source or use non-conductive object to move.</div>
            <div class="aid-step"><div class="step-num">3</div>Call emergency services immediately. Check for breathing.</div>
            <div class="aid-step"><div class="step-num">4</div>Begin CPR if person is unresponsive and not breathing.</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════ CONTACTS & HELP ══════════ -->
<div id="page-contacts" class="page">
  <div class="inner-page">
    <div class="inner-header">
      <button class="btn btn-ghost" onclick="goHome()">← Back</button>
      <div class="inner-title">📞 Contact & Help Center</div>
    </div>
    <div class="inner-body">
      <div class="section-label" style="margin-bottom:20px">National Emergency Hotlines</div>
      <div class="contacts-grid">
        <div class="contact-card">
          <div class="contact-icon">👮</div>
          <div class="contact-name">Police</div>
          <div class="contact-num">100</div>
          <div class="contact-desc">Law enforcement, crime reporting,<br>and public safety emergencies</div>
          <button class="quick-call" onclick="alert('Calling Police: 100')">📞 Quick Call 100</button>
        </div>
        <div class="contact-card">
          <div class="contact-icon">🚑</div>
          <div class="contact-name">Ambulance</div>
          <div class="contact-num">108</div>
          <div class="contact-desc">Medical emergencies, critical care<br>transport and paramedic dispatch</div>
          <button class="quick-call" onclick="alert('Calling Ambulance: 108')">📞 Quick Call 108</button>
        </div>
        <div class="contact-card">
          <div class="contact-icon">🚒</div>
          <div class="contact-name">Fire Brigade</div>
          <div class="contact-num">101</div>
          <div class="contact-desc">Fire emergencies, rescue operations<br>and hazardous material incidents</div>
          <button class="quick-call" onclick="alert('Calling Fire: 101')">📞 Quick Call 101</button>
        </div>
        <div class="contact-card">
          <div class="contact-icon">🆘</div>
          <div class="contact-name">National Emergency</div>
          <div class="contact-num">112</div>
          <div class="contact-desc">Single unified emergency number<br>for all services nationwide</div>
          <button class="quick-call" onclick="alert('Calling Emergency: 112')">📞 Quick Call 112</button>
        </div>
      </div>
      <div style="margin-top:32px;background:var(--card-bg);border:1px solid var(--border);border-radius:14px;padding:24px">
        <div class="section-label" style="margin-bottom:16px">Additional Helplines</div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
          <div style="display:flex;justify-content:space-between;padding:12px 16px;background:rgba(255,255,255,0.03);border-radius:8px;font-size:13px"><span>🏥 Health Helpline</span><span style="font-weight:700;color:var(--sky)">104</span></div>
          <div style="display:flex;justify-content:space-between;padding:12px 16px;background:rgba(255,255,255,0.03);border-radius:8px;font-size:13px"><span>👩 Women Helpline</span><span style="font-weight:700;color:var(--sky)">1091</span></div>
          <div style="display:flex;justify-content:space-between;padding:12px 16px;background:rgba(255,255,255,0.03);border-radius:8px;font-size:13px"><span>🧒 Child Helpline</span><span style="font-weight:700;color:var(--sky)">1098</span></div>
          <div style="display:flex;justify-content:space-between;padding:12px 16px;background:rgba(255,255,255,0.03);border-radius:8px;font-size:13px"><span>🦺 Disaster Mgmt</span><span style="font-weight:700;color:var(--sky)">1078</span></div>
          <div style="display:flex;justify-content:space-between;padding:12px 16px;background:rgba(255,255,255,0.03);border-radius:8px;font-size:13px"><span>🚃 Railway Helpline</span><span style="font-weight:700;color:var(--sky)">139</span></div>
          <div style="display:flex;justify-content:space-between;padding:12px 16px;background:rgba(255,255,255,0.03);border-radius:8px;font-size:13px"><span>🛣 Road Accidents</span><span style="font-weight:700;color:var(--sky)">1033</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
  // ─── NAVIGATION ───
  function navigate(pageId) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active','fade-in'));
    const page = document.getElementById(pageId);
    page.classList.add('active', 'fade-in');
    window.scrollTo(0, 0);
  }

  function goHome() { navigate('page-home'); }

  function logout() {
    document.getElementById('login-user').value = '';
    document.getElementById('login-pass').value = '';
    document.getElementById('user-name-display').textContent = 'Guest';
    document.getElementById('user-initial').textContent = '?';
    document.getElementById('user-chip').style.display = 'none';
    document.getElementById('btn-logout-top').style.display = 'none';
    navigate('page-login');
  }

  // ─── LOGIN ───
  function doLogin() {
    const user = document.getElementById('login-user').value.trim();
    const pass = document.getElementById('login-pass').value.trim();
    if (!user || !pass) {
      shake(document.querySelector('.login-card'));
      return;
    }
    document.getElementById('user-name-display').textContent = user;
    document.getElementById('user-initial').textContent = user.charAt(0).toUpperCase();
    document.getElementById('user-chip').style.display = 'flex';
    document.getElementById('btn-logout-top').style.display = 'inline-flex';
    navigate('page-home');
  }

  function shake(el) {
    el.style.animation = 'shake 0.4s ease';
    setTimeout(() => el.style.animation = '', 400);
  }

  // ─── EMERGENCY SUBMIT ───
  function submitEmergency() {
    const name = document.getElementById('e-name').value.trim();
    const phone = document.getElementById('e-phone').value.trim();
    const loc = document.getElementById('e-location').value.trim();
    const type = document.getElementById('e-type').value;
    if (!name || !phone || !loc || !type) {
      alert('Please fill in all required fields.');
      return;
    }
    const success = document.getElementById('e-success');
    success.style.display = 'flex';
    success.style.alignItems = 'center';
    success.style.gap = '10px';
    ['e-name','e-phone','e-location','e-type','e-severity','e-details']
      .forEach(id => document.getElementById(id).value = '');
    setTimeout(() => success.style.display = 'none', 6000);
  }

  // ─── MAP CONTROLS ───
  function toggleCtrl(btn) {
    btn.classList.toggle('active');
  }

  // ─── KEYBOARD ENTER FOR LOGIN ───
  document.addEventListener('keydown', e => {
    if (e.key === 'Enter' && document.getElementById('page-login').classList.contains('active')) {
      doLogin();
    }
  });

  // ─── SHAKE ANIMATION ───
  const shakeStyle = document.createElement('style');
  shakeStyle.textContent = `@keyframes shake {
    0%,100%{transform:translateX(0)}20%{transform:translateX(-8px)}40%{transform:translateX(8px)}60%{transform:translateX(-5px)}80%{transform:translateX(5px)}
  }`;
  document.head.appendChild(shakeStyle);
</script>
</body>
</html>
