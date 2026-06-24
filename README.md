# Bio_lab
:root {
  --bg: #0f172a;
  --panel: #111827;
  --panel-soft: #1f2937;
  --text: #e5eefc;
  --muted: #cbd5e1;
  --accent: #38bdf8;
  --accent-strong: #0ea5e9;
  --success: #34d399;
  --warning: #f59e0b;
  --danger: #f87171;
  --info: #93c5fd;
  --shadow: 0 20px 50px rgba(15, 23, 42, 0.3);
  --border: rgba(148, 163, 184, 0.2);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Inter, "Segoe UI", Arial, sans-serif;
  background:
    radial-gradient(circle at top left, rgba(56, 189, 248, 0.18), transparent 22%),
    linear-gradient(180deg, #08101f 0%, #111827 100%);
  color: var(--text);
}

body a {
  color: inherit;
  text-decoration: none;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background: rgba(15, 23, 42, 0.93);
  position: sticky;
  top: 0;
  border-bottom: 1px solid var(--border);
  backdrop-filter: blur(12px);
}

.navbar h1 {
  margin: 0;
  font-size: 1.2rem;
}

.brand-group {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.brand-title {
  margin: 0;
  font-size: 1.2rem;
}

.brand-subtitle {
  margin: 0.2rem 0 0;
  color: var(--muted);
  font-size: 0.9rem;
}

.brand-logo {
  display: block;
  object-fit: contain;
  border-radius: 999px;
  background: linear-gradient(135deg, rgba(14, 165, 233, 0.24), rgba(52, 211, 153, 0.18));
  padding: 0.18rem;
}

.brand-logo-navbar {
  width: 2.8rem;
  height: 2.8rem;
}

.brand-logo-bill {
  width: 3.3rem;
  height: 3.3rem;
}

.brand-logo-reports {
  width: 3rem;
  height: 3rem;
}

.brand-logo-dashboard {
  width: 3.4rem;
  height: 3.4rem;
}

.hero-branding {
  display: flex;
  align-items: center;
  gap: 0.95rem;
  margin-bottom: 1.1rem;
}

.hero-branding h2 {
  margin: 0 0 0.35rem;
}

.hero-branding p {
  margin: 0;
}

.nav-links {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.nav-links a {
  padding: 0.65rem 0.9rem;
  border-radius: 999px;
  background: rgba(56, 189, 248, 0.12);
  font-weight: 700;
  transition: transform 150ms ease, background 150ms ease;
}

.nav-links a:hover,
.nav-links a.active {
  background: linear-gradient(135deg, var(--accent), var(--accent-strong));
  color: #082032;
  transform: translateY(-1px);
}

.container {
  width: min(1120px, calc(100% - 2rem));
  margin: 1.5rem auto 3rem;
}

.hero {
  background: linear-gradient(135deg, rgba(14, 165, 233, 0.2), rgba(52, 211, 153, 0.18));
  border: 1px solid rgba(56, 189, 248, 0.3);
  border-radius: 24px;
  padding: 1.5rem;
  box-shadow: var(--shadow);
}

.hero h2 {
  margin-top: 0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}

.stat-card {
  background: rgba(15, 23, 42, 0.88);
  border-radius: 18px;
  padding: 1rem;
  border: 1px solid var(--border);
}

.stat-card span {
  display: block;
  color: var(--muted);
  font-size: 0.9rem;
}

.stat-card strong {
  font-size: 1.8rem;
}

.stat-card.compact strong {
  font-size: 1.4rem;
}

.page-hero {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 1rem;
  margin-bottom: 1rem;
}

.page-hero h2 {
  margin: 0.1rem 0 0.6rem;
  font-size: 1.8rem;
}

.hero-copy {
  margin: 0;
  color: var(--muted);
  max-width: 680px;
  line-height: 1.55;
}

.eyebrow {
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.8rem;
  color: var(--info);
  font-weight: 800;
}

.hero-actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.primary-btn,
.secondary-btn {
  border-radius: 999px;
  padding: 0.8rem 1rem;
  font-weight: 800;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.primary-btn {
  background: linear-gradient(135deg, var(--accent), var(--accent-strong));
  color: #082032;
}

.secondary-btn {
  background: rgba(15, 23, 42, 0.9);
  border: 1px solid var(--border);
}

.stats-strip {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: 0.85rem;
  margin-bottom: 1.3rem;
}

.grid {
  display: grid;
  grid-template-columns: 1.1fr 1fr;
  gap: 1rem;
  margin-top: 0;
}

.panel {
  background: rgba(17, 24, 39, 0.92);
  border-radius: 20px;
  padding: 1.2rem;
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
}

.panel-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
}

.panel-head h3 {
  margin: 0.2rem 0 0;
}

.mini-badge {
  padding: 0.3rem 0.7rem;
  border-radius: 999px;
  background: rgba(56, 189, 248, 0.12);
  color: var(--info);
  font-size: 0.82rem;
  font-weight: 700;
  white-space: nowrap;
}

.table-wrap {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.95rem;
}

th, td {
  text-align: left;
  padding: 0.8rem 0.65rem;
  border-bottom: 1px solid rgba(148, 163, 184, 0.14);
}

th {
  color: var(--muted);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

form {
  display: grid;
  gap: 0.9rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 0.85rem;
}

label {
  display: block;
  font-size: 0.9rem;
  margin-bottom: 0.35rem;
  color: var(--muted);
}

input,
select,
textarea {
  width: 100%;
  border: 1px solid rgba(148, 163, 184, 0.26);
  border-radius: 12px;
  padding: 0.8rem 0.9rem;
  background: rgba(15, 23, 42, 0.92);
  color: var(--text);
  font-size: 0.95rem;
}

input:focus,
select:focus,
textarea:focus {
  outline: 2px solid rgba(56, 189, 248, 0.34);
  border-color: rgba(56, 189, 248, 0.45);
}

textarea {
  min-height: 110px;
  resize: vertical;
}

button {
  border: 0;
  border-radius: 999px;
  padding: 0.85rem 1.1rem;
  background: linear-gradient(135deg, var(--accent), var(--accent-strong));
  color: #082032;
  font-weight: 800;
  cursor: pointer;
  transition: transform 150ms ease, opacity 150ms ease;
}

button:hover {
  transform: translateY(-1px);
  opacity: 0.98;
}

button.secondary-btn {
  background: rgba(15, 23, 42, 0.9);
  color: var(--text);
  border: 1px solid var(--border);
}

.action-row {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.full-width {
  grid-column: 1 / -1;
}

.helper-text {
  display: block;
  margin-top: 0.4rem;
  color: var(--muted);
  font-size: 0.84rem;
}

.bill-card {
  background: linear-gradient(180deg, #f8fbff 0%, #eef6ff 100%);
  color: #0f172a;
  border-radius: 24px;
  padding: 1.4rem;
  border: 1px solid rgba(14, 165, 233, 0.2);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.8);
}

.bill-header {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  align-items: start;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(15, 23, 42, 0.08);
}

.bill-branding {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.bill-branding h3 {
  margin: 0.2rem 0 0;
  font-size: 1.35rem;
}

.bill-meta-right {
  text-align: right;
}

.bill-meta-right p,
.bill-meta-grid span {
  margin: 0;
  color: #475569;
  font-size: 0.85rem;
}

.bill-meta-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
  margin: 1rem 0;
}

.bill-meta-grid strong {
  display: block;
  margin-top: 0.3rem;
  font-size: 1rem;
}

.bill-table {
  border: 1px solid rgba(15, 23, 42, 0.08);
  border-radius: 18px;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.9);
}

.bill-row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.9rem 1rem;
  border-top: 1px solid rgba(15, 23, 42, 0.08);
}

.bill-row-head {
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  background: rgba(14, 165, 233, 0.08);
  border-top: 0;
}

.bill-lines .bill-row:nth-child(even) {
  background: rgba(15, 23, 42, 0.02);
}

.bill-total-row {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid rgba(15, 23, 42, 0.08);
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 1.15rem;
}

.bill-note {
  margin: 1rem 0 0;
  color: #475569;
  font-size: 0.95rem;
}

.admin-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1rem;
}

.admin-landing-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 0.6rem;
}

.landing-card {
  display: flex;
  gap: 0.9rem;
  align-items: center;
  padding: 0.9rem;
  border-radius: 14px;
  background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
  border: 1px solid rgba(148,163,184,0.06);
  text-decoration: none;
  color: var(--text);
  transition: transform 120ms ease, box-shadow 120ms ease;
}

.landing-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 30px rgba(2,6,23,0.4);
}

.landing-icon {
  width: 56px;
  height: 56px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.4rem;
  background: rgba(14,165,233,0.12);
}

.stat-card.alert {
  border-color: rgba(248, 113, 113, 0.2);
  background: rgba(248, 113, 113, 0.08);
}

.stat-card.alert strong {
  color: var(--danger);
}

.stat-card.warning {
  border-color: rgba(245, 158, 11, 0.2);
  background: rgba(245, 158, 11, 0.08);
}

.stat-card.warning strong {
  color: var(--warning);
}

.wide-grid {
  grid-template-columns: 1.5fr 1fr;
}

.activity-feed-panel {
  grid-column: 1 / -1;
}

.activity-feed {
  max-height: 400px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.activity-item {
  display: flex;
  gap: 0.8rem;
  padding: 0.75rem 0.9rem;
  border-left: 3px solid rgba(148, 163, 184, 0.3);
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.4);
  transition: all 150ms ease;
  animation: slideIn 300ms ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-10px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.activity-item.activity-success {
  border-left-color: var(--success);
  background: rgba(52, 211, 153, 0.08);
}

.activity-item.activity-warning {
  border-left-color: var(--warning);
  background: rgba(245, 158, 11, 0.08);
}

.activity-item.activity-error {
  border-left-color: var(--danger);
  background: rgba(248, 113, 113, 0.08);
}

.activity-item.activity-info {
  border-left-color: var(--info);
  background: rgba(147, 197, 253, 0.08);
}

.activity-icon {
  min-width: 24px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.9rem;
  color: #fff;
}

.activity-item.activity-success .activity-icon {
  background: var(--success);
}

.activity-item.activity-warning .activity-icon {
  background: var(--warning);
}

.activity-item.activity-error .activity-icon {
  background: var(--danger);
}

.activity-item.activity-info .activity-icon {
  background: var(--info);
}

.activity-content {
  flex: 1;
  min-width: 0;
}

.activity-title {
  font-weight: 700;
  font-size: 0.9rem;
  margin-bottom: 0.2rem;
  color: var(--text);
}

.activity-details {
  font-size: 0.82rem;
  color: var(--muted);
  line-height: 1.3;
  word-break: break-word;
}

.activity-time {
  font-size: 0.75rem;
  color: rgba(148, 163, 184, 0.6);
  margin-top: 0.25rem;
}

@media (max-width: 900px) {
  .wide-grid {
    grid-template-columns: 1fr;
  }

  .activity-feed-panel {
    grid-column: 1;
  }
}

/* Modal and toast styles */
.modal {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 1200;
}

.modal-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(2,6,23,0.6);
  backdrop-filter: blur(4px);
}

.modal-content {
  position: relative;
  max-width: 520px;
  margin: 6.5rem auto;
  background: var(--panel);
  border-radius: 12px;
  padding: 1.2rem 1.4rem;
  border: 1px solid var(--border);
  box-shadow: 0 18px 60px rgba(2,6,23,0.6);
  z-index: 1201;
}

.toast {
  position: fixed;
  right: 1.1rem;
  top: 1.2rem;
  background: rgba(255,255,255,0.06);
  color: var(--text);
  border-radius: 10px;
  padding: 0.7rem 1rem;
  border: 1px solid rgba(148,163,184,0.06);
  box-shadow: 0 10px 30px rgba(2,6,23,0.45);
  opacity: 0;
  transform: translateY(-12px);
  transition: opacity 220ms ease, transform 220ms ease;
  z-index: 1400;
}

.toast.visible {
  opacity: 1;
  transform: translateY(0);
}

.ai-widget {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  z-index: 1600;
  font-family: inherit;
}

.ai-floating-btn {
  background: linear-gradient(135deg, #38bdf8, #0ea5e9);
  color: #fff;
  border: none;
  border-radius: 999px;
  padding: 0.9rem 1.2rem;
  cursor: pointer;
  box-shadow: 0 18px 45px rgba(14, 165, 233, 0.28);
  font-weight: 700;
  letter-spacing: 0.01em;
}

.ai-panel {
  position: absolute;
  right: 0;
  bottom: 3.5rem;
  width: min(380px, calc(100vw - 2rem));
  max-height: 520px;
  background: rgba(7, 15, 30, 0.94);
  border: 1px solid rgba(148, 163, 184, 0.15);
  border-radius: 24px;
  box-shadow: 0 30px 100px rgba(2, 6, 23, 0.55);
  overflow: hidden;
  transform: translateY(14px);
  opacity: 0;
  pointer-events: none;
  transition: opacity 220ms ease, transform 220ms ease;
}

.ai-widget.ai-open .ai-panel {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
}

.ai-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.1rem 1rem 0.8rem;
  border-bottom: 1px solid rgba(148, 163, 184, 0.12);
}

.ai-header .eyebrow {
  margin: 0;
  color: var(--muted);
  font-size: 0.8rem;
  text-transform: uppercase;
}

.ai-header h3 {
  margin: 0.35rem 0 0;
  font-size: 1rem;
}

#ai-close-btn {
  background: transparent;
  border: none;
  color: #fff;
  font-size: 1.4rem;
  cursor: pointer;
  line-height: 1;
}

.ai-body {
  display: grid;
  gap: 0.8rem;
  padding: 1rem;
}

.ai-scope {
  color: var(--muted);
  font-size: 0.9rem;
}

.ai-actions {
  display: grid;
  gap: 0.55rem;
}

.ai-action-btn {
  background: rgba(56, 189, 248, 0.12);
  color: #9dd7ff;
  border: 1px solid rgba(56, 189, 248, 0.18);
  border-radius: 999px;
  padding: 0.6rem 0.9rem;
  font-size: 0.88rem;
  cursor: pointer;
  transition: background 180ms ease, transform 180ms ease;
  text-align: left;
}

.ai-action-btn:hover {
  background: rgba(56, 189, 248, 0.18);
  transform: translateY(-1px);
}

.ai-prompt {
  width: 100%;
  min-height: 85px;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(148, 163, 184, 0.18);
  border-radius: 16px;
  color: #e2e8f0;
  padding: 0.85rem 1rem;
  resize: vertical;
}

#ai-send-btn {
  background: linear-gradient(135deg, #38bdf8, #06b6d4);
  color: #fff;
  border: none;
  border-radius: 16px;
  padding: 0.8rem 1rem;
  cursor: pointer;
  font-weight: 700;
}

.ai-response {
  background: rgba(15, 23, 42, 0.7);
  border: 1px solid rgba(148, 163, 184, 0.16);
  border-radius: 18px;
  padding: 0.95rem 1rem;
  min-height: 80px;
  color: #cbd5e1;
  line-height: 1.55;
  white-space: pre-line;
}

.ai-response strong {
  color: #fff;
}

.toast.success {
  background: linear-gradient(135deg, rgba(52,211,153,0.12), rgba(16,185,129,0.08));
  border: 1px solid rgba(52,211,153,0.12);
  color: #ecfdf5;
}

.toast.error {
  background: linear-gradient(135deg, rgba(248,113,113,0.12), rgba(239,68,68,0.06));
  border: 1px solid rgba(248,113,113,0.12);
  color: #fff1f2;
}

.admin-card {
  background: rgba(15, 23, 42, 0.7);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 1rem;
}

.admin-card h3 {
  margin-top: 0;
  margin-bottom: 0.8rem;
}

.admin-record-stack {
  display: grid;
  gap: 1rem;
}

.admin-record-card {
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 1rem;
  background: rgba(15, 23, 42, 0.72);
}

.admin-record-header {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  align-items: start;
  margin-bottom: 0.8rem;
}

.admin-record-header h4 {
  margin: 0.2rem 0 0;
}

.admin-search-row {
  display: grid;
  gap: 0.35rem;
  margin-bottom: 1rem;
}

.admin-search-row label {
  font-size: 0.88rem;
  color: var(--muted);
}

.admin-edit-details {
  margin: 0.9rem 0 0.75rem;
}

.admin-edit-details summary {
  cursor: pointer;
  font-weight: 700;
  color: var(--accent);
  margin-bottom: 0.75rem;
}

.inline-form {
  display: inline-block;
}

.danger-btn {
  background: linear-gradient(135deg, #f87171, #ef4444);
  color: #fff;
}

.report-branding {
  display: flex;
  align-items: center;
  gap: 0.9rem;
}

.report-branding h2 {
  margin: 0.1rem 0 0.6rem;
}

.bill-empty {
  padding: 1rem;
  color: #475569;
  text-align: center;
}

.badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  padding: 0.3rem 0.75rem;
  font-size: 0.82rem;
  font-weight: 800;
}

.badge.received,
.badge.in-stock {
  background: rgba(52, 211, 153, 0.16);
  color: var(--success);
}

.badge.processing,
.badge.awaiting-review,
.badge.urgent,
.badge.stat,
.badge.low-stock {
  background: rgba(245, 158, 11, 0.16);
  color: var(--warning);
}

.badge.verified,
.badge.routine {
  background: rgba(56, 189, 248, 0.18);
  color: var(--info);
}

.badge.pending,
.badge.rejected,
.badge.out-of-stock {
  background: rgba(248, 113, 113, 0.16);
  color: var(--danger);
}

@media (max-width: 900px) {
  .grid {
    grid-template-columns: 1fr;
  }

  .page-hero {
    flex-direction: column;
    align-items: start;
  }

  .hero-actions {
    justify-content: flex-start;
  }
}

@media print {
  body {
    background: #fff;
    color: #111827;
  }

  .navbar,
  .page-hero,
  .hero-actions,
  .action-row,
  .panel:not(.bill-summary-panel) {
    display: none !important;
  }

  .container {
    width: 100%;
    margin: 0;
    padding: 0;
  }

  .bill-summary-panel {
    display: block !important;
    padding: 0;
    border: 0;
    box-shadow: none;
    background: #fff;
  }

  .bill-card {
    background: #fff;
    color: #111827;
    border: 1px solid #cbd5e1;
    box-shadow: none;
  }

  .bill-row-head {
    background: #e2e8f0;
  }
}
