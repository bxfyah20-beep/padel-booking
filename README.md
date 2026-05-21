# -<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بادل بوك — حجز الملاعب</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
        import { getDatabase, ref, set, onValue, remove, get } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

        const firebaseConfig = {
            apiKey: "AIzaSyAm0Xke4yTkzOqsr9h8e_zCrMeNqukWvNU",
            authDomain: "padel-dd35d.firebaseapp.com",
            databaseURL: "https://padel-dd35d-default-rtdb.firebaseio.com",
            projectId: "padel-dd35d",
            storageBucket: "padel-dd35d.firebasestorage.app",
            messagingSenderId: "412521613204",
            appId: "1:412521613204:web:dea88db49a3787ad087181"
        };

        const app = initializeApp(firebaseConfig);
        const db = getDatabase(app);

        let currentCourt = 1;
        let selectedTime = null;
        const ADMIN_PIN = "1234";

        const timeslots = [
            { time: "04:00 م — 05:00 م", duration: "60 دقيقة" },
            { time: "05:00 م — 06:00 م", duration: "60 دقيقة" },
            { time: "06:00 م — 07:00 م", duration: "60 دقيقة" },
            { time: "07:00 م — 08:00 م", duration: "60 دقيقة" },
            { time: "08:00 م — 09:00 م", duration: "60 دقيقة" },
            { time: "09:00 م — 10:00 م", duration: "60 دقيقة" },
            { time: "10:00 م — 11:00 م", duration: "60 دقيقة" },
            { time: "11:00 م — 12:00 ص", duration: "60 دقيقة" },
        ];

        function todayKey() {
            const d = new Date();
            return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
        }

        function bookingRef(court, timeSlot) {
            const safeTime = timeSlot.replace(/[^a-zA-Z0-9\u0600-\u06FF]/g, '_');
            return ref(db, `bookings/${todayKey()}/court${court}/${safeTime}`);
        }

        function allBookingsRef() {
            return ref(db, `bookings/${todayKey()}`);
        }

        let allBookings = {};

        function startListening() {
            onValue(allBookingsRef(), (snapshot) => {
                allBookings = snapshot.val() || {};
                renderSlots();
                if (document.getElementById('admin-panel').style.display === 'block') {
                    renderAdmin();
                }
            });
        }

        function init() {
            const days = ['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس','الجمعة','السبت'];
            const months = ['يناير','فبراير','مارس','أبريل','مايو','يونيو','يوليو','أغسطس','سبتمبر','أكتوبر','نوفمبر','ديسمبر'];
            const now = new Date();
            document.getElementById('today-date').textContent =
                `${days[now.getDay()]}، ${now.getDate()} ${months[now.getMonth()]} ${now.getFullYear()}`;
            startListening();
            scheduleMidnightReset();
        }

        function scheduleMidnightReset() {
            const now = new Date();
            const midnight = new Date(now);
            midnight.setHours(24, 0, 10, 0);
            const msUntilMidnight = midnight - now;
            setTimeout(() => { location.reload(); }, msUntilMidnight);
        }

        function renderSlots() {
            const container = document.getElementById('slots-container');
            container.innerHTML = '';
            const courtKey = `court${currentCourt}`;
            const courtData = allBookings[courtKey] || {};
            const bookedCount = Object.keys(courtData).length;
            const available = timeslots.length - bookedCount;
            document.getElementById('stat-available').textContent = available;
            document.getElementById('stat-booked').textContent = bookedCount;
            timeslots.forEach(slot => {
                const safeTime = slot.time.replace(/[^a-zA-Z0-9\u0600-\u06FF]/g, '_');
                const isBooked = !!courtData[safeTime];
                const card = document.createElement('div');
                card.className = `slot-card ${isBooked ? 'slot-booked' : ''}`;
                card.innerHTML = `
                    <div>
                        <div class="slot-time">${slot.time}</div>
                        <div class="slot-duration">${slot.duration}</div>
                    </div>
                    <div class="slot-action">
                        <span class="slot-badge ${isBooked ? 'badge-booked' : 'badge-available'}">
                            ${isBooked ? 'محجوز' : 'متاح'}
                        </span>
                        ${!isBooked ? '<span class="slot-icon">+</span>' : ''}
                    </div>
                `;
                if (!isBooked) card.onclick = () => openBookingModal(slot.time);
                container.appendChild(card);
            });
        }

        function switchCourt(n) {
            currentCourt = n;
            document.getElementById('tab1').className = `court-tab ${n===1?'active':''}`;
            document.getElementById('tab2').className = `court-tab ${n===2?'active':''}`;
            renderSlots();
        }
        window.switchCourt = switchCourt;

        function openBookingModal(time) {
            selectedTime = time;
            document.getElementById('selected-time-text').textContent = time;
            document.getElementById('selected-court-text').textContent = `ملعب ${currentCourt}`;
            document.getElementById('name-input').value = '';
            document.getElementById('phone-input').value = '';
            document.getElementById('badge-input').value = '';
            document.getElementById('booking-modal').classList.add('open');
        }

        async function confirmBooking() {
            const name  = document.getElementById('name-input').value.trim();
            const phone = document.getElementById('phone-input').value.trim();
            const badge = document.getElementById('badge-input').value.trim();
            if (!name)  { showToast('❌ أدخل الاسم', true); return; }
            if (phone.length < 9) { showToast('❌ رقم الجوال غير صحيح', true); return; }
            if (!badge) { showToast('❌ أدخل رقم الشارة', true); return; }
            const btn = document.querySelector('#booking-modal .btn-confirm');
            btn.textContent = '⏳ جاري الحجز...';
            btn.disabled = true;
            try {
                const bRef = bookingRef(currentCourt, selectedTime);
                const snap = await get(bRef);
                if (snap.exists()) {
                    showToast('❌ هذه الفترة محجوزة للتو!', true);
                } else {
                    await set(bRef, { name, phone, badge, time: selectedTime, court: currentCourt, createdAt: Date.now() });
                    closeModal('booking-modal');
                    showToast('✓ تم الحجز بنجاح!');
                }
            } catch(e) {
                showToast('❌ خطأ في الاتصال بالخادم', true);
            }
            btn.textContent = '✓ تأكيد الحجز';
            btn.disabled = false;
        }
        window.confirmBooking = confirmBooking;

        function openPinModal() {
            document.getElementById('pin-input').value = '';
            document.getElementById('pin-modal').classList.add('open');
            setTimeout(() => document.getElementById('pin-input').focus(), 300);
        }
        window.openPinModal = openPinModal;

        function verifyAdmin() {
            const pin = document.getElementById('pin-input').value;
            if (pin === ADMIN_PIN) {
                closeModal('pin-modal');
                document.getElementById('user-panel').style.display = 'none';
                document.getElementById('admin-panel').style.display = 'block';
                renderAdmin();
            } else {
                showToast('❌ رمز الدخول خاطئ', true);
                document.getElementById('pin-input').value = '';
            }
        }
        window.verifyAdmin = verifyAdmin;

        function closeAdmin() {
            document.getElementById('admin-panel').style.display = 'none';
            document.getElementById('user-panel').style.display = 'block';
        }
        window.closeAdmin = closeAdmin;

        function renderAdmin() {
            let c1 = 0, c2 = 0, items = [];
            ['court1','court2'].forEach((ck, ci) => {
                const cData = allBookings[ck] || {};
                Object.entries(cData).forEach(([key, b]) => {
                    if (ci === 0) c1++; else c2++;
                    items.push({ ...b, courtNum: ci+1, key });
                });
            });
            items.sort((a,b) => (a.time > b.time ? 1 : -1));
            document.getElementById('a-stat-total').textContent = c1 + c2;
            document.getElementById('a-stat-c1').textContent = c1;
            document.getElementById('a-stat-c2').textContent = c2;
            const list = document.getElementById('admin-list');
            list.innerHTML = '';
            if (items.length === 0) {
                list.innerHTML = `<div class="empty-state"><div class="empty-icon">📋</div><div class="empty-text">لا توجد حجوزات اليوم</div></div>`;
                return;
            }
            items.forEach((b) => {
                const div = document.createElement('div');
                div.className = 'booking-item';
                div.innerHTML = `
                    <div class="booking-info">
                        <div class="booking-court">ملعب ${b.courtNum}</div>
                        <div class="booking-time">${b.time}</div>
                        <div class="booking-name">👤 ${b.name}</div>
                        <div class="booking-meta">📱 ${b.phone} &nbsp;|&nbsp; 🪪 Badge: ${b.badge}</div>
                    </div>
                    <button class="btn-delete" data-court="${b.courtNum}" data-key="${b.key}">إلغاء</button>
                `;
                list.appendChild(div);
            });
            document.querySelectorAll('.btn-delete').forEach(btn => {
                btn.onclick = () => cancelBooking(btn.dataset.court, btn.dataset.key);
            });
        }

        async function cancelBooking(courtNum, key) {
            if (!confirm('إلغاء هذا الحجز؟')) return;
            try {
                await remove(ref(db, `bookings/${todayKey()}/court${courtNum}/${key}`));
                showToast('تم إلغاء الحجز');
            } catch(e) {
                showToast('❌ خطأ في الحذف', true);
            }
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove('open');
        }
        window.closeModal = closeModal;

        let toastTimer;
        function showToast(msg, isError = false) {
            const t = document.getElementById('toast');
            t.textContent = msg;
            t.style.background = isError ? 'var(--red)' : 'var(--green)';
            t.style.color = isError ? 'white' : 'var(--dark)';
            t.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => t.classList.remove('show'), 2800);
        }

        document.addEventListener('DOMContentLoaded', () => {
            document.querySelectorAll('.modal-overlay').forEach(overlay => {
                overlay.addEventListener('click', e => {
                    if (e.target === overlay) overlay.classList.remove('open');
                });
            });
            init();
        });
    </script>

    <style>
        :root {
            --green: #00E676; --green-dim: #00C853; --dark: #0A0F0A;
            --surface: #111811; --card: #182018; --border: #1e2e1e;
            --text: #E8F5E9; --muted: #4a6a4a; --red: #FF5252;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: 'Cairo', sans-serif; background: var(--dark); color: var(--text); min-height: 100vh; overflow-x: hidden; }
        body::before { content: ''; position: fixed; inset: 0; background-image: linear-gradient(rgba(0,230,118,0.03) 1px, transparent 1px), linear-gradient(90deg, rgba(0,230,118,0.03) 1px, transparent 1px); background-size: 40px 40px; pointer-events: none; z-index: 0; }
        header { position: relative; padding: 28px 24px 20px; border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: center; z-index: 10; }
        .logo { text-align: center; }
        .logo-tag { font-size: 10px; font-weight: 300; letter-spacing: 4px; color: var(--green); margin-bottom: 4px; }
        .logo-title { font-size: 28px; font-weight: 900; color: var(--text); line-height: 1; }
        .logo-title span { color: var(--green); }
        .admin-btn { position: absolute; left: 20px; top: 50%; transform: translateY(-50%); background: var(--card); border: 1px solid var(--border); color: var(--muted); padding: 8px 12px; border-radius: 8px; cursor: pointer; font-size: 16px; transition: all 0.2s; }
        .date-bar { display: flex; align-items: center; justify-content: center; gap: 10px; padding: 14px 24px; border-bottom: 1px solid var(--border); z-index: 10; position: relative; }
        .date-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); animation: pulse 2s infinite; }
        @keyframes pulse { 0%, 100% { box-shadow: 0 0 0 0 rgba(0,230,118,0.4); } 50% { box-shadow: 0 0 0 6px rgba(0,230,118,0); } }
        .date-text { font-size: 13px; color: var(--muted); font-weight: 600; letter-spacing: 1px; }
        .container { max-width: 580px; margin: 0 auto; padding: 24px 16px; position: relative; z-index: 10; }
        .court-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 28px; background: var(--surface); padding: 6px; border-radius: 12px; border: 1px solid var(--border); }
        .court-tab { padding: 12px; text-align: center; border-radius: 8px; cursor: pointer; font-family: 'Cairo', sans-serif; font-size: 15px; font-weight: 700; color: var(--muted); transition: all 0.25s ease; border: none; background: transparent; }
        .court-tab.active { background: var(--green); color: var(--dark); }
        .stats-row { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; margin-bottom: 24px; }
        .stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 12px; text-align: center; }
        .stat-num { font-size: 22px; font-weight: 900; color: var(--green); }
        .stat-label { font-size: 11px; color: var(--muted); margin-top: 2px; font-weight: 600; }
        .section-label { font-size: 11px; letter-spacing: 3px; color: var(--muted); font-weight: 600; margin-bottom: 14px; }
        .slots-grid { display: flex; flex-direction: column; gap: 8px; }
        .slot-card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 16px 20px; display: flex; align-items: center; justify-content: space-between; cursor: pointer; transition: all 0.2s ease; position: relative; overflow: hidden; }
        .slot-card::before { content: ''; position: absolute; right: 0; top: 0; bottom: 0; width: 3px; background: var(--green); border-radius: 0 12px 12px 0; transform: scaleY(0); transition: transform 0.2s; }
        .slot-card:hover:not(.slot-booked) { border-color: var(--green); background: rgba(0,230,118,0.05); transform: translateX(-3px); }
        .slot-card:hover:not(.slot-booked)::before { transform: scaleY(1); }
        .slot-card.slot-booked { opacity: 0.45; cursor: not-allowed; }
        .slot-time { font-size: 17px; font-weight: 700; color: var(--text); }
        .slot-duration { font-size: 11px; color: var(--muted); margin-top: 2px; font-weight: 600; }
        .slot-action { display: flex; align-items: center; gap: 8px; }
        .slot-badge { padding: 5px 14px; border-radius: 20px; font-size: 12px; font-weight: 700; }
        .badge-available { background: rgba(0,230,118,0.12); color: var(--green); border: 1px solid rgba(0,230,118,0.3); }
        .badge-booked { background: rgba(255,82,82,0.12); color: var(--red); border: 1px solid rgba(255,82,82,0.2); }
        .slot-icon { font-size: 18px; }
        .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.8); backdrop-filter: blur(4px); z-index: 100; align-items: flex-end; justify-content: center; }
        .modal-overlay.open { display: flex; animation: fadeIn 0.2s ease; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .modal-box { background: var(--surface); border: 1px solid var(--border); border-bottom: none; border-radius: 20px 20px 0 0; width: 100%; max-width: 580px; padding: 28px 24px 40px; animation: slideUp 0.3s cubic-bezier(0.34,1.56,0.64,1); }
        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
        .modal-handle { width: 40px; height: 4px; background: var(--border); border-radius: 2px; margin: 0 auto 20px; }
        .modal-title { font-size: 20px; font-weight: 900; margin-bottom: 6px; }
        .modal-subtitle { font-size: 13px; color: var(--muted); margin-bottom: 24px; font-weight: 600; }
        .selected-slot-display { background: rgba(0,230,118,0.08); border: 1px solid rgba(0,230,118,0.25); border-radius: 10px; padding: 14px 16px; margin-bottom: 20px; display: flex; align-items: center; gap: 12px; }
        .selected-slot-icon { font-size: 22px; }
        .selected-slot-time { font-size: 16px; font-weight: 700; color: var(--green); }
        .selected-slot-court { font-size: 12px; color: var(--muted); font-weight: 600; margin-top: 2px; }
        .input-group { margin-bottom: 14px; }
        .input-label { font-size: 12px; font-weight: 700; color: var(--muted); letter-spacing: 1px; margin-bottom: 8px; display: block; }
        .modal-input { width: 100%; padding: 14px 16px; background: var(--card); border: 1px solid var(--border); border-radius: 10px; color: var(--text); font-family: 'Cairo', sans-serif; font-size: 16px; font-weight: 600; outline: none; transition: border-color 0.2s; }
        .modal-input:focus { border-color: var(--green); }
        .modal-input::placeholder { color: var(--muted); }
        .modal-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px; }
        .btn-confirm { padding: 14px; background: var(--green); color: var(--dark); border: none; border-radius: 10px; font-family: 'Cairo', sans-serif; font-size: 15px; font-weight: 900; cursor: pointer; transition: all 0.2s; }
        .btn-confirm:disabled { opacity: 0.6; cursor: not-allowed; }
        .btn-cancel-modal { padding: 14px; background: var(--card); color: var(--muted); border: 1px solid var(--border); border-radius: 10px; font-family: 'Cairo', sans-serif; font-size: 15px; font-weight: 700; cursor: pointer; }
        #admin-panel { display: none; }
        .admin-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 24px; }
        .admin-title { font-size: 20px; font-weight: 900; }
        .btn-back { padding: 8px 18px; background: var(--card); color: var(--text); border: 1px solid var(--border); border-radius: 8px; cursor: pointer; font-family: 'Cairo', sans-serif; font-size: 14px; font-weight: 700; }
        .admin-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 24px; }
        .admin-stat { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 14px; text-align: center; }
        .admin-stat-num { font-size: 24px; font-weight: 900; color: var(--green); }
        .admin-stat-label { font-size: 11px; color: var(--muted); font-weight: 600; margin-top: 2px; }
        .booking-item { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 16px 18px; margin-bottom: 10px; display: flex; align-items: center; justify-content: space-between; gap: 12px; }
        .booking-info { flex: 1; }
        .booking-court { font-size: 11px; font-weight: 700; color: var(--green); letter-spacing: 1px; margin-bottom: 4px; }
        .booking-time { font-size: 16px; font-weight: 700; }
        .booking-name { font-size: 14px; font-weight: 700; color: var(--text); margin-top: 4px; }
        .booking-meta { font-size: 12px; color: var(--muted); margin-top: 4px; font-weight: 600; }
        .btn-delete { background: rgba(255,82,82,0.1); border: 1px solid rgba(255,82,82,0.2); color: var(--red); padding: 8px 14px; border-radius: 8px; cursor: pointer; font-family: 'Cairo', sans-serif; font-size: 13px; font-weight: 700; white-space: nowrap; }
        .empty-state { text-align: center; padding: 60px 20px; color: var(--muted); }
        .empty-icon { font-size: 48px; margin-bottom: 12px; }
        .empty-text { font-size: 16px; font-weight: 700; }
        #pin-modal .modal-box { border-radius: 20px; max-width: 360px; margin: auto; border-bottom: 1px solid var(--border); }
        #pin-modal { align-items: center; }
        .toast { position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%) translateY(80px); background: var(--green); color: var(--dark); padding: 12px 28px; border-radius: 100px; font-weight: 900; font-size: 15px; z-index: 999; transition: transform 0.35s cubic-bezier(0.34,1.56,0.64,1); white-space: nowrap; }
        .toast.show { transform: translateX(-50%) translateY(0); }
        @media (max-width: 400px) { .logo-title { font-size: 22px; } .slot-time { font-size: 15px; } }
    </style>
</head>
<body>
    <header>
        <button class="admin-btn" onclick="openPinModal()">🔒</button>
        <div class="logo">
            <div class="logo-tag">منصة</div>
            <div class="logo-title">بادل <span>بوك</span></div>
        </div>
    </header>

    <div class="date-bar">
        <div class="date-dot"></div>
        <div class="date-text" id="today-date">اليوم</div>
    </div>

    <div id="user-panel">
        <div class="container">
            <div class="court-tabs">
                <button class="court-tab active" id="tab1" onclick="switchCourt(1)">🏟️ ملعب ١</button>
                <button class="court-tab" id="tab2" onclick="switchCourt(2)">🏟️ ملعب ٢</button>
            </div>
            <div class="stats-row">
                <div class="stat-card"><div class="stat-num" id="stat-available">—</div><div class="stat-label">متاح</div></div>
                <div class="stat-card"><div class="stat-num" id="stat-booked">—</div><div class="stat-label">محجوز</div></div>
                <div class="stat-card"><div class="stat-num">8</div><div class="stat-label">إجمالي</div></div>
            </div>
            <div class="section-label">الفترات الزمنية</div>
            <div class="slots-grid" id="slots-container">
                <div style="text-align:center;padding:40px;color:var(--muted)">⏳ جاري الاتصال...</div>
            </div>
        </div>
    </div>

    <div id="admin-panel">
        <div class="container">
            <div class="admin-header">
                <div class="admin-title">لوحة الإدارة</div>
                <button class="btn-back" onclick="closeAdmin()">← خروج</button>
            </div>
            <div class="admin-stats">
                <div class="admin-stat"><div class="admin-stat-num" id="a-stat-total">0</div><div class="admin-stat-label">حجوزات</div></div>
                <div class="admin-stat"><div class="admin-stat-num" id="a-stat-c1">0</div><div class="admin-stat-label">ملعب ١</div></div>
                <div class="admin-stat"><div class="admin-stat-num" id="a-stat-c2">0</div><div class="admin-stat-label">ملعب ٢</div></div>
            </div>
            <div class="section-label">قائمة الحجوزات</div>
            <div id="admin-list"></div>
        </div>
    </div>

    <div class="modal-overlay" id="booking-modal">
        <div class="modal-box">
            <div class="modal-handle"></div>
            <div class="modal-title">تأكيد الحجز</div>
            <div class="modal-subtitle">أدخل بياناتك لإتمام الحجز</div>
            <div class="selected-slot-display">
                <div class="selected-slot-icon">🕐</div>
                <div>
                    <div class="selected-slot-time" id="selected-time-text">—</div>
                    <div class="selected-slot-court" id="selected-court-text">—</div>
                </div>
            </div>
            <div class="input-group">
                <label class="input-label">الاسم</label>
                <input class="modal-input" type="text" id="name-input" placeholder="الاسم الكامل">
            </div>
            <div class="input-group">
                <label class="input-label">رقم الجوال</label>
                <input class="modal-input" type="tel" id="phone-input" placeholder="05XXXXXXXX" maxlength="10">
            </div>
            <div class="input-group">
                <label class="input-label">Badge Number</label>
                <input class="modal-input" type="text" id="badge-input" placeholder="رقم الشارة">
            </div>
            <div class="modal-actions">
                <button class="btn-confirm" onclick="confirmBooking()">✓ تأكيد الحجز</button>
                <button class="btn-cancel-modal" onclick="closeModal('booking-modal')">إلغاء</button>
            </div>
        </div>
    </div>

    <div class="modal-overlay" id="pin-modal">
        <div class="modal-box">
            <div class="modal-handle"></div>
            <div class="modal-title">دخول الإدارة</div>
            <div class="modal-subtitle">أدخل رمز الدخول</div>
            <div class="input-group">
                <label class="input-label">رمز الدخول</label>
                <input class="modal-input" type="password" id="pin-input" placeholder="••••" maxlength="6"
                    onkeydown="if(event.key==='Enter') verifyAdmin()">
            </div>
            <div class="modal-actions">
                <button class="btn-confirm" onclick="verifyAdmin()">دخول</button>
                <button class="btn-cancel-modal" onclick="closeModal('pin-modal')">إلغاء</button>
            </div>
        </div>
    </div>

    <div class="toast" id="toast"></div>
</body>
</html>
