<script setup>
import { onMounted } from "vue";
import { useHost } from "@framework/ui/island";

defineProps({
    route: { type: Array, default: () => [] },
    query: { type: Object, default: () => ({}) },
});

const emit = defineEmits(["title", "actions"]);
const host = useHost();
const title = "AUTOQMS Executive Dashboard";

onMounted(() => {
    emit("title", title);
    emit("actions", []);
});

const stats = [
    { label: "Total Inspections", value: "1,248", change: "+12.5%", note: "vs. last month", icon: "▤", color: "blue" },
    { label: "Defect Rate", value: "2.4%", change: "-0.8%", note: "vs. last month", icon: "◉", color: "green" },
    { label: "Open NCRs / CAPAs", value: "18", change: "5 critical", note: "Require attention", icon: "⚠", color: "orange" },
    { label: "Audit Compliance", value: "96.8%", change: "+2.3%", note: "vs. last month", icon: "✓", color: "purple" },
];

const inspectionStatuses = [
    { label: "Passed", value: 78, color: "#16a36a" },
    { label: "Failed", value: 10, color: "#e05252" },
    { label: "Pending", value: 8, color: "#e9a23b" },
    { label: "Hold", value: 4, color: "#7892ad" },
];

const severity = [
    { label: "Critical", value: 5, color: "#dc4545" },
    { label: "Major", value: 12, color: "#e99b35" },
    { label: "Minor", value: 21, color: "#4b91d1" },
];

const ncrs = [
    { id: "NCR-2026-018", issue: "Raw material dimension out of tolerance", severity: "Critical", owner: "Quality Team", status: "Open" },
    { id: "NCR-2026-017", issue: "Surface finish variation", severity: "Major", owner: "Production", status: "In Progress" },
    { id: "NCR-2026-016", issue: "Incorrect supplier documentation", severity: "Minor", owner: "Purchase", status: "Open" },
    { id: "NCR-2026-015", issue: "Assembly inspection failure", severity: "Major", owner: "Quality Team", status: "In Progress" },
];

const inspections = [
    { id: "QI-2026-024", item: "Steel Sheet - Grade A", type: "Incoming", date: "12 Dec 2026", result: "Pass" },
    { id: "QI-2026-023", item: "Assembly Unit - AX10", type: "In-Process", date: "11 Dec 2026", result: "Pass" },
    { id: "QI-2026-022", item: "Finished Product - PX20", type: "Final", date: "11 Dec 2026", result: "Fail" },
    { id: "QI-2026-021", item: "Industrial Fasteners", type: "Incoming", date: "10 Dec 2026", result: "Pass" },
];

const menu = [
    { icon: "⌂", label: "Executive Dashboard", active: true },
    { icon: "▦", label: "Workspace Overview" },
    { icon: "◈", label: "Quality Operations" },
    { icon: "✓", label: "QMS Inspections" },
    { icon: "⚠", label: "Non-Conformances" },
    { icon: "▤", label: "QMS Audits" },
    { icon: "⚙", label: "Integration Settings" },
];
</script>

<template>
    <div class="qms-dashboard">
        <aside class="qms-sidebar">
            <div class="brand">
                <div class="brand-mark">AQ</div>
                <div>
                    <strong>AUTOQMS</strong>
                    <small>QUALITY MANAGEMENT</small>
                </div>
            </div>

            <div class="nav-heading">MAIN MENU</div>
            <nav>
                <a v-for="item in menu" :key="item.label"
                   href="#" :class="{ active: item.active }"
                   @click.prevent="item.active && null">
                    <span class="nav-icon">{{ item.icon }}</span>
                    {{ item.label }}
                </a>
            </nav>

            <div class="sidebar-bottom">
                <div class="status-dot"></div>
                System Operational
                <small> AUTOQMS · Version 1.0</small>
            </div>
        </aside>

        <main class="qms-main">
            <header class="topbar">
                <div>
                    <div class="eyebrow">QUALITY MANAGEMENT SYSTEM / OVERVIEW</div>
                    <h1>Executive Dashboard</h1>
                    <p>Monitor quality performance and operational compliance.</p>
                </div>
                <div class="top-actions">
                    <span class="live-indicator">● System Online</span>
                    <span class="user-avatar">{{ host.user ? host.user.charAt(0).toUpperCase() : "A" }}</span>
                </div>
            </header>

            <section class="welcome-row">
                <div>
                    <h2>Quality Control Center</h2>
                    <p>Here's your organisation's quality performance at a glance.</p>
                </div>
                <div class="date-label">12 December 2026</div>
            </section>

            <section class="kpi-grid">
                <article v-for="stat in stats" :key="stat.label" class="kpi-card">
                    <div class="kpi-top">
                        <span>{{ stat.label }}</span>
                        <span class="kpi-icon" :class="stat.color">{{ stat.icon }}</span>
                    </div>
                    <div class="kpi-value">{{ stat.value }}</div>
                    <div class="kpi-foot">
                        <strong :class="stat.color">{{ stat.change }}</strong>
                        <span>{{ stat.note }}</span>
                    </div>
                </article>
            </section>

            <section class="chart-grid">
                <article class="panel">
                    <div class="panel-heading">
                        <div><h3>Inspections by Status</h3><p>Inspection result distribution</p></div>
                        <span class="period-tag">Overview</span>
                    </div>
                    <div class="donut-area">
                        <div class="donut">
                            <div class="donut-center"><strong>1,248</strong><span>Inspections</span></div>
                        </div>
                        <div class="legend">
                            <div v-for="item in inspectionStatuses" :key="item.label">
                                <span class="legend-dot" :style="{ background: item.color }"></span>
                                <span>{{ item.label }}</span>
                                <strong>{{ item.value }}%</strong>
                            </div>
                        </div>
                    </div>
                </article>

                <article class="panel">
                    <div class="panel-heading">
                        <div><h3>Non-Conformances by Severity</h3><p>Current open issues by severity</p></div>
                        <span class="period-tag">Open NCRs</span>
                    </div>
                    <div class="severity-chart">
                        <div v-for="item in severity" :key="item.label" class="bar-row">
                            <span>{{ item.label }}</span>
                            <div class="bar-track"><div class="bar-fill" :style="{ width: (item.value / 25 * 100) + '%', background: item.color }"></div></div>
                            <strong>{{ item.value }}</strong>
                        </div>
                    </div>
                    <div class="chart-note">38 total non-conformances in this sample overview</div>
                </article>
            </section>

            <section class="panel table-panel">
                <div class="panel-heading">
                    <div><h3>Open Non-Conformances (CAPA)</h3><p>Issues requiring corrective and preventive action</p></div>
                    <span class="count-tag">4 sample records</span>
                </div>
                <div class="table-scroll">
                    <table>
                        <thead><tr><th>NCR ID</th><th>Issue Description</th><th>Severity</th><th>Assigned To</th><th>Status</th></tr></thead>
                        <tbody>
                            <tr v-for="item in ncrs" :key="item.id">
                                <td class="record-id">{{ item.id }}</td><td>{{ item.issue }}</td>
                                <td><span class="pill" :class="item.severity.toLowerCase()">{{ item.severity }}</span></td>
                                <td>{{ item.owner }}</td><td><span class="pill" :class="item.status === 'Open' ? 'open' : 'progress'">{{ item.status }}</span></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <section class="panel table-panel">
                <div class="panel-heading">
                    <div><h3>Recent Quality Inspections</h3><p>Latest inspection activity</p></div>
                    <span class="count-tag">4 sample records</span>
                </div>
                <div class="table-scroll">
                    <table>
                        <thead><tr><th>Inspection ID</th><th>Item / Product</th><th>Inspection Type</th><th>Date</th><th>Result</th></tr></thead>
                        <tbody>
                            <tr v-for="item in inspections" :key="item.id">
                                <td class="record-id">{{ item.id }}</td><td>{{ item.item }}</td><td>{{ item.type }}</td><td>{{ item.date }}</td>
                                <td><span class="pill" :class="item.result.toLowerCase()">{{ item.result }}</span></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <footer class="dashboard-footer">
                AUTOQMS Quality Management System <span>·</span> Executive Overview
                <span class="footer-right">Dashboard preview · Sample data</span>
            </footer>
        </main>
    </div>
</template>

<style>
.qms-dashboard {
    --navy: #142b45;
    --muted: #718096;
    --line: #e7edf3;
    display: flex;
    min-height: 100%;
    margin: -16px;
    background: #f5f7fa;
    color: #25364a;
    font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
.qms-sidebar {
    width: 238px;
    flex: 0 0 238px;
    min-height: 100vh;
    padding: 25px 15px;
    background: var(--navy);
    color: #d8e2ed;
    display: flex;
    flex-direction: column;
}
.brand { display: flex; align-items: center; gap: 11px; padding: 0 9px 30px; }
.brand-mark { width: 39px; height: 39px; display: grid; place-items: center; border-radius: 10px; background: #2876bd; color: white; font-weight: 800; }
.brand strong { display: block; color: white; font-size: 15px; letter-spacing: .7px; }
.brand small { display: block; margin-top: 3px; color: #9fb2c8; font-size: 8px; letter-spacing: 1px; }
.nav-heading { padding: 12px 10px; color: #8da3ba; font-size: 10px; font-weight: 700; letter-spacing: 1.2px; }
.qms-sidebar nav { display: grid; gap: 6px; }
.qms-sidebar nav a { display: flex; gap: 12px; align-items: center; padding: 12px 10px; border-radius: 7px; color: #c4d0dd; text-decoration: none; font-size: 12px; }
.qms-sidebar nav a.active { background: #244a70; color: white; font-weight: 650; }
.nav-icon { width: 18px; text-align: center; font-size: 16px; }
.sidebar-bottom { margin-top: auto; padding: 15px 9px 0; border-top: 1px solid #31465d; color: #d4e0eb; font-size: 11px; }
.sidebar-bottom small { display: block; margin-top: 7px; color: #8da3ba; font-size: 10px; }
.status-dot { display: inline-block; width: 7px; height: 7px; margin-right: 7px; border-radius: 50%; background: #39c98a; }
.qms-main { min-width: 0; flex: 1; padding: 29px 30px; }
.topbar, .welcome-row, .panel-heading { display: flex; justify-content: space-between; align-items: center; gap: 16px; }
.eyebrow { color: #8796a8; font-size: 9px; font-weight: 700; letter-spacing: 1.2px; }
.topbar h1 { margin: 7px 0 3px; color: #172f49; font-size: 25px; font-weight: 750; }
.topbar p, .welcome-row p, .panel-heading p { margin: 0; color: var(--muted); font-size: 11px; }
.top-actions { display: flex; align-items: center; gap: 16px; }
.live-indicator { padding: 7px 10px; border-radius: 20px; background: #e8f7ef; color: #168451; font-size: 10px; }
.user-avatar { width: 34px; height: 34px; display: grid; place-items: center; border-radius: 50%; background: #dceafa; color: #2867a1; font-weight: 700; }
.welcome-row { margin: 28px 0 15px; }
.welcome-row h2 { margin: 0 0 5px; color: #233a53; font-size: 16px; }
.date-label, .period-tag, .count-tag { padding: 7px 10px; border: 1px solid var(--line); border-radius: 6px; background: white; color: #61748a; font-size: 10px; }
.kpi-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 13px; }
.kpi-card, .panel { border: 1px solid var(--line); border-radius: 9px; background: white; box-shadow: 0 2px 7px #1d355708; }
.kpi-card { padding: 17px; }
.kpi-top { display: flex; align-items: center; justify-content: space-between; color: #65778b; font-size: 11px; }
.kpi-icon { width: 30px; height: 30px; display: grid; place-items: center; border-radius: 8px; background: #eef4fc; font-size: 16px; }
.kpi-icon.green { background: #e8f7ef; }.kpi-icon.orange { background: #fff3e5; }.kpi-icon.purple { background: #f2edff; }
.kpi-value { margin: 14px 0 9px; color: #203851; font-size: 27px; font-weight: 750; letter-spacing: -.6px; }
.kpi-foot { display: flex; flex-wrap: wrap; gap: 6px; font-size: 9px; color: #8a98a8; }
.kpi-foot strong { color: #168b59; }.kpi-foot strong.orange { color: #d58a27; }.kpi-foot strong.purple { color: #7959bd; }
.chart-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-top: 15px; }
.panel { padding: 18px; margin-top: 14px; }
.chart-grid .panel { margin-top: 0; min-height: 220px; }
.panel-heading { margin-bottom: 16px; }
.panel-heading h3 { margin: 0 0 5px; color: #263d55; font-size: 13px; font-weight: 700; }
.donut-area { display: flex; align-items: center; justify-content: space-around; gap: 18px; }
.donut { width: 130px; height: 130px; flex: 0 0 130px; display: grid; place-items: center; border-radius: 50%; background: conic-gradient(#16a36a 0 78%, #e05252 78% 88%, #e9a23b 88% 96%, #7892ad 96% 100%); }
.donut-center { width: 88px; height: 88px; display: flex; flex-direction: column; align-items: center; justify-content: center; border-radius: 50%; background: white; }
.donut-center strong { color: #203851; font-size: 20px; }.donut-center span { color: #8290a0; font-size: 9px; }
.legend { flex: 1; display: grid; gap: 13px; }
.legend > div { display: grid; grid-template-columns: 9px 1fr auto; align-items: center; gap: 8px; color: #64758a; font-size: 10px; }
.legend strong { color: #354a60; }
.legend-dot { width: 8px; height: 8px; border-radius: 50%; }
.severity-chart { display: grid; gap: 20px; padding: 12px 3px; }
.bar-row { display: grid; grid-template-columns: 62px 1fr 23px; align-items: center; gap: 10px; color: #62748a; font-size: 10px; }
.bar-row strong { text-align: right; color: #354a60; }
.bar-track { height: 10px; overflow: hidden; border-radius: 10px; background: #edf1f5; }
.bar-fill { height: 100%; border-radius: 10px; }
.chart-note { margin-top: 4px; color: #8b99a8; font-size: 9px; }
.table-panel { padding-bottom: 8px; }
.table-scroll { width: 100%; overflow-x: auto; }
table { width: 100%; border-collapse: collapse; text-align: left; white-space: nowrap; }
th { padding: 10px 9px; background: #f8fafc; color: #8492a2; font-size: 9px; font-weight: 700; text-transform: uppercase; letter-spacing: .5px; }
td { padding: 12px 9px; border-bottom: 1px solid #edf1f5; color: #52667b; font-size: 10px; }
tbody tr:last-child td { border-bottom: 0; }
.record-id { color: #286ca8; font-weight: 650; }
.pill { display: inline-block; padding: 5px 8px; border-radius: 20px; font-size: 9px; font-weight: 650; }
.pill.critical, .pill.fail { background: #fff0ef; color: #c9443e; }
.pill.major, .pill.progress { background: #fff4e6; color: #bd7923; }
.pill.minor { background: #edf5ff; color: #3877b5; }
.pill.open { background: #fff0ef; color: #c9443e; }
.pill.pass { background: #e9f7ef; color: #168451; }
.dashboard-footer { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 22px; color: #8c99a8; font-size: 9px; }
.footer-right { margin-left: auto; }
@media (max-width: 1050px) {
    .qms-sidebar { width: 190px; flex-basis: 190px; }
    .qms-main { padding: 22px 18px; }
    .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 700px) {
    .qms-dashboard { display: block; }
    .qms-sidebar { width: 100%; min-height: auto; padding: 13px; }
    .brand { padding-bottom: 10px; }
    .qms-sidebar nav { display: flex; overflow-x: auto; }
    .qms-sidebar nav a { white-space: nowrap; }
    .nav-heading, .sidebar-bottom { display: none; }
    .qms-main { padding: 20px 13px; }
    .chart-grid { grid-template-columns: 1fr; }
    .topbar { align-items: flex-start; }
    .top-actions { gap: 7px; }
    .live-indicator { display: none; }
    .welcome-row { align-items: flex-start; }
    .kpi-grid { gap: 9px; }
    .kpi-card { padding: 12px; }
    .kpi-value { font-size: 22px; }
}
</style>
