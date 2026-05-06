<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>POAC Business Management</title>
  <!-- CSS Frameworks -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/fullcalendar@6.1.8/index.global.min.css" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/fullcalendar@6.1.8/index.global.min.js"></script>
  <style>
    :root {
      --primary-color: #2563eb;
      --secondary-color: #64748b;
      --accent-color: #f59e0b;
      --body-bg: #f1f5f9;
      --card-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
    }

    body { 
      background-color: var(--body-bg); 
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      color: #1e293b;
      font-size: 0.95rem;
    }

    /* Sidebar */
    .sidebar { min-height: 100vh; background: #0f172a; color: white; padding: 24px 0; position: sticky; top: 0; }
    .sidebar-brand { padding: 0 24px 24px; border-bottom: 1px solid #1e293b; margin-bottom: 24px; }

    .nav-link { 
      color: #94a3b8; border-radius: 8px; margin: 4px 16px; padding: 10px 16px;
      transition: all 0.2s; border: none; background: transparent; text-align: left; 
      display: flex; align-items: center; gap: 12px; font-weight: 500;
    }
    .nav-link:hover { background: rgba(255,255,255,0.05); color: white; }
    .nav-link.active { background: var(--primary-color); color: white; box-shadow: 0 4px 6px -1px rgba(37, 99, 235, 0.2); }

    /* Main Content */
    .main-container { padding: 32px; }
    .section-header { margin-bottom: 24px; }

    .card { border: 1px solid #e2e8f0; border-radius: 16px; box-shadow: var(--card-shadow); margin-bottom: 24px; overflow: hidden; background: white; }
    .card-header { background: white; border-bottom: 1px solid #f1f5f9; padding: 20px 24px; font-weight: 600; display: flex; justify-content: space-between; align-items: center; }

    /* Badges & Tables */
    .divisi-badge { padding: 4px 10px; font-size: 0.75rem; font-weight: 600; border-radius: 6px; }
    .table thead th { background: #f8fafc; text-transform: uppercase; font-size: 0.75rem; letter-spacing: 0.05em; color: #64748b; padding: 16px 24px; }
    
    /* Organizing Styles */
    .sdm-card { border: 1px solid #e2e8f0; border-radius: 12px; padding: 15px; margin-bottom: 12px; cursor: grab; background: white; transition: 0.2s; }
    .sdm-card:hover { transform: translateY(-2px); box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); }
    .drop-zone { border: 2px dashed #cbd5e1; border-radius: 12px; min-height: 80px; padding: 10px; display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
    .drop-zone.drag-over { background: #eff6ff; border-color: var(--primary-color); }
    .assigned-staff { background: #f1f5f9; border-radius: 20px; padding: 4px 12px; font-size: 0.75rem; display: flex; align-items: center; gap: 6px; border: 1px solid #e2e8f0; }

    /* Controlling Styles */
    .metric-slider { height: 6px; }
    .performance-card { border-left: 4px solid #10b981; }
    .rating-label { font-size: 0.7rem; font-weight: 700; color: #64748b; margin-top: 8px; display: block; }
    
    #loader { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: white; display: flex; justify-content: center; align-items: center; z-index: 9999; }
    #calendar-container { background: white; padding: 20px; border-radius: 16px; border: 1px solid #e2e8f0; }

    /* Custom Datalist / Select Styling */
    .datalist-input-group { position: relative; }
  </style>
</head>
<body>

<div id="loader"><div class="spinner-border text-primary" role="status"></div></div>

<!-- Modal Control Evaluation -->
<div class="modal fade" id="evalModal" tabindex="-1" aria-hidden="true">
  <div class="modal-dialog modal-lg modal-dialog-centered">
    <div class="modal-content border-0 shadow-lg" style="border-radius: 20px;">
      <div class="modal-header border-0 px-4 pt-4">
        <h5 class="fw-bold">Evaluasi Kinerja SDM & Output</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body p-4">
        <div id="eval-target-info" class="mb-4 p-3 bg-light rounded-3"></div>
        <form id="evalForm">
            <input type="hidden" id="eval-agenda-idx">
            <input type="hidden" id="eval-sdm-id">
            <div class="row g-4">
                <div class="col-md-6">
                    <h6 class="fw-bold text-primary mb-3">Aspek Kompetensi & Mental</h6>
                    <div class="mb-3">
                        <label class="form-label small fw-bold">Motivasi (Semangat & Inisiatif)</label>
                        <input type="range" class="form-range" id="eval-motivasi" min="0" max="100">
                    </div>
                    <div class="mb-3">
                        <label class="form-label small fw-bold">Kemampuan (Skill & Eksekusi)</label>
                        <input type="range" class="form-range" id="eval-kemampuan" min="0" max="100">
                    </div>
                    <div class="mb-3">
                        <label class="form-label small fw-bold">Pengetahuan (Pemahaman Tugas)</label>
                        <input type="range" class="form-range" id="eval-pengetahuan" min="0" max="100">
                    </div>
                </div>
                <div class="col-md-6">
                    <h6 class="fw-bold text-success mb-3">Evaluasi Output</h6>
                    <div class="mb-3">
                        <label class="form-label small fw-bold">Penilaian Proses Kerja</label>
                        <textarea class="form-control" id="eval-proses" rows="2" placeholder="Bagaimana cara mereka bekerja?"></textarea>
                    </div>
                    <div class="mb-3">
                        <label class="form-label small fw-bold">Penilaian Hasil Akhir</label>
                        <textarea class="form-control" id="eval-hasil" rows="2" placeholder="Apakah target tercapai sempurna?"></textarea>
                    </div>
                    <div class="mb-3">
                        <label class="form-label small fw-bold">Progress Tugas Keseluruhan (%)</label>
                        <input type="number" class="form-control" id="eval-progress-val" min="0" max="100">
                    </div>
                </div>
            </div>
        </form>
      </div>
      <div class="modal-footer border-0 p-4 pt-0">
        <button type="button" class="btn btn-primary w-100 fw-bold py-2" onclick="saveEvaluation()">Simpan Evaluasi Controlling</button>
      </div>
    </div>
  </div>
</div>

<!-- Modal Planning dengan Fitur Ketik Divisi Baru -->
<div class="modal fade" id="planningModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered">
      <div class="modal-content border-0 shadow-lg" style="border-radius: 20px;">
        <div class="modal-header border-0 pb-0 px-4 pt-4"><h5 class="fw-bold">Buat Rencana Strategis</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
        <div class="modal-body p-4">
          <form id="planningForm">
            <div class="row g-3">
              <div class="col-12">
                <label class="form-label small fw-bold text-secondary text-uppercase">Divisi</label>
                <div class="datalist-input-group">
                    <input list="divisi-options" class="form-control" id="plan-divisi" placeholder="Pilih atau ketik divisi baru...">
                    <datalist id="divisi-options">
                        <!-- Opsi akan diisi otomatis dari JS -->
                    </datalist>
                    <div class="form-text mt-1" style="font-size: 0.75rem;">*Ketik nama baru untuk menambahkan divisi ke database.</div>
                </div>
              </div>
              <div class="col-12"><label class="form-label small fw-bold text-secondary text-uppercase">Target Utama</label><input type="text" class="form-control" id="plan-target" required></div>
              <div class="col-12"><label class="form-label small fw-bold text-secondary text-uppercase">Deskripsi</label><textarea class="form-control" id="plan-todo" rows="2"></textarea></div>
              <div class="col-12"><label class="form-label small fw-bold text-secondary text-uppercase">Anggaran</label><input type="number" class="form-control" id="plan-budget"></div>
              <div class="col-6"><label class="form-label small fw-bold text-secondary text-uppercase">Tgl Mulai</label><input type="date" class="form-control" id="plan-date-start"></div>
              <div class="col-6"><label class="form-label small fw-bold text-secondary text-uppercase">Tgl Selesai</label><input type="date" class="form-control" id="plan-date-end"></div>
              <div class="col-6"><label class="form-label small fw-bold text-secondary text-uppercase">Jam Mulai</label><input type="time" class="form-control" id="plan-time-start"></div>
              <div class="col-6"><label class="form-label small fw-bold text-secondary text-uppercase">Jam Selesai</label><input type="time" class="form-control" id="plan-time-end"></div>
            </div>
          </form>
        </div>
        <div class="modal-footer border-0 p-4 pt-0"><button type="button" class="btn btn-primary w-100 fw-bold" onclick="submitPlanning()">Simpan Agenda</button></div>
      </div>
    </div>
</div>

<div class="container-fluid p-0">
  <div class="row g-0">
    <!-- Sidebar -->
    <nav class="col-md-2 sidebar d-none d-md-block">
      <div class="sidebar-brand text-center">
        <h5 class="fw-bold m-0 text-white">POAC SYSTEM</h5>
        <span class="badge bg-primary mt-2" style="font-size: 0.6rem;">POAC V3.1</span>
      </div>
      <div class="nav flex-column">
        <button class="nav-link active" onclick="showTab('planning')"><i class="bi bi-calendar4-week"></i> Planning</button>
        <button class="nav-link" onclick="showTab('organizing')"><i class="bi bi-people"></i> Organizing</button>
        <button class="nav-link" onclick="showTab('actuating')"><i class="bi bi-play-circle"></i> Actuating</button>
        <button class="nav-link" onclick="showTab('controlling')"><i class="bi bi-graph-up-arrow"></i> Controlling</button>
      </div>
    </nav>

    <!-- Main Content -->
    <main class="col-md-10 main-container">
      <div class="section-header">
        <h4 class="fw-bold mb-1" id="section-title">Planning</h4>
        <p class="text-secondary small" id="section-subtitle">Kelola rencana bisnis strategis Anda.</p>
      </div>

      <!-- Planning Content -->
      <div id="content-planning" class="poac-section">
        <div id="calendar-container" class="mb-4">
          <div class="d-flex justify-content-between mb-3 align-items-center">
            <h6 class="fw-bold m-0">Kalender Kerja</h6>
            <div class="btn-group btn-group-sm">
              <button class="btn btn-outline-primary" onclick="calendar.changeView('dayGridMonth')">Bulan</button>
              <button class="btn btn-outline-primary" onclick="calendar.changeView('timeGridWeek')">Minggu</button>
            </div>
          </div>
          <div id="calendar"></div>
        </div>
        <div class="card">
          <div class="card-header">AGENDA KERJA <button class="btn btn-primary btn-sm shadow-sm fw-bold" onclick="planModal.show()">+ Tambah Agenda</button></div>
          <div class="table-responsive"><table class="table mb-0"><thead><tr><th>Divisi</th><th>Target</th><th>Anggaran</th><th>Jadwal</th></tr></thead><tbody id="table-planning"></tbody></table></div>
        </div>
      </div>

      <!-- Organizing Content -->
      <div id="content-organizing" class="poac-section d-none">
        <div class="row g-4">
            <div class="col-md-4">
                <div class="card h-100">
                    <div class="card-header">DATABASE SDM</div>
                    <div class="card-body" id="sdm-list"></div>
                </div>
            </div>
            <div class="col-md-8">
                <div class="card h-100">
                    <div class="card-header">PENUGASAN TIM</div>
                    <div class="card-body" id="organizing-agendas"></div>
                </div>
            </div>
        </div>
      </div>

      <!-- Actuating Content -->
      <div id="content-actuating" class="poac-section d-none">
        <div class="card">
          <div class="card-header">DAFTAR PENGARAHAN SDM (ACTUATING)</div>
          <div class="card-body p-0" id="actuating-list"></div>
        </div>
      </div>

      <!-- Controlling Content -->
      <div id="content-controlling" class="poac-section d-none">
        <div class="row g-4" id="controlling-container">
            <!-- Rendered by JS -->
        </div>
      </div>
    </main>
  </div>
</div>

<script>
  let rawData = {
    planning: [],
    organizing: { assignments: {} },
    sdm: [
      {id: '1', nama: 'Budi Santoso', umur: 28, gender: 'Laki-laki'},
      {id: '2', nama: 'Siti Aminah', umur: 25, gender: 'Perempuan'}
    ],
    actuating: { briefing: {} },
    controlling: { 
        evaluations: {}, // key: agendaIdx-sdmId
        agendaProgress: {} // key: agendaIdx
    }
  };

  let listDivisi = ["Operasional", "Pemasaran", "Keuangan", "SDM"];
  let calendar = null;
  let planModal, evalModal;

  window.onload = function() {
    planModal = new bootstrap.Modal(document.getElementById('planningModal'));
    evalModal = new bootstrap.Modal(document.getElementById('evalModal'));
    initCalendar();
    updateDivisiDatalist();
    document.getElementById('loader').style.display = 'none';
  };

  function initCalendar() {
    calendar = new FullCalendar.Calendar(document.getElementById('calendar'), {
      initialView: 'dayGridMonth',
      locale: 'id',
      height: 400,
      events: []
    });
    calendar.render();
  }

  function showTab(tab) {
    document.querySelectorAll('.poac-section').forEach(el => el.classList.add('d-none'));
    document.querySelectorAll('.nav-link').forEach(el => el.classList.remove('active'));
    document.getElementById('content-' + tab).classList.remove('d-none');
    document.querySelector(`button[onclick="showTab('${tab}')"]`).classList.add('active');
    document.getElementById('section-title').innerText = tab.charAt(0).toUpperCase() + tab.slice(1);
    
    if(tab === 'organizing') renderOrganizing();
    if(tab === 'planning') { renderPlanning(); setTimeout(() => calendar.render(), 100); }
    if(tab === 'actuating') renderActuating();
    if(tab === 'controlling') renderControlling();
  }

  // Planning Logic
  function updateDivisiDatalist() {
    const datalist = document.getElementById('divisi-options');
    datalist.innerHTML = listDivisi.map(d => `<option value="${d}">`).join('');
  }

  function submitPlanning() {
    const divisiInput = document.getElementById('plan-divisi').value.trim();
    
    if(!divisiInput) {
        alert("Silakan isi divisi.");
        return;
    }

    // Jika user mengetik divisi baru yang belum ada di list, masukkan ke database listDivisi
    if(!listDivisi.includes(divisiInput)) {
        listDivisi.push(divisiInput);
        updateDivisiDatalist();
    }

    const p = [
      divisiInput,
      document.getElementById('plan-target').value,
      document.getElementById('plan-todo').value,
      document.getElementById('plan-budget').value,
      document.getElementById('plan-date-start').value,
      document.getElementById('plan-date-end').value,
      document.getElementById('plan-time-start').value,
      document.getElementById('plan-time-end').value
    ];
    
    rawData.planning.push(p);
    planModal.hide();
    document.getElementById('planningForm').reset();
    renderPlanning();
  }

  function renderPlanning() {
    const tbody = document.getElementById('table-planning');
    const events = [];
    tbody.innerHTML = rawData.planning.map((row, idx) => {
      events.push({ title: row[1], start: row[4], end: row[5] });
      return `<tr><td><span class="divisi-badge bg-light text-dark border">${row[0]}</span></td><td><b>${row[1]}</b></td><td>Rp ${parseInt(row[3]).toLocaleString('id-ID')}</td><td>${row[4]}</td></tr>`;
    }).join('');
    calendar.removeAllEvents();
    calendar.addEventSource(events);
  }

  // Organizing Logic
  function renderOrganizing() {
    document.getElementById('sdm-list').innerHTML = rawData.sdm.map(p => `
      <div class="sdm-card shadow-sm" draggable="true" ondragstart="event.dataTransfer.setData('sdmId','${p.id}')">
        <div class="fw-bold">${p.nama}</div><div class="small text-muted">${p.gender}</div>
      </div>
    `).join('');

    document.getElementById('organizing-agendas').innerHTML = rawData.planning.map((row, idx) => {
      const assigned = (rawData.organizing.assignments[idx] || []).map(sid => {
        const s = rawData.sdm.find(x => x.id == sid);
        return `<div class="assigned-staff">${s.nama} <i class="bi bi-x" onclick="removeAssigned(${idx},'${sid}')"></i></div>`;
      }).join('');
      return `
        <div class="mb-3">
          <div class="small fw-bold text-uppercase text-secondary">${row[1]} <span class="badge bg-light text-dark fw-normal border ms-1">${row[0]}</span></div>
          <div class="drop-zone" ondragover="event.preventDefault()" ondrop="dropSDM(event, ${idx})">${assigned || '<span class="m-auto text-muted small">Tarik SDM ke sini</span>'}</div>
        </div>
      `;
    }).join('');
  }

  function dropSDM(e, idx) {
    const sid = e.dataTransfer.getData('sdmId');
    if(!rawData.organizing.assignments[idx]) rawData.organizing.assignments[idx] = [];
    if(!rawData.organizing.assignments[idx].includes(sid)) {
        rawData.organizing.assignments[idx].push(sid);
        renderOrganizing();
    }
  }

  function removeAssigned(idx, sid) {
    rawData.organizing.assignments[idx] = rawData.organizing.assignments[idx].filter(id => id != sid);
    renderOrganizing();
  }

  // Actuating Logic
  function renderActuating() {
    const list = document.getElementById('actuating-list');
    list.innerHTML = rawData.planning.map((row, idx) => {
      const assigned = rawData.organizing.assignments[idx] || [];
      const staffHtml = assigned.map(sid => {
        const s = rawData.sdm.find(x => x.id == sid);
        const key = `${idx}-${sid}`;
        const done = rawData.actuating.briefing[key];
        return `
            <div class="d-flex justify-content-between p-3 border-bottom align-items-center">
                <span><i class="bi ${done ? 'bi-check-circle-fill text-success' : 'bi-circle text-muted'} me-2"></i> ${s.nama}</span>
                <div class="form-check form-switch">
                    <input class="form-check-input" type="checkbox" ${done?'checked':''} onchange="toggleBriefing(${idx}, '${sid}')">
                    <label class="small text-muted">${done ? 'Sudah Diarahkan' : 'Belum Diarahkan'}</label>
                </div>
            </div>
        `;
      }).join('');
      return `
        <div class="border-bottom">
            <div class="bg-light p-3 fw-bold">${row[1]} <span class="badge bg-white text-dark border fw-normal float-end">${row[0]}</span></div>
            ${staffHtml || '<div class="p-3 text-danger small">Belum ada tim penanggung jawab.</div>'}
        </div>
      `;
    }).join('');
  }

  function toggleBriefing(idx, sid) {
    const key = `${idx}-${sid}`;
    rawData.actuating.briefing[key] = !rawData.actuating.briefing[key];
    renderActuating();
  }

  // Controlling Logic
  function renderControlling() {
    const container = document.getElementById('controlling-container');
    container.innerHTML = rawData.planning.map((row, idx) => {
        const progress = rawData.controlling.agendaProgress[idx] || 0;
        const assigned = rawData.organizing.assignments[idx] || [];
        
        const staffMetrics = assigned.map(sid => {
            const s = rawData.sdm.find(x => x.id == sid);
            const eval = rawData.controlling.evaluations[`${idx}-${sid}`] || { mot: 0, kmp: 0, pgt: 0 };
            return `
                <div class="p-3 border rounded-3 mb-2 bg-white performance-card">
                    <div class="d-flex justify-content-between align-items-center mb-2">
                        <span class="fw-bold">${s.nama}</span>
                        <button class="btn btn-sm btn-outline-primary" onclick="openEvalModal(${idx}, '${sid}')">Evaluasi</button>
                    </div>
                    <div class="row g-2">
                        <div class="col-4">
                            <span class="rating-label">MOTIVASI</span>
                            <div class="progress metric-slider"><div class="progress-bar bg-warning" style="width:${eval.mot}%"></div></div>
                        </div>
                        <div class="col-4">
                            <span class="rating-label">KEMAMPUAN</span>
                            <div class="progress metric-slider"><div class="progress-bar bg-info" style="width:${eval.kmp}%"></div></div>
                        </div>
                        <div class="col-4">
                            <span class="rating-label">PENGETAHUAN</span>
                            <div class="progress metric-slider"><div class="progress-bar bg-primary" style="width:${eval.pgt}%"></div></div>
                        </div>
                    </div>
                </div>
            `;
        }).join('');

        return `
            <div class="col-md-6">
                <div class="card h-100 shadow-sm border-0">
                    <div class="card-header bg-white py-3">
                        <h6 class="m-0 fw-bold">${row[1]}</h6>
                        <div class="mt-2">
                            <div class="d-flex justify-content-between small mb-1"><span>Target Progress</span><span>${progress}%</span></div>
                            <div class="progress" style="height:10px"><div class="progress-bar progress-bar-striped progress-bar-animated" style="width:${progress}%"></div></div>
                        </div>
                    </div>
                    <div class="card-body bg-light">
                        <label class="small fw-bold text-muted text-uppercase mb-2">Analisis Kinerja Individu</label>
                        ${staffMetrics || '<p class="text-muted small">Tugaskan SDM untuk melihat metrik</p>'}
                    </div>
                </div>
            </div>
        `;
    }).join('');
  }

  function openEvalModal(aIdx, sId) {
    const agenda = rawData.planning[aIdx];
    const sdm = rawData.sdm.find(x => x.id == sId);
    const eval = rawData.controlling.evaluations[`${aIdx}-${sId}`] || { mot: 50, kmp: 50, pgt: 50, proses: '', hasil: '' };
    
    document.getElementById('eval-agenda-idx').value = aIdx;
    document.getElementById('eval-sdm-id').value = sId;
    document.getElementById('eval-target-info').innerHTML = `<b>Agenda:</b> ${agenda[1]} <br> <b>SDM:</b> ${sdm.nama}`;
    
    document.getElementById('eval-motivasi').value = eval.mot;
    document.getElementById('eval-kemampuan').value = eval.kmp;
    document.getElementById('eval-pengetahuan').value = eval.pgt;
    document.getElementById('eval-proses').value = eval.proses;
    document.getElementById('eval-hasil').value = eval.hasil;
    document.getElementById('eval-progress-val').value = rawData.controlling.agendaProgress[aIdx] || 0;
    
    evalModal.show();
  }

  function saveEvaluation() {
    const aIdx = document.getElementById('eval-agenda-idx').value;
    const sId = document.getElementById('eval-sdm-id').value;
    const key = `${aIdx}-${sId}`;
    
    rawData.controlling.evaluations[key] = {
        mot: document.getElementById('eval-motivasi').value,
        kmp: document.getElementById('eval-kemampuan').value,
        pgt: document.getElementById('eval-pengetahuan').value,
        proses: document.getElementById('eval-proses').value,
        hasil: document.getElementById('eval-hasil').value
    };
    
    rawData.controlling.agendaProgress[aIdx] = document.getElementById('eval-progress-val').value;
    
    evalModal.hide();
    renderControlling();
  }
</script>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
