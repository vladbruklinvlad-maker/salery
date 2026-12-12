<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>Калькулятор зарплат</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', Roboto, sans-serif;
  background: #f2f2f7; color: #1c1c1e; min-height: 100vh; padding: 12px;
  -webkit-tap-highlight-color: transparent;
}
.app { max-width: 720px; margin: 0 auto; padding-bottom: env(safe-area-inset-bottom); }
.header { display: flex; justify-content: space-between; align-items: center;
  padding: 4px 4px 12px; gap: 8px; }
.header h1 { font-size: 18px; font-weight: 600; flex: 1; }
.lang-btn { background: #007aff; color: #fff; border: none; border-radius: 8px;
  padding: 8px 14px; cursor: pointer; font-size: 14px; font-weight: 600;
  min-width: 56px; transition: opacity .15s; }
.lang-btn:hover { opacity: .85; }
.tabs { display: flex; background: #fff; border-radius: 12px; padding: 4px;
  margin-bottom: 12px; box-shadow: 0 1px 3px rgba(0,0,0,.08); }
.tab { flex: 1; padding: 10px; text-align: center; border: none; background: none;
  border-radius: 8px; cursor: pointer; font-size: 14px; font-weight: 500;
  color: #8e8e93; transition: all .15s; }
.tab.active { background: #007aff; color: #fff; }
.card { background: #fff; border-radius: 12px; padding: 14px;
  margin-bottom: 12px; box-shadow: 0 1px 3px rgba(0,0,0,.06); }
.team { border-bottom: 1px solid #f2f2f7; padding: 12px 0; }
.team:last-child { border-bottom: none; }
.team-header { display: flex; gap: 6px; align-items: center; margin-bottom: 8px; }
.team-name { flex: 1; font-size: 16px; font-weight: 600; border: none;
  padding: 6px 8px; border-radius: 6px; background: #f2f2f7; min-width: 0; }
.field { display: flex; align-items: center; gap: 6px; margin: 6px 0; }
.field label { width: 90px; color: #8e8e93; font-size: 14px; flex-shrink: 0; }
.field input { flex: 1; min-width: 0; padding: 8px 10px; border: 1px solid #e5e5ea;
  border-radius: 8px; font-size: 15px; text-align: right; }
.field .unit { width: 16px; color: #8e8e93; flex-shrink: 0; }
.field .deduction { min-width: 70px; text-align: right; font-size: 13px;
  font-weight: 600; color: #ff9500; flex-shrink: 0; }
.payout { display: flex; justify-content: space-between; margin-top: 8px;
  padding: 8px 10px; background: #e8f9f0; border-radius: 8px; font-weight: 600; }
.payout .amount { color: #34c759; }
.btn { padding: 10px 14px; border-radius: 8px; border: none; cursor: pointer;
  font-size: 14px; font-weight: 500; transition: opacity .15s; }
.btn-primary { background: #007aff; color: #fff; }
.btn-danger { background: #ff3b30; color: #fff; }
.btn-secondary { background: #f2f2f7; color: #007aff; }
.btn-calc { background: #ff9500; color: #fff; }
.btn:hover { opacity: .85; }
.actions { display: flex; gap: 8px; flex-wrap: wrap; }
.total-row { display: flex; justify-content: space-between; padding: 8px 0; font-size: 15px; }
.total-row.big { font-size: 17px; font-weight: 700; padding-top: 10px;
  border-top: 1px solid #f2f2f7; }
.total-row.big .amount { color: #34c759; }
.icon-btn { background: none; border: none; cursor: pointer; font-size: 18px;
  color: #ff3b30; padding: 4px; }
.icon-btn.calc-btn { color: #ff9500; }
.report-item { padding: 12px 0; border-bottom: 1px solid #f2f2f7;
  display: flex; justify-content: space-between; align-items: center; gap: 8px; }
.report-item:hover { background: #f9f9fb; }
.report-info { flex: 1; cursor: pointer; }
.report-date { font-weight: 600; margin-bottom: 2px; }
.report-meta { color: #8e8e93; font-size: 13px; }
.report-payout { font-weight: 600; color: #34c759; }
.modal { position: fixed; inset: 0; background: rgba(0,0,0,.4);
  display: none; align-items: center; justify-content: center;
  padding: 20px; z-index: 100; }
.modal.show { display: flex; }
.modal-content { background: #fff; border-radius: 16px; padding: 20px;
  max-width: 560px; width: 100%; max-height: 85vh; overflow-y: auto;
  padding-bottom: env(safe-area-inset-bottom); }
.modal-header { display: flex; justify-content: space-between;
  align-items: center; margin-bottom: 14px; }
.modal-title { font-size: 18px; font-weight: 600; }
.close-btn { background: none; border: none; font-size: 22px;
  cursor: pointer; color: #8e8e93; padding: 0; line-height: 1; }
.parsed-row { display: flex; gap: 10px; padding: 10px;
  border-bottom: 1px solid #f2f2f7; align-items: flex-start; }
.parsed-row-label { font-weight: 600; margin-bottom: 2px; }
.parsed-row-details { font-size: 12px; color: #8e8e93; }
.empty { text-align: center; padding: 40px 20px; color: #8e8e93; line-height: 1.6; }
.settings-label { font-size: 13px; color: #8e8e93; text-transform: uppercase;
  margin-bottom: 8px; font-weight: 500; }
.example-box { background: #f2f2f7; border-radius: 8px; padding: 12px;
  font-size: 14px; line-height: 1.6; }
.example-box b { color: #34c759; }
.bd-row { display: flex; justify-content: space-between; padding: 6px 0;
  font-size: 14px; border-bottom: 1px dashed #e5e5ea; gap: 12px; }
.bd-row:last-child { border-bottom: none; }
.bd-row.step { color: #ff9500; }
.bd-row.step b { color: #1c1c1e; }
.bd-row.final { font-size: 16px; font-weight: 700; color: #34c759;
  padding-top: 10px; margin-top: 6px; border-top: 2px solid #34c759; }
.bd-sub { color: #8e8e93; font-size: 13px; margin-bottom: 12px; }
input[type=number]::-webkit-inner-spin-button { display: none; }
input[type=number] { -moz-appearance: textfield; }
h2 { font-size: 18px; }
.error-banner { background: #ffebeb; color: #c00; border: 1px solid #ffb0b0;
  border-radius: 8px; padding: 10px 12px; margin-bottom: 12px; font-size: 13px;
  font-family: monospace; display: none; white-space: pre-wrap; word-break: break-word; }
.error-banner.show { display: block; }
</style>
</head>
<body>
<div class="app">
  <div class="error-banner" id="error-banner"></div>
  <div class="header">
    <h1 id="app-title">Калькулятор зарплат</h1>
    <button class="lang-btn" onclick="toggleLang()" id="lang-btn">中文</button>
  </div>
  <div class="tabs" id="tabs"></div>
  <div id="tab-calc" class="tab-content"></div>
  <div id="tab-reports" class="tab-content" style="display:none"></div>
  <div id="tab-settings" class="tab-content" style="display:none"></div>
  <div style="text-align:center;padding:20px;">
    <button class="btn btn-secondary" onclick="showDebug()" style="font-size:12px;opacity:.6;">🐛 Показать отладку</button>
  </div>
</div>

<input type="file" id="pdf-input" accept="application/pdf" style="display:none">
<div class="modal" id="modal"><div class="modal-content" id="modal-content"></div></div>

<script>
// ====== ЛОВИМ ОШИБКИ ======
function showError(msg) {
  const b = document.getElementById('error-banner');
  if (!b) return;
  b.textContent = '⚠ ОШИБКА: ' + msg;
  b.classList.add('show');
}
window.addEventListener('error', e => {
  showError((e.message || 'unknown') + '\n' + (e.filename || '') + ':' + (e.lineno || ''));
});
window.addEventListener('unhandledrejection', e => {
  showError('Promise: ' + (e.reason && e.reason.message ? e.reason.message : e.reason));
});

// ====== FALLBACK UUID ======
function uuid() {
  try {
    if (typeof crypto !== 'undefined' && crypto.randomUUID) return crypto.randomUUID();
  } catch (e) {}
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, c => {
    const r = Math.random() * 16 | 0;
    return (c === 'x' ? r : (r & 0x3 | 0x8)).toString(16);
  });
}

// ====== ПЕРЕВОДЫ ======
const TRANSLATIONS = {
  ru: {
    appTitle: 'Калькулятор зарплат',
    tab_calc: 'Расчёт', tab_reports: 'Отчёты', tab_settings: 'Настройки',
    teamPrefix: 'Команда', teams: 'Команды', reset: 'Сбросить',
    revenue: 'Принесли', company: 'Компания', myPercent: 'Мой %',
    fines: 'Штрафы', payout: 'К выплате',
    addTeam: '+ Добавить команду', importPDF: '📄 Импорт PDF',
    exportCSV: '📊 Экспорт CSV', totalRevenue: 'Всего принесли',
    totalPayout: 'К выплате всего', calcAll: '📊 Посчитать всех',
    saveReport: '💾 Сохранить отчёт за день',
    calcTitle: 'Расчёт', summaryTitle: 'Сводный расчёт',
    minusCompany: '− Компания', minusMy: '− Мой %', minusFines: '− Штрафы',
    noReports: 'Отчётов пока нет.', noReportsHint: 'Сохраните отчёт на вкладке «Расчёт».',
    report: 'Отчёт', dateLabel: 'Дата', commandsCount: 'Команд',
    defaultPercents: 'Проценты по умолчанию',
    defaultPercentsHint: 'Применяются к новым командам. Вычитаются последовательно: сначала компания, потом вы — от остатка.',
    applyToAll: 'Применить ко всем командам', exampleOn1000: 'Пример на 1000 ¥',
    deleteTeamConfirm: 'Удалить команду?',
    resetConfirm: 'Сбросить «принесли» и «штрафы» у всех команд?',
    saveReportAlert: 'Отчёт сохранён во вкладке «Отчёты».',
    applyConfirm: (c, o) => `Проценты у всех команд станут: компания ${c}%, мой ${o}%.`,
    applied: 'Применено!',
    pdfNotLoaded: 'Библиотека PDF не загрузилась. Проверьте интернет.',
    pdfNoText: 'Не удалось распознать таблицу.\nPDF должен содержать текст (не скан).\nПорядок: Название → Принесли → % компании → Мой % → Штрафы',
    pdfError: 'Ошибка: ', importTitle: 'Импорт PDF',
    importFound: 'Найдено строк', importHint: 'Снимите галочки с ошибочных.',
    cancel: 'Отмена', importBtn: 'Импортировать',
    nothingSelected: 'Ничего не выбрано.',
    replaceConfirm: (c, a) => `Заменить список? Текущих: ${c}, новых: ${a}.`,
    deleteReportConfirm: 'Удалить отчёт?', langBtn: '中文',
  },
  zh: {
    appTitle: '工资计算器',
    tab_calc: '计算', tab_reports: '报告', tab_settings: '设置',
    teamPrefix: '团队', teams: '团队', reset: '重置',
    revenue: '收入', company: '公司', myPercent: '我的 %',
    fines: '罚款', payout: '应发工资',
    addTeam: '+ 添加团队', importPDF: '📄 导入 PDF',
    exportCSV: '📊 导出 CSV', totalRevenue: '总收入',
    totalPayout: '应付总额', calcAll: '📊 计算所有',
    saveReport: '💾 保存今日报告',
    calcTitle: '计算', summaryTitle: '汇总计算',
    minusCompany: '− 公司', minusMy: '− 我的 %', minusFines: '− 罚款',
    noReports: '暂无报告。', noReportsHint: '在「计算」页面保存报告。',
    report: '报告', dateLabel: '日期', commandsCount: '团队数',
    defaultPercents: '默认百分比',
    defaultPercentsHint: '应用于新团队。依次扣除：先扣公司，再扣您的百分比（基于剩余金额）。',
    applyToAll: '应用到所有团队', exampleOn1000: '以 1000 ¥ 为例',
    deleteTeamConfirm: '删除该团队？',
    resetConfirm: '重置所有团队的收入和罚款？',
    saveReportAlert: '报告已保存到「报告」页面。',
    applyConfirm: (c, o) => `所有团队的百分比将变为：公司 ${c}%，我的 ${o}%。`,
    applied: '已应用！',
    pdfNotLoaded: 'PDF 库未加载。请检查网络。',
    pdfNoText: '无法识别表格。\nPDF 必须包含文本（非扫描件）。\n顺序：名称 → 收入 → 公司 % → 我的 % → 罚款',
    pdfError: '错误：', importTitle: '导入 PDF',
    importFound: '找到行数', importHint: '取消勾选错误的行。',
    cancel: '取消', importBtn: '导入',
    nothingSelected: '未选择任何项。',
    replaceConfirm: (c, a) => `替换列表？当前：${c}，新：${a}。`,
    deleteReportConfirm: '删除报告？', langBtn: 'Русский',
  }
};

// ====== ЯЗЫК ======
let currentLang = 'ru';
try {
  const saved = localStorage.getItem('salary_lang');
  if (saved === 'ru' || saved === 'zh') currentLang = saved;
} catch (e) {}

function t(key) { return (TRANSLATIONS[currentLang] || TRANSLATIONS.ru)[key] ?? key; }

function toggleLang() {
  currentLang = currentLang === 'ru' ? 'zh' : 'ru';
  try { localStorage.setItem('salary_lang', currentLang); } catch (e) {}
  applyLang();
}

function applyLang() {
  document.documentElement.lang = currentLang === 'zh' ? 'zh-CN' : 'ru';
  document.title = t('appTitle');
  const titleEl = document.getElementById('app-title');
  if (titleEl) titleEl.textContent = t('appTitle');
  const langBtn = document.getElementById('lang-btn');
  if (langBtn) langBtn.textContent = t('langBtn');
  renderTabs();
  const active = (document.querySelector('.tab.active') && document.querySelector('.tab.active').dataset.tab) || 'calc';
  document.querySelectorAll('.tab-content').forEach(c => c.style.display = 'none');
  const activeEl = document.getElementById('tab-' + active);
  if (activeEl) activeEl.style.display = '';
  if (active === 'calc') renderCalc();
  else if (active === 'reports') renderReports();
  else if (active === 'settings') renderSettings();
}

// ====== ХРАНИЛИЩЕ ======
const STORAGE_KEY = 'salary_calc_state_v3';
let pendingRows = null;

function defaultState() {
  const teams = [];
  for (let i = 0; i < 11; i++) {
    teams.push({
      id: uuid(),
      name: t('teamPrefix') + ' ' + (i + 1),
      revenue: 0, companyPercent: 10, ownerPercent: 10, fines: 0
    });
  }
  return {
    teams: teams, reports: [],
    defaultCompanyPercent: 10, defaultOwnerPercent: 10
  };
}

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (parsed && Array.isArray(parsed.teams)) return parsed;
    }
  } catch (e) { console.warn('loadState error:', e); }
  return defaultState();
}

let state = loadState();
function saveState() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
  catch (e) { console.warn('saveState error:', e); }
}

// ====== РАСЧЁТ ======
function calcTeam(tm) {
  const companyDeducted = tm.revenue * tm.companyPercent / 100;
  const afterCompany = tm.revenue - companyDeducted;
  const ownerDeducted = afterCompany * tm.ownerPercent / 100;
  const afterOwner = afterCompany - ownerDeducted;
  const payout = Math.max(0, afterOwner - tm.fines);
  return { companyDeducted, afterCompany, ownerDeducted, afterOwner, payout };
}
function payout(tm) { return calcTeam(tm).payout; }

function fmtMoney(v) {
  const locale = currentLang === 'zh' ? 'zh-CN' : 'ru-RU';
  try {
    return new Intl.NumberFormat(locale, {
      style: 'currency', currency: 'CNY',
      maximumFractionDigits: 2
    }).format(v);
  } catch (e) {
    return v.toFixed(2) + ' ¥';
  }
}
function fmtMoneySigned(v) { return v ? '−' + fmtMoney(Math.abs(v)) : '—'; }
function fmtDate(iso, opts) {
  try {
    const locale = currentLang === 'zh' ? 'zh-CN' : 'ru-RU';
    return new Date(iso).toLocaleString(locale, opts);
  } catch (e) { return new Date(iso).toLocaleString(); }
}
function escapeAttr(s) {
  return String(s).replace(/&/g, '&amp;').replace(/"/g, '&quot;')
    .replace(/</g, '&lt;').replace(/>/g, '&gt;');
}

// ====== ВКЛАДКИ ======
function renderTabs() {
  const container = document.getElementById('tabs');
  if (!container) return;
  const activeEl = container.querySelector('.tab.active');
  const active = activeEl ? activeEl.dataset.tab : 'calc';
  container.innerHTML =
    '<button class="tab ' + (active === 'calc' ? 'active' : '') + '" data-tab="calc">' + t('tab_calc') + '</button>' +
    '<button class="tab ' + (active === 'reports' ? 'active' : '') + '" data-tab="reports">' + t('tab_reports') + '</button>' +
    '<button class="tab ' + (active === 'settings' ? 'active' : '') + '" data-tab="settings">' + t('tab_settings') + '</button>';
}

document.addEventListener('click', function(e) {
  const tab = e.target.closest('.tab');
  if (!tab) return;
  document.querySelectorAll('.tab').forEach(function(b) { b.classList.remove('active'); });
  tab.classList.add('active');
  const name = tab.dataset.tab;
  document.querySelectorAll('.tab-content').forEach(function(c) { c.style.display = 'none'; });
  const el = document.getElementById('tab-' + name);
  if (el) el.style.display = '';
  if (name === 'calc') renderCalc();
  else if (name === 'reports') renderReports();
  else if (name === 'settings') renderSettings();
});

// ====== РАСЧЁТ TAB ======
function renderCalc() {
  const el = document.getElementById('tab-calc');
  if (!el) return;
  const totalRevenue = state.teams.reduce(function(s, tm) { return s + tm.revenue; }, 0);
  const totalPayout = state.teams.reduce(function(s, tm) { return s + payout(tm); }, 0);
  let html = '<div class="card">';
  html += '<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">';
  html += '<h2>' + t('teams') + ' (' + state.teams.length + ')</h2>';
  html += '<button class="btn btn-danger" onclick="resetAmounts()">' + t('reset') + '</button></div>';
  state.teams.forEach(function(tm) {
    const c = calcTeam(tm);
    html += '<div class="team" data-id="' + tm.id + '">';
    html += '<div class="team-header">';
    html += '<input class="team-name" value="' + escapeAttr(tm.name) + '" oninput="onInput(\'' + tm.id + '\',\'name\',this.value)">';
    html += '<button class="icon-btn calc-btn" onclick="showTeamDetail(\'' + tm.id + '\')" title="' + t('calcTitle') + '">🧮</button>';
    html += '<button class="icon-btn" onclick="removeTeam(\'' + tm.id + '\')">🗑</button></div>';
    html += '<div class="field"><label>' + t('revenue') + '</label><input type="number" step="any" value="' + tm.revenue + '" oninput="onInput(\'' + tm.id + '\',\'revenue\',this.value)"><span class="unit">¥</span></div>';
    html += '<div class="field"><label>' + t('company') + '</label><input type="number" step="any" value="' + tm.companyPercent + '" oninput="onInput(\'' + tm.id + '\',\'companyPercent\',this.value)"><span class="unit">%</span><span class="deduction company-deducted">' + fmtMoneySigned(c.companyDeducted) + '</span></div>';
    html += '<div class="field"><label>' + t('myPercent') + '</label><input type="number" step="any" value="' + tm.ownerPercent + '" oninput="onInput(\'' + tm.id + '\',\'ownerPercent\',this.value)"><span class="unit">%</span><span class="deduction owner-deducted">' + fmtMoneySigned(c.ownerDeducted) + '</span></div>';
    html += '<div class="field"><label>' + t('fines') + '</label><input type="number" step="any" value="' + tm.fines + '" oninput="onInput(\'' + tm.id + '\',\'fines\',this.value)"><span class="unit">¥</span><span class="deduction fines-deducted">' + fmtMoneySigned(tm.fines) + '</span></div>';
    html += '<div class="payout"><span>' + t('payout') + ':</span><span class="amount">' + fmtMoney(c.payout) + '</span></div></div>';
  });
  html += '</div>';
  html += '<div class="card"><div class="actions">';
  html += '<button class="btn btn-primary" onclick="addTeam()">' + t('addTeam') + '</button>';
  html += '<button class="btn btn-secondary" onclick="document.getElementById(\'pdf-input\').click()">' + t('importPDF') + '</button>';
  html += '<button class="btn btn-secondary" onclick="exportCSV()">' + t('exportCSV') + '</button></div></div>';
  html += '<div class="card">';
  html += '<div class="total-row"><span>' + t('totalRevenue') + '</span><span id="total-revenue">' + fmtMoney(totalRevenue) + '</span></div>';
  html += '<div class="total-row big"><span>' + t('totalPayout') + '</span><span class="amount" id="total-payout">' + fmtMoney(totalPayout) + '</span></div>';
  html += '<div class="actions" style="margin-top:14px;">';
  html += '<button class="btn btn-calc" onclick="showAllDetail()">' + t('calcAll') + '</button>';
  html += '<button class="btn btn-primary" onclick="saveReport()">' + t('saveReport') + '</button></div></div>';
  el.innerHTML = html;
}

function onInput(id, field, value) {
  const tm = state.teams.find(function(x) { return x.id === id; });
  if (!tm) return;
  tm[field] = field === 'name' ? value : (parseFloat(value) || 0);
  saveState();
  updateTeamComputed(id);
  updateTotals();
}
function updateTeamComputed(id) {
  const tm = state.teams.find(function(x) { return x.id === id; });
  if (!tm) return;
  const c = calcTeam(tm);
  const card = document.querySelector('.team[data-id="' + id + '"]');
  if (!card) return;
  const cd = card.querySelector('.company-deducted');
  const od = card.querySelector('.owner-deducted');
  const fd = card.querySelector('.fines-deducted');
  const am = card.querySelector('.payout .amount');
  if (cd) cd.textContent = fmtMoneySigned(c.companyDeducted);
  if (od) od.textContent = fmtMoneySigned(c.ownerDeducted);
  if (fd) fd.textContent = fmtMoneySigned(tm.fines);
  if (am) am.textContent = fmtMoney(c.payout);
}
function updateTotals() {
  const r = state.teams.reduce(function(s, tm) { return s + tm.revenue; }, 0);
  const p = state.teams.reduce(function(s, tm) { return s + payout(tm); }, 0);
  const rEl = document.getElementById('total-revenue');
  const pEl = document.getElementById('total-payout');
  if (rEl) rEl.textContent = fmtMoney(r);
  if (pEl) pEl.textContent = fmtMoney(p);
}
function addTeam() {
  state.teams.push({
    id: uuid(),
    name: t('teamPrefix') + ' ' + (state.teams.length + 1),
    revenue: 0,
    companyPercent: state.defaultCompanyPercent,
    ownerPercent: state.defaultOwnerPercent,
    fines: 0
  });
  saveState(); renderCalc();
}
function removeTeam(id) {
  if (!confirm(t('deleteTeamConfirm'))) return;
  state.teams = state.teams.filter(function(tm) { return tm.id !== id; });
  saveState(); renderCalc();
}
function resetAmounts() {
  if (!confirm(t('resetConfirm'))) return;
  state.teams.forEach(function(tm) { tm.revenue = 0; tm.fines = 0; });
  saveState(); renderCalc();
}
function saveReport() {
  state.reports.unshift({
    id: uuid(),
    date: new Date().toISOString(),
    teams: JSON.parse(JSON.stringify(state.teams))
  });
  saveState();
  alert(t('saveReportAlert'));
}
function exportCSV() {
  const rows = [[t('teamPrefix'), t('revenue'), t('company') + ' %', t('myPercent'), t('fines'), t('payout')]];
  state.teams.forEach(function(tm) {
    rows.push([tm.name, tm.revenue, tm.companyPercent, tm.ownerPercent, tm.fines, payout(tm).toFixed(2)]);
  });
  const csv = rows.map(function(r) {
    return r.map(function(v) { return '"' + String(v).replace(/"/g, '""') + '"'; }).join(',');
  }).join('\n');
  const blob = new Blob(['\ufeff' + csv], {type:'text/csv;charset=utf-8'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'salaries_' + new Date().toISOString().slice(0,10) + '.csv';
  a.click();
}

// ====== ДЕТАЛИ ======
function showTeamDetail(id) {
  const tm = state.teams.find(function(x) { return x.id === id; });
  if (!tm) return;
  const c = calcTeam(tm);
  openModal(
    '<div class="modal-header"><div class="modal-title">' + t('calcTitle') + ': ' + escapeAttr(tm.name) + '</div>' +
    '<button class="close-btn" onclick="closeModal()">×</button></div>' +
    '<div class="bd-row"><span>' + t('revenue') + '</span><b>' + fmtMoney(tm.revenue) + '</b></div>' +
    '<div class="bd-row step"><span>' + t('minusCompany') + ' (' + tm.companyPercent + '%)</span><span><b>' + fmtMoneySigned(c.companyDeducted) + '</b> → ' + fmtMoney(c.afterCompany) + '</span></div>' +
    '<div class="bd-row step"><span>' + t('minusMy') + ' (' + tm.ownerPercent + '%)</span><span><b>' + fmtMoneySigned(c.ownerDeducted) + '</b> → ' + fmtMoney(c.afterOwner) + '</span></div>' +
    '<div class="bd-row step"><span>' + t('minusFines') + '</span><span><b>' + fmtMoneySigned(tm.fines) + '</b></span></div>' +
    '<div class="bd-row final"><span>' + t('payout') + '</span><span>' + fmtMoney(c.payout) + '</span></div>'
  );
}
function showAllDetail() {
  const totalRev = state.teams.reduce(function(s, tm) { return s + tm.revenue; }, 0);
  const totalPay = state.teams.reduce(function(s, tm) { return s + payout(tm); }, 0);
  let html = '<div class="modal-header"><div class="modal-title">' + t('summaryTitle') + '</div><button class="close-btn" onclick="closeModal()">×</button></div>';
  html += '<div class="bd-sub">' + state.teams.length + ' · ' + fmtDate(new Date().toISOString(), {dateStyle:'short'}) + '</div>';
  state.teams.forEach(function(tm) {
    html += '<div class="bd-row"><span>' + escapeAttr(tm.name) + '</span><span><b>' + fmtMoney(payout(tm)) + '</b></span></div>';
  });
  html += '<div class="bd-row" style="margin-top:12px;padding-top:10px;border-top:2px solid #f2f2f7;"><span>' + t('totalRevenue') + '</span><b>' + fmtMoney(totalRev) + '</b></div>';
  html += '<div class="bd-row final"><span>' + t('totalPayout') + '</span><span>' + fmtMoney(totalPay) + '</span></div>';
  openModal(html);
}

// ====== ОТЧЁТЫ ======
function renderReports() {
  const el = document.getElementById('tab-reports');
  if (!el) return;
  if (!state.reports.length) {
    el.innerHTML = '<div class="card"><div class="empty">' + t('noReports') + '<br>' + t('noReportsHint') + '</div></div>';
    return;
  }
  let html = '<div class="card">';
  state.reports.forEach(function(r) {
    const total = r.teams.reduce(function(s, tm) { return s + payout(tm); }, 0);
    html += '<div class="report-item">';
    html += '<div class="report-info" onclick="showReport(\'' + r.id + '\')">';
    html += '<div class="report-date">' + fmtDate(r.date, {dateStyle:'long', timeStyle:'short'}) + '</div>';
    html += '<div class="report-meta">' + t('commandsCount') + ': ' + r.teams.length + '</div></div>';
    html += '<div class="report-payout">' + fmtMoney(total) + '</div>';
    html += '<button class="icon-btn" onclick="deleteReport(\'' + r.id + '\')">🗑</button></div>';
  });
  html += '</div>';
  el.innerHTML = html;
}
function showReport(id) {
  const r = state.reports.find(function(x) { return x.id === id; });
  if (!r) return;
  const totalRev = r.teams.reduce(function(s, tm) { return s + tm.revenue; }, 0);
  const totalPay = r.teams.reduce(function(s, tm) { return s + payout(tm); }, 0);
  let html = '<div class="modal-header"><div class="modal-title">' + t('report') + '</div><button class="close-btn" onclick="closeModal()">×</button></div>';
  html += '<div class="bd-sub">' + fmtDate(r.date, {dateStyle:'long', timeStyle:'short'}) + '</div>';
  r.teams.forEach(function(tm) {
    const c = calcTeam(tm);
    html += '<div style="padding:8px 0;border-bottom:1px solid #f2f2f7;">';
    html += '<div style="font-weight:600;">' + escapeAttr(tm.name) + '</div>';
    html += '<div style="font-size:12px;color:#8e8e93;margin:2px 0;">' + t('revenue') + ': ' + fmtMoney(tm.revenue) + ' | ' + t('company') + ': ' + tm.companyPercent + '% | ' + t('myPercent') + ': ' + tm.ownerPercent + '% | ' + t('fines') + ': ' + fmtMoney(tm.fines) + '</div>';
    html += '<div style="color:#34c759;font-weight:600;">' + t('payout') + ': ' + fmtMoney(c.payout) + '</div></div>';
  });
  html += '<div style="margin-top:14px;">';
  html += '<div class="bd-row"><span>' + t('totalRevenue') + '</span><b>' + fmtMoney(totalRev) + '</b></div>';
  html += '<div class="bd-row final"><span>' + t('payout') + '</span><span>' + fmtMoney(totalPay) + '</span></div></div>';
  openModal(html);
}
function deleteReport(id) {
  if (!confirm(t('deleteReportConfirm'))) return;
  state.reports = state.reports.filter(function(r) { return r.id !== id; });
  saveState(); renderReports();
}

// ====== НАСТРОЙКИ ======
function renderSettings() {
  const el = document.getElementById('tab-settings');
  if (!el) return;
  const afterCompany = 1000 * (1 - state.defaultCompanyPercent / 100);
  const afterOwner = afterCompany * (1 - state.defaultOwnerPercent / 100);
  let html = '<div class="card">';
  html += '<div class="settings-label">' + t('defaultPercents') + '</div>';
  html += '<div class="field"><label>' + t('company') + '</label><input type="number" step="any" value="' + state.defaultCompanyPercent + '" onchange="updateDefault(\'defaultCompanyPercent\',this.value)"><span class="unit">%</span></div>';
  html += '<div class="field"><label>' + t('myPercent') + '</label><input type="number" step="any" value="' + state.defaultOwnerPercent + '" onchange="updateDefault(\'defaultOwnerPercent\',this.value)"><span class="unit">%</span></div>';
  html += '<div style="font-size:12px;color:#8e8e93;margin-top:8px;">' + t('defaultPercentsHint') + '</div>';
  html += '<div class="actions" style="margin-top:14px;"><button class="btn btn-primary" onclick="applyDefaults()">' + t('applyToAll') + '</button></div></div>';
  html += '<div class="card"><div class="settings-label">' + t('exampleOn1000') + '</div>';
  html += '<div class="example-box">' + t('revenue') + ': ' + fmtMoney(1000) + '<br>';
  html += t('minusCompany') + ' (' + state.defaultCompanyPercent + '%): ' + fmtMoneySigned(1000 - afterCompany) + ' → ' + fmtMoney(afterCompany) + '<br>';
  html += t('minusMy') + ' (' + state.defaultOwnerPercent + '%): ' + fmtMoneySigned(afterCompany - afterOwner) + ' → ' + fmtMoney(afterOwner) + '<br>';
  html += '<b>' + t('payout') + ': ' + fmtMoney(afterOwner) + '</b></div></div>';
  el.innerHTML = html;
}
function updateDefault(field, value) {
  state[field] = parseFloat(value) || 0;
  saveState(); renderSettings();
}
function applyDefaults() {
  if (!confirm(t('applyConfirm')(state.defaultCompanyPercent, state.defaultOwnerPercent))) return;
  state.teams.forEach(function(tm) {
    tm.companyPercent = state.defaultCompanyPercent;
    tm.ownerPercent = state.defaultOwnerPercent;
  });
  saveState();
  alert(t('applied'));
}

// ====== МОДАЛКА ======
function openModal(html) {
  document.getElementById('modal-content').innerHTML = html;
  document.getElementById('modal').classList.add('show');
}
function closeModal() {
  document.getElementById('modal').classList.remove('show');
}
document.getElementById('modal').addEventListener('click', function(e) {
  if (e.target.id === 'modal') closeModal();
});

// ====== PDF ======
if (typeof pdfjsLib !== 'undefined') {
  pdfjsLib.GlobalWorkerOptions.workerSrc =
    'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
}
document.getElementById('pdf-input').addEventListener('change', async function(e) {
  const file = e.target.files[0];
  if (!file) return;
  e.target.value = '';
  if (typeof pdfjsLib === 'undefined') { alert(t('pdfNotLoaded')); return; }
  try {
    const arrayBuffer = await file.arrayBuffer();
    const rows = await parsePDF(arrayBuffer);
    if (!rows.length) { alert(t('pdfNoText')); return; }
    pendingRows = rows;
    showParsedPreview(rows);
  } catch (err) {
    alert(t('pdfError') + err.message);
  }
});
async function parsePDF(arrayBuffer) {
  const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
  const rows = [];
  for (let p = 1; p <= pdf.numPages; p++) {
    const page = await pdf.getPage(p);
    const content = await page.getTextContent();
    const items = content.items.filter(function(i) { return i.str && i.str.trim(); });
    items.sort(function(a, b) { return b.transform[5] - a.transform[5]; });
    const lines = [];
    let current = [], currentY = null;
    items.forEach(function(item) {
      const y = item.transform[5];
      if (currentY === null || Math.abs(y - currentY) < 5) {
        current.push(item);
        if (currentY === null) currentY = y;
      } else {
        lines.push(current); current = [item]; currentY = y;
      }
    });
    if (current.length) lines.push(current);
    lines.forEach(function(line) {
      line.sort(function(a, b) { return a.transform[4] - b.transform[4]; });
      const text = line.map(function(i) { return i.str; }).join(' ').replace(/\s+/g, ' ').trim();
      const row = parseLine(text);
      if (row) rows.push(row);
    });
  }
  return rows;
}
function parseLine(text) {
  if (!text) return null;
  const matches = [];
  const re = /-?\d+(?:[.,]\d+)?/g;
  let m;
  while ((m = re.exec(text)) !== null) matches.push(m);
  if (!matches.length) return null;
  for (let skip = 0; skip < Math.min(matches.length, 3); skip++) {
    const remaining = matches.slice(skip);
    if (!remaining.length) continue;
    let teamName = text.substring(0, remaining[0].index).trim();
    if (skip > 0) {
      const prefix = matches.slice(0, skip).map(function(x) { return x[0]; }).join(' ');
      teamName = teamName ? (teamName + ' ' + prefix) : prefix;
    }
    teamName = teamName.trim().replace(/\s+/g, ' ');
    if (!teamName || !/[\u0400-\u04FF\u4e00-\u9fa5a-z]/i.test(teamName)) continue;
    const lower = teamName.toLowerCase();
    const stopWords = ['итого','всего','итог','total','сумма','合计','总计'];
    let skipThis = false;
    stopWords.forEach(function(w) { if (lower.indexOf(w) === 0) skipThis = true; });
    if (skipThis) continue;
    const nums = remaining.map(function(x) { return parseFloat(x[0].replace(',', '.')); });
    if (nums.some(isNaN)) continue;
    if (nums.every(function(n) { return n === 0; })) continue;
    if (nums.some(function(n) { return n < 0; })) continue;
    const p1 = nums[1] || 0, p2 = nums[2] || 0;
    if (p1 > 100 || p2 > 100) continue;
    return {
      teamName: teamName,
      revenue: nums[0] || 0,
      companyPercent: nums[1] || 0,
      ownerPercent: nums[2] || 0,
      fines: nums[3] || 0
    };
  }
  return null;
}
function showParsedPreview(rows) {
  let html = '<div class="modal-header"><div class="modal-title">' + t('importTitle') + '</div><button class="close-btn" onclick="closeModal()">×</button></div>';
  html += '<p style="font-size:13px;color:#8e8e93;margin-bottom:14px;">' + t('importFound') + ': ' + rows.length + '. ' + t('importHint') + '</p>';
  rows.forEach(function(r, i) {
    html += '<div class="parsed-row">';
    html += '<input type="checkbox" id="row-' + i + '" checked>';
    html += '<label for="row-' + i + '" style="flex:1;cursor:pointer;">';
    html += '<div class="parsed-row-label">' + escapeAttr(r.teamName) + '</div>';
    html += '<div class="parsed-row-details">' + t('revenue') + ': ' + fmtMoney(r.revenue) + ' • ' + t('company') + ': ' + r.companyPercent + '% • ' + t('myPercent') + ': ' + r.ownerPercent + '% • ' + t('fines') + ': ' + fmtMoney(r.fines) + '</div>';
    html += '</label></div>';
  });
  html += '<div class="actions" style="margin-top:16px;">';
  html += '<button class="btn btn-secondary" onclick="closeModal()">' + t('cancel') + '</button>';
  html += '<button class="btn btn-primary" onclick="applyPDFImport()">' + t('importBtn') + '</button></div>';
  openModal(html);
}
function applyPDFImport() {
  if (!pendingRows) return;
  const selected = [];
  pendingRows.forEach(function(r, i) {
    const cb = document.getElementById('row-' + i);
    if (cb && cb.checked) {
      selected.push({
        id: uuid(),
        name: r.teamName,
        revenue: r.revenue,
        companyPercent: r.companyPercent,
        ownerPercent: r.ownerPercent,
        fines: r.fines
      });
    }
  });
  if (!selected.length) { alert(t('nothingSelected')); return; }
  if (!confirm(t('replaceConfirm')(state.teams.length, selected.length))) return;
  state.teams = selected;
  saveState();
  closeModal();
  pendingRows = null;
  renderCalc();
}

// ====== ОТЛАДКА ======
function showDebug() {
  const lines = [
    'Язык: ' + currentLang,
    'Команд: ' + state.teams.length,
    'Отчётов: ' + state.reports.length,
    'localStorage: ' + (function() {
      try { localStorage.setItem('__test', '1'); localStorage.removeItem('__test'); return 'OK'; }
      catch (e) { return 'НЕДОСТУПЕН (' + e.message + ')'; }
    })(),
    'crypto.randomUUID: ' + (typeof crypto !== 'undefined' && crypto.randomUUID ? 'есть' : 'НЕТ'),
    'pdfjsLib: ' + (typeof pdfjsLib !== 'undefined' ? 'есть' : 'НЕТ'),
    'URL протокол: ' + location.protocol,
    'User Agent: ' + navigator.userAgent,
    'Формат валюты: ' + (function() { try { return fmtMoney(1234.56); } catch (e) { return 'ошибка'; } })(),
  ];
  openModal(
    '<div class="modal-header"><div class="modal-title">🐛 Отладка</div><button class="close-btn" onclick="closeModal()">×</button></div>' +
    '<div style="font-family:monospace;font-size:12px;line-height:1.7;white-space:pre-wrap;word-break:break-word;">' + lines.join('\n') + '</div>'
  );
}

// ====== СТАРТ ======
try { applyLang(); } catch (e) {
  showError('Старт: ' + e.message + '\n' + (e.stack || ''));
}
</script>
</body>
</html>