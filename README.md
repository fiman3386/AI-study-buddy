:root {
  --bg: #f4f6fb;
  --surface: #ffffff;
  --surface-soft: #f8fafc;
  --border: #e2e8f0;
  --text: #0f172a;
  --text-muted: #64748b;
  --primary: #4f46e5;
  --primary-hover: #4338ca;
  --primary-soft: #eef2ff;
  --accent: #0ea5e9;
  --accent-hover: #0284c7;
  --success: #16a34a;
  --success-soft: #dcfce7;
  --danger: #dc2626;
  --danger-soft: #fee2e2;
  --warning-soft: #fef3c7;
  --radius: 14px;
  --shadow: 0 4px 20px rgba(15, 23, 42, 0.06);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.55;
  height: 100vh;
  overflow: hidden;
}

.hidden {
  display: none !important;
}

/* Layout */
.app-shell {
  display: flex;
  height: 100vh;
  width: 100%;
}

/* Sidebar */
.sidebar {
  width: 330px;
  flex-shrink: 0;
  background: var(--surface);
  border-right: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 18px;
  overflow-y: auto;
  z-index: 30;
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
}

.brand-icon {
  font-size: 1.65rem;
  background: var(--primary-soft);
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  border-radius: 12px;
}

.brand h1 {
  font-size: 1.05rem;
  font-weight: 700;
}

.brand p {
  font-size: 0.78rem;
  color: var(--text-muted);
}

.sidebar-card {
  background: var(--surface-soft);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 13px;
}

.sidebar-card h2 {
  font-size: 0.88rem;
  font-weight: 700;
  margin-bottom: 8px;
}

.card-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.card-title-row h2 {
  margin-bottom: 0;
}

.small-link {
  font-size: 0.76rem;
  color: var(--primary);
  text-decoration: none;
  font-weight: 600;
}

.small-link:hover {
  text-decoration: underline;
}

.field-label {
  display: block;
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--text-muted);
  margin: 8px 0 4px;
}

input[type="text"],
input[type="password"],
select,
textarea {
  width: 100%;
  padding: 9px 11px;
  border: 1px solid var(--border);
  border-radius: 10px;
  font-size: 0.88rem;
  font-family: inherit;
  background: var(--surface);
  color: var(--text);
  transition: border-color 0.15s, box-shadow 0.15s;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.12);
}

.api-key-row {
  display: flex;
  gap: 6px;
}

.helper-text {
  font-size: 0.72rem;
  color: var(--text-muted);
  margin-top: 6px;
}

/* Drop Zone */
.drop-zone {
  border: 2px dashed #cbd5e1;
  border-radius: 12px;
  padding: 16px 12px;
  text-align: center;
  background: var(--surface);
  cursor: pointer;
  transition: border-color 0.2s, background 0.2s;
}

.drop-zone:hover,
.drop-zone.drag-over {
  border-color: var(--primary);
  background: var(--primary-soft);
}

.drop-icon {
  font-size: 1.5rem;
}

.drop-title {
  font-size: 0.84rem;
  font-weight: 600;
  margin-top: 4px;
}

.drop-subtitle {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.upload-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-top: 10px;
}

/* Sources List */
.sources-card {
  flex: 1;
  min-height: 110px;
  display: flex;
  flex-direction: column;
}

.sources-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
  overflow-y: auto;
  max-height: 220px;
}

.empty-sources {
  font-size: 0.8rem;
  color: var(--text-muted);
  text-align: center;
  padding: 14px 6px;
}

.source-item {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 8px 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.source-meta {
  min-width: 0;
}

.source-name {
  font-size: 0.82rem;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.source-details {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.source-delete {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 4px 6px;
  border-radius: 6px;
  font-size: 0.85rem;
}

.source-delete:hover {
  background: var(--danger-soft);
  color: var(--danger);
}

.sidebar-actions {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

/* Buttons */
.btn {
  border: none;
  border-radius: 10px;
  padding: 9px 14px;
  font-size: 0.86rem;
  font-weight: 600;
  font-family: inherit;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: background 0.15s, transform 0.08s, opacity 0.15s;
}

.btn:active {
  transform: scale(0.98);
}

.btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.btn-primary {
  background: var(--primary);
  color: #fff;
}

.btn-primary:hover:not(:disabled) {
  background: var(--primary-hover);
}

.btn-accent {
  background: var(--accent);
  color: #fff;
}

.btn-accent:hover:not(:disabled) {
  background: var(--accent-hover);
}

.btn-secondary {
  background: var(--surface);
  border: 1px solid var(--border);
  color: var(--text);
}

.btn-secondary:hover:not(:disabled) {
  background: #f1f5f9;
}

.btn-ghost {
  background: transparent;
  border: 1px solid var(--border);
  color: var(--text-muted);
}

.btn-ghost:hover:not(:disabled) {
  background: var(--surface);
  color: var(--text);
}

.full-width {
  width: 100%;
}

.icon-btn {
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  border-radius: 10px;
  width: 38px;
  height: 38px;
  flex-shrink: 0;
  cursor: pointer;
  display: grid;
  place-items: center;
  font-size: 1rem;
}

.icon-btn:hover {
  background: #f1f5f9;
}

.text-danger-btn {
  background: none;
  border: none;
  color: var(--danger);
  font-size: 0.75rem;
  font-weight: 600;
  cursor: pointer;
}

/* Main Content */
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  height: 100vh;
}

.topbar {
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  padding: 10px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.topbar-left {
  display: flex;
  align-items: center;
  gap: 10px;
  overflow-x: auto;
}

.tabs {
  display: flex;
  gap: 6px;
}

.tab-btn {
  border: none;
  background: transparent;
  padding: 8px 13px;
  border-radius: 10px;
  font-size: 0.87rem;
  font-weight: 600;
  color: var(--text-muted);
  cursor: pointer;
  white-space: nowrap;
  font-family: inherit;
}

.tab-btn:hover {
  background: var(--surface-soft);
  color: var(--text);
}

.tab-btn.active {
  background: var(--primary-soft);
  color: var(--primary);
}

.toggle-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  background: var(--surface-soft);
  border: 1px solid var(--border);
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  user-select: none;
}

.toggle-pill input {
  accent-color: var(--primary);
}

.status-banner {
  padding: 9px 20px;
  font-size: 0.84rem;
  font-weight: 500;
  border-bottom: 1px solid var(--border);
  background: var(--primary-soft);
  color: var(--primary);
}

.status-banner.error {
  background: var(--danger-soft);
  color: var(--danger);
}

.status-banner.success {
  background: var(--success-soft);
  color: var(--success);
}

/* Tab Panels */
.tab-panel {
  display: none;
  flex: 1;
  flex-direction: column;
  min-height: 0;
}

.tab-panel.active {
  display: flex;
}

/* Chat Window */
.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 22px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.welcome-card {
  max-width: 720px;
  margin: auto;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 26px;
  box-shadow: var(--shadow);
}

.welcome-card h2 {
  font-size: 1.25rem;
  margin-bottom: 8px;
}

.welcome-card p {
  color: var(--text-muted);
  font-size: 0.94rem;
}

.welcome-steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
  gap: 10px;
  margin: 18px 0;
}

.step-pill {
  background: var(--surface-soft);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 10px 12px;
  font-size: 0.82rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 8px;
}

.step-pill span {
  background: var(--primary);
  color: #fff;
  width: 22px;
  height: 22px;
  border-radius: 999px;
  display: grid;
  place-items: center;
  font-size: 0.75rem;
  flex-shrink: 0;
}

.starter-label {
  font-size: 0.8rem !important;
  font-weight: 600;
  margin-bottom: 8px;
}

.chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.prompt-chip {
  background: var(--primary-soft);
  color: var(--primary);
  border: 1px solid #c7d2fe;
  border-radius: 999px;
  padding: 6px 12px;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  font-family: inherit;
}

.prompt-chip:hover {
  background: #e0e7ff;
}

.message {
  display: flex;
  flex-direction: column;
  max-width: 820px;
  width: 100%;
  margin: 0 auto;
}

.message.user {
  align-items: flex-end;
}

.message.ai {
  align-items: flex-start;
}

.bubble {
  padding: 13px 16px;
  border-radius: 16px;
  font-size: 0.93rem;
  max-width: 85%;
  box-shadow: 0 1px 4px rgba(15, 23, 42, 0.04);
}

.message.user .bubble {
  background: var(--primary);
  color: #fff;
  border-bottom-right-radius: 4px;
}

.message.ai .bubble {
  background: var(--surface);
  border: 1px solid var(--border);
  border-bottom-left-radius: 4px;
}

.bubble h3,
.bubble h4 {
  margin: 8px 0 4px;
  font-size: 0.98rem;
}

.bubble ul {
  margin: 6px 0 6px 20px;
}

.bubble p + p {
  margin-top: 8px;
}

.bubble code {
  background: #f1f5f9;
  padding: 1px 5px;
  border-radius: 5px;
  font-size: 0.85em;
}

/* Sources Accordion under AI Message */
.sources-accordion {
  margin-top: 8px;
  max-width: 85%;
  background: var(--surface-soft);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 6px 10px;
  font-size: 0.78rem;
}

.sources-accordion summary {
  cursor: pointer;
  font-weight: 600;
  color: var(--text-muted);
}

.retrieved-snippet {
  margin-top: 8px;
  padding-top: 8px;
  border-top: 1px solid var(--border);
}

.retrieved-snippet-header {
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 2px;
}

.retrieved-snippet-text {
  color: var(--text-muted);
  white-space: pre-wrap;
}

/* Chat Input */
.chat-input-bar {
  background: var(--surface);
  border-top: 1px solid var(--border);
  padding: 12px 20px;
  display: flex;
  gap: 10px;
  align-items: center;
}

.chat-input-bar input {
  flex: 1;
  padding: 11px 14px;
}

/* Summary & Quiz Panels */
.panel-header {
  padding: 18px 24px;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.panel-header h2 {
  font-size: 1.1rem;
}

.panel-header p {
  font-size: 0.84rem;
  color: var(--text-muted);
}

.panel-header-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.panel-body {
  flex: 1;
  overflow-y: auto;
  padding: 24px;
}

.empty-panel {
  max-width: 480px;
  margin: 40px auto;
  text-align: center;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 32px 24px;
}

.empty-icon {
  font-size: 2.2rem;
  margin-bottom: 8px;
}

.empty-panel p {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-top: 6px;
}

.summary-card {
  max-width: 820px;
  margin: 0 auto;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 24px;
  box-shadow: var(--shadow);
}

.summary-card h3 {
  margin: 14px 0 6px;
  color: var(--primary);
  font-size: 1rem;
}

.summary-card h3:first-child {
  margin-top: 0;
}

.summary-card ul {
  margin: 6px 0 10px 20px;
}

.summary-card li {
  margin-bottom: 6px;
}

/* Quiz Cards */
.quiz-list {
  max-width: 820px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.quiz-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 20px;
  box-shadow: var(--shadow);
}

.quiz-q-title {
  font-weight: 700;
  font-size: 0.98rem;
  margin-bottom: 12px;
}

.quiz-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.quiz-option {
  text-align: left;
  width: 100%;
  padding: 10px 14px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--surface-soft);
  font-family: inherit;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s;
}

.quiz-option:hover:not(:disabled) {
  border-color: var(--primary);
  background: var(--primary-soft);
}

.quiz-option.correct {
  background: var(--success-soft);
  border-color: var(--success);
  color: #14532d;
  font-weight: 600;
}

.quiz-option.wrong {
  background: var(--danger-soft);
  border-color: var(--danger);
  color: #7f1d1d;
}

.quiz-explanation {
  margin-top: 12px;
  padding: 10px 12px;
  background: var(--primary-soft);
  border-radius: 10px;
  font-size: 0.85rem;
}

.score-badge {
  background: var(--success-soft);
  color: var(--success);
  font-weight: 700;
  font-size: 0.85rem;
  padding: 6px 12px;
  border-radius: 999px;
}

/* Chunks Inspector */
.retrieval-tester {
  display: flex;
  gap: 10px;
  max-width: 900px;
  margin: 0 auto 18px;
}

.chunks-grid {
  max-width: 900px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
  gap: 12px;
}

.chunk-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 12px;
  font-size: 0.82rem;
}

.chunk-card-header {
  display: flex;
  justify-content: space-between;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 6px;
  gap: 8px;
}

.chunk-card-body {
  color: var(--text-muted);
  max-height: 140px;
  overflow-y: auto;
  white-space: pre-wrap;
}

/* Modal */
.modal {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  display: grid;
  place-items: center;
  padding: 16px;
  z-index: 50;
}

.modal-card {
  width: 100%;
  max-width: 560px;
  background: var(--surface);
  border-radius: 16px;
  padding: 20px;
  box-shadow: 0 20px 45px rgba(15, 23, 42, 0.22);
}

.modal-header,
.modal-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.modal-body {
  margin: 12px 0 16px;
}

.modal-footer {
  justify-content: flex-end;
}

/* Mobile responsiveness */
.mobile-only {
  display: none;
}

.sidebar-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.4);
  z-index: 25;
}

@media (max-width: 860px) {
  .mobile-only {
    display: grid;
  }

  .sidebar {
    position: fixed;
    left: 0;
    top: 0;
    bottom: 0;
    transform: translateX(-100%);
    transition: transform 0.25s ease;
    box-shadow: 8px 0 30px rgba(15, 23, 42, 0.15);
  }

  .sidebar.open {
    transform: translateX(0);
  }

  .bubble,
  .sources-accordion {
    max-width: 96%;
  }
}
