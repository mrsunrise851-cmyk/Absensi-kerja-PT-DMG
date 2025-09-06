# Absensi-kerja-PT-DMG
Sistem Absensi Kerja dengan Face ID
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Absensi Kerja</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.0/font/bootstrap-icons.css">
    <style>
        :root {
            --primary-color: #2c3e50;
            --secondary-color: #3498db;
            --success-color: #27ae60;
            --danger-color: #e74c3c;
            --light-bg: #ecf0f1;
        }
        
        body {
            background-color: #f5f7fa;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        .navbar {
            background-color: var(--primary-color) !important;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .hero-section {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 60px 0;
            border-radius: 0 0 30px 30px;
            margin-bottom: 40px;
        }
        
        .card {
            border: none;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: transform 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
        }
        
        .btn-primary {
            background-color: var(--secondary-color);
            border: none;
            border-radius: 30px;
            padding: 10px 25px;
            font-weight: 600;
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            background-color: #2980b9;
            transform: translateY(-2px);
        }
        
        .btn-success {
            background-color: var(--success-color);
            border: none;
            border-radius: 30px;
            padding: 10px 25px;
            font-weight: 600;
        }
        
        .btn-danger {
            background-color: var(--danger-color);
            border: none;
            border-radius: 30px;
            padding: 10px 25px;
            font-weight: 600;
        }
        
        .feature-icon {
            font-size: 3rem;
            color: var(--secondary-color);
            margin-bottom: 20px;
        }
        
        .video-container {
            position: relative;
            width: 100%;
            max-width: 500px;
            margin: 0 auto;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }
        
        #video {
            width: 100%;
            height: auto;
            display: block;
        }
        
        .overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
            opacity: 0;
            transition: opacity 0.3s ease;
        }
        
        .video-container:hover .overlay {
            opacity: 1;
        }
        
        .status-indicator {
            display: inline-block;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            margin-right: 8px;
        }
        
        .status-present {
            background-color: var(--success-color);
        }
        
        .status-absent {
            background-color: var(--danger-color);
        }
        
        .status-pending {
            background-color: #f39c12;
        }
        
        .report-table {
            border-radius: 15px;
            overflow: hidden;
        }
        
        .report-table thead {
            background-color: var(--primary-color);
            color: white;
        }
        
        .report-table tbody tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .report-table tbody tr:hover {
            background-color: #e9f5ff;
        }
        
        .form-control, .form-select {
            border-radius: 10px;
            border: 1px solid #ddd;
            padding: 12px 15px;
        }
        
        .form-control:focus, .form-select:focus {
            border-color: var(--secondary-color);
            box-shadow: 0 0 0 0.25rem rgba(52, 152, 219, 0.25);
        }
        
        .footer {
            background-color: var(--primary-color);
            color: white;
            padding: 30px 0;
            margin-top: 60px;
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 25px;
            border-radius: 10px;
            color: white;
            font-weight: 500;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            z-index: 1000;
            opacity: 0;
            transform: translateX(100%);
            transition: all 0.4s ease;
        }
        
        .notification.show {
            opacity: 1;
            transform: translateX(0);
        }
        
        .notification.success {
            background-color: var(--success-color);
        }
        
        .notification.error {
            background-color: var(--danger-color);
        }
        
        .section-title {
            font-weight: 700;
            color: var(--primary-color);
            margin-bottom: 30px;
            position: relative;
            padding-bottom: 15px;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 60px;
            height: 4px;
            background-color: var(--secondary-color);
            border-radius: 2px;
        }
        
        .tab-content {
            padding: 30px;
            border-radius: 15px;
            background-color: white;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
        }
        
        .nav-tabs {
            border-bottom: none;
            margin-bottom: 20px;
        }
        
        .nav-tabs .nav-link {
            border: none;
            border-radius: 30px;
            padding: 10px 25px;
            margin-right: 10px;
            color: #7f8c8d;
            font-weight: 500;
        }
        
        .nav-tabs .nav-link.active {
            background-color: var(--secondary-color);
            color: white;
        }
        
        .stats-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
        }
        
        .stats-card:hover {
            transform: translateY(-5px);
        }
        
        .stats-card .stats-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--secondary-color);
            margin: 15px 0;
        }
        
        .stats-card .stats-label {
            color: #7f8c8d;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .stats-card i {
            font-size: 2.5rem;
            color: var(--secondary-color);
            margin-bottom: 15px;
        }
        
        @media (max-width: 768px) {
            .hero-section {
                padding: 40px 0;
            }
            
            .stats-card {
                margin-bottom: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">
                <i class="bi bi-calendar-check-fill me-2"></i>
                AbsensiKu
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#home">Beranda</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#attendance">Absensi</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#register">Registrasi</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#report">Laporan</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero-section">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-lg-6">
                    <h1 class="display-4 fw-bold mb-4">Sistem Absensi Kerja dengan Face ID</h1>
                    <p class="lead mb-4">Solusi modern untuk kehadiran karyawan Anda. Cepat, akurat, dan mudah digunakan.</p>
                    <div class="d-flex flex-wrap gap-3">
                        <a href="#attendance" class="btn btn-light btn-lg">
                            <i class="bi bi-camera-fill me-2"></i> Absen Sekarang
                        </a>
                        <a href="#register" class="btn btn-outline-light btn-lg">
                            <i class="bi bi-person-plus-fill me-2"></i> Daftar Karyawan
                        </a>
                    </div>
                </div>
                <div class="col-lg-6">
                    <div class="video-container">
                        <video id="hero-video" autoplay muted loop>
                            <source src="https://assets.mixkit.co/videos/preview/mixkit-woman-looking-at-her-smartphone-while-walking-4399-large.mp4" type="video/mp4">
                            Browser Anda tidak mendukung video.
                        </video>
                        <div class="overlay">
                            <div>
                                <i class="bi bi-shield-check display-1 mb-3"></i>
                                <p>Keamanan dengan Face ID</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="py-5">
        <div class="container">
            <div class="row g-4">
                <div class="col-md-3">
                    <div class="stats-card">
                        <i class="bi bi-people-fill"></i>
                        <div class="stats-number">42</div>
                        <div class="stats-label">Total Karyawan</div>
                    </div>
                </div>
                <div class="col-md-3">
                    <div class="stats-card">
                        <i class="bi bi-check-circle-fill"></i>
                        <div class="stats-number">38</div>
                        <div class="stats-label">Hadir Hari Ini</div>
                    </div>
                </div>
                <div class="col-md-3">
                    <div class="stats-card">
                        <i class="bi bi-x-circle-fill"></i>
                        <div class="stats-number">4</div>
                        <div class="stats-label">Tidak Hadir</div>
                    </div>
                </div>
                <div class="col-md-3">
                    <div class="stats-card">
                        <i class="bi bi-clock-fill"></i>
                        <div class="stats-number">08:15</div>
                        <div class="stats-label">Rata-rata Masuk</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Attendance Section -->
    <section id="attendance" class="py-5">
        <div class="container">
            <h2 class="section-title">Absensi Kerja</h2>
            
            <div class="row">
                <div class="col-lg-6 mx-auto">
                    <div class="card">
                        <div class="card-body p-4">
                            <ul class="nav nav-tabs" role="tablist">
                                <li class="nav-item" role="presentation">
                                    <button class="nav-link active" id="checkin-tab" data-bs-toggle="tab" data-bs-target="#checkin" type="button">
                                        <i class="bi bi-box-arrow-in-right me-2"></i> Absen Masuk
                                    </button>
                                </li>
                                <li class="nav-item" role="presentation">
                                    <button class="nav-link" id="checkout-tab" data-bs-toggle="tab" data-bs-target="#checkout" type="button">
                                        <i class="bi bi-box-arrow-right me-2"></i> Absen Pulang
                                    </button>
                                </li>
                            </ul>
                            
                            <div class="tab-content">
                                <div class="tab-pane fade show active" id="checkin">
                                    <div class="text-center mb-4">
                                        <h4>Absen Masuk Kerja</h4>
                                        <p class="text-muted">Arahkan wajah Anda ke kamera untuk absen masuk</p>
                                    </div>
                                    
                                    <div class="video-container mb-4">
                                        <video id="checkin-video" autoplay></video>
                                        <canvas id="checkin-canvas" style="display:none;"></canvas>
                                        <div class="overlay">
                                            <div>
                                                <i class="bi bi-camera-video display-1 mb-3"></i>
                                                <p>Deteksi Wajah...</p>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="d-grid">
                                        <button id="checkin-btn" class="btn btn-success btn-lg">
                                            <i class="bi bi-fingerprint me-2"></i> Absen Masuk dengan Face ID
                                        </button>
                                    </div>
                                </div>
                                
                                <div class="tab-pane fade" id="checkout">
                                    <div class="text-center mb-4">
                                        <h4>Absen Pulang Kerja</h4>
                                        <p class="text-muted">Arahkan wajah Anda ke kamera untuk absen pulang</p>
                                    </div>
                                    
                                    <div class="video-container mb-4">
                                        <video id="checkout-video" autoplay></video>
                                        <canvas id="checkout-canvas" style="display:none;"></canvas>
                                        <div class="overlay">
                                            <div>
                                                <i class="bi bi-camera-video display-1 mb-3"></i>
                                                <p>Deteksi Wajah...</p>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    <div class="d-grid">
                                        <button id="checkout-btn" class="btn btn-danger btn-lg">
                                            <i class="bi bi-fingerprint me-2"></i> Absen Pulang dengan Face ID
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Registration Section -->
    <section id="register" class="py-5 bg-light">
        <div class="container">
            <h2 class="section-title">Registrasi Karyawan Baru</h2>
            
            <div class="row">
                <div class="col-lg-8 mx-auto">
                    <div class="card">
                        <div class="card-body p-4">
                            <form id="registration-form">
                                <div class="row mb-3">
                                    <div class="col-md-6">
                                        <label for="name" class="form-label">Nama Lengkap</label>
                                        <input type="text" class="form-control" id="name" placeholder="Masukkan nama lengkap" required>
                                    </div>
                                    <div class="col-md-6">
                                        <label for="employee-id" class="form-label">ID Karyawan</label>
                                        <input type="text" class="form-control" id="employee-id" placeholder="Masukkan ID karyawan" required>
                                    </div>
                                </div>
                                
                                <div class="row mb-3">
                                    <div class="col-md-6">
                                        <label for="department" class="form-label">Departemen</label>
                                        <select class="form-select" id="department" required>
                                            <option value="" selected disabled>Pilih departemen</option>
                                            <option value="hr">HRD</option>
                                            <option value="finance">Keuangan</option>
                                            <option value="it">IT</option>
                                            <option value="marketing">Pemasaran</option>
                                            <option value="operations">Operasional</option>
                                        </select>
                                    </div>
                                    <div class="col-md-6">
                                        <label for="position" class="form-label">Jabatan</label>
                                        <input type="text" class="form-control" id="position" placeholder="Masukkan jabatan" required>
                                    </div>
                                </div>
                                
                                <div class="mb-4">
                                    <label class="form-label">Pendaftaran Face ID</label>
                                    <div class="video-container mb-3">
                                        <video id="registration-video" autoplay></video>
                                        <canvas id="registration-canvas" style="display:none;"></canvas>
                                        <div class="overlay">
                                            <div>
                                                <i class="bi bi-person-plus display-1 mb-3"></i>
                                                <p>Rekam Wajah Anda</p>
                                            </div>
                                        </div>
                                    </div>
                                    <div class="d-grid">
                                        <button type="button" id="register-face-btn" class="btn btn-primary">
                                            <i class="bi bi-camera me-2"></i> Rekam Wajah
                                        </button>
                                    </div>
                                </div>
                                
                                <div class="d-grid">
                                    <button type="submit" class="btn btn-success btn-lg">
                                        <i class="bi bi-check-circle me-2"></i> Daftar Karyawan
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Report Section -->
    <section id="report" class="py-5">
        <div class="container">
            <h2 class="section-title">Laporan Harian Absensi</h2>
            
            <div class="card mb-4">
                <div class="card-body">
                    <div class="row align-items-center">
                        <div class="col-md-4">
                            <label for="report-date" class="form-label">Pilih Tanggal</label>
                            <input type="date" class="form-control" id="report-date" value="2023-06-15">
                        </div>
                        <div class="col-md-4">
                            <label for="report-department" class="form-label">Departemen</label>
                            <select class="form-select" id="report-department">
                                <option value="all" selected>Semua Departemen</option>
                                <option value="hr">HRD</option>
                                <option value="finance">Keuangan</option>
                                <option value="it">IT</option>
                                <option value="marketing">Pemasaran</option>
                                <option value="operations">Operasional</option>
                            </select>
                        </div>
                        <div class="col-md-4 d-flex align-items-end">
                            <button id="generate-report-btn" class="btn btn-primary w-100">
                                <i class="bi bi-file-earmark-text me-2"></i> Generate Laporan
                            </button>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table table-hover report-table">
                            <thead>
                                <tr>
                                    <th>ID Karyawan</th>
                                    <th>Nama</th>
                                    <th>Departemen</th>
                                    <th>Jabatan</th>
                                    <th>Absen Masuk</th>
                                    <th>Absen Pulang</th>
                                    <th>Status</th>
                                    <th>Keterangan</th>
                                </tr>
                            </thead>
                            <tbody id="report-tbody">
                                <tr>
                                    <td>EMP001</td>
                                    <td>Ahmad Fauzi</td>
                                    <td>IT</td>
                                    <td>Programmer</td>
                                    <td>08:15</td>
                                    <td>17:05</td>
                                    <td><span class="status-indicator status-present"></span> Hadir</td>
                                    <td>-</td>
                                </tr>
                                <tr>
                                    <td>EMP002</td>
                                    <td>Siti Nurhaliza</td>
                                    <td>HRD</td>
                                    <td>HR Manager</td>
                                    <td>08:05</td>
                                    <td>17:15</td>
                                    <td><span class="status-indicator status-present"></span> Hadir</td>
                                    <td>-</td>
                                </tr>
                                <tr>
                                    <td>EMP003</td>
                                    <td>Budi Santoso</td>
                                    <td>Keuangan</td>
                                    <td>Accountant</td>
                                    <td>-</td>
                                    <td>-</td>
                                    <td><span class="status-indicator status-absent"></span> Tidak Hadir</td>
                                    <td>Sakit</td>
                                </tr>
                                <tr>
                                    <td>EMP004</td>
                                    <td>Dewi Lestari</td>
                                    <td>Pemasaran</td>
                                    <td>Marketing Staff</td>
                                    <td>08:30</td>
                                    <td>-</td>
                                    <td><span class="status-indicator status-pending"></span> Belum Pulang</td>
                                    <td>-</td>
                                </tr>
                                <tr>
                                    <td>EMP005</td>
                                    <td>Eko Prasetyo</td>
                                    <td>Operasional</td>
                                    <td>Supervisor</td>
                                    <td>07:55</td>
                                    <td>17:00</td>
                                    <td><span class="status-indicator status-present"></span> Hadir</td>
                                    <td>-</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    
                    <div class="d-flex justify-content-between align-items-center mt-4">
                        <div>
                            <span class="text-muted">Menampilkan 5 dari 42 karyawan</span>
                        </div>
                        <div>
                            <button class="btn btn-outline-primary btn-sm">
                                <i class="bi bi-download me-1"></i> Export ke Excel
                            </button>
                            <button class="btn btn-outline-primary btn-sm">
                                <i class="bi bi-printer me-1"></i> Cetak Laporan
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="row">
                <div class="col-md-6">
                    <h5 class="mb-3">AbsensiKu</h5>
                    <p>Sistem absensi modern dengan teknologi Face ID untuk kebutuhan perusahaan Anda.</p>
                </div>
                <div class="col-md-3">
                    <h5 class="mb-3">Fitur</h5>
                    <ul class="list-unstyled">
                        <li class="mb-2"><a href="#" class="text-white-50">Absen Masuk/Pulang</a></li>
                        <li class="mb-2"><a href="#" class="text-white-50">Face ID Recognition</a></li>
                        <li class="mb-2"><a href="#" class="text-white-50">Laporan Harian</a></li>
                        <li class="mb-2"><a href="#" class="text-white-50">Manajemen Karyawan</a></li>
                    </ul>
                </div>
                <div class="col-md-3">
                    <h5 class="mb-3">Kontak</h5>
                    <ul class="list-unstyled">
                        <li class="mb-2"><i class="bi bi-envelope me-2"></i> info@absensiku.com</li>
                        <li class="mb-2"><i class="bi bi-telephone me-2"></i> (021) 1234-5678</li>
                        <li class="mb-2"><i class="bi bi-geo-alt me-2"></i> Jakarta, Indonesia</li>
                    </ul>
                </div>
            </div>
            <hr class="my-4 bg-white">
            <div class="text-center">
                <p class="mb-0">&copy; 2023 AbsensiKu. Hak Cipta Dilindungi.</p>
            </div>
        </div>
    </footer>

    <!-- Notification -->
    <div id="notification" class="notification">
        <span id="notification-message"></span>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        // DOM Elements
        const checkinVideo = document.getElementById('checkin-video');
        const checkoutVideo = document.getElementById('checkout-video');
        const registrationVideo = document.getElementById('registration-video');
        const checkinCanvas = document.getElementById('checkin-canvas');
        const checkoutCanvas = document.getElementById('checkout-canvas');
        const registrationCanvas = document.getElementById('registration-canvas');
        const checkinBtn = document.getElementById('checkin-btn');
        const checkoutBtn = document.getElementById('checkout-btn');
        const registerFaceBtn = document.getElementById('register-face-btn');
        const registrationForm = document.getElementById('registration-form');
        const generateReportBtn = document.getElementById('generate-report-btn');
        const notification = document.getElementById('notification');
        const notificationMessage = document.getElementById('notification-message');
        
        // Initialize videos
        function initializeVideos() {
            // Check-in video
            if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
                navigator.mediaDevices.getUserMedia({ video: true })
                    .then(stream => {
                        checkinVideo.srcObject = stream;
                    })
                    .catch(err => {
                        console.error("Error accessing camera for check-in: ", err);
                    });
                
                // Check-out video
                navigator.mediaDevices.getUserMedia({ video: true })
                    .then(stream => {
                        checkoutVideo.srcObject = stream;
                    })
                    .catch(err => {
                        console.error("Error accessing camera for check-out: ", err);
                    });
                
                // Registration video
                navigator.mediaDevices.getUserMedia({ video: true })
                    .then(stream => {
                        registrationVideo.srcObject = stream;
                    })
                    .catch(err => {
                        console.error("Error accessing camera for registration: ", err);
                    });
            }
        }
        
        // Show notification
        function showNotification(message, type = 'success') {
            notificationMessage.textContent = message;
            notification.className = `notification ${type}`;
            notification.classList.add('show');
            
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }
        
        // Check-in process
        checkinBtn.addEventListener('click', () => {
            // Simulate face recognition process
            checkinBtn.disabled = true;
            checkinBtn.innerHTML = '<span class="spinner-border spinner-border-sm me-2"></span> Memproses...';
            
            setTimeout(() => {
                // Simulate successful check-in
                const now = new Date();
                const timeString = now.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
                
                showNotification(`Absen masuk berhasil pada pukul ${timeString}`, 'success');
                
                // Reset button
                checkinBtn.disabled = false;
                checkinBtn.innerHTML = '<i class="bi bi-fingerprint me-2"></i> Absen Masuk dengan Face ID';
                
                // Update report table (simulate)
                updateReportTable('EMP001', 'Ahmad Fauzi', timeString, '', 'Hadir');
            }, 2000);
        });
        
        // Check-out process
        checkoutBtn.addEventListener('click', () => {
            // Simulate face recognition process
            checkoutBtn.disabled = true;
            checkoutBtn.innerHTML = '<span class="spinner-border spinner-border-sm me-2"></span> Memproses...';
            
            setTimeout(() => {
                // Simulate successful check-out
                const now = new Date();
                const timeString = now.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
                
                showNotification(`Absen pulang berhasil pada pukul ${timeString}`, 'success');
                
                // Reset button
                checkoutBtn.disabled = false;
                checkoutBtn.innerHTML = '<i class="bi bi-fingerprint me-2"></i> Absen Pulang dengan Face ID';
                
                // Update report table (simulate)
                updateReportTable('EMP001', 'Ahmad Fauzi', '', timeString, 'Hadir');
            }, 2000);
        });
        
        // Register face
        registerFaceBtn.addEventListener('click', () => {
            // Simulate face registration process
            registerFaceBtn.disabled = true;
            registerFaceBtn.innerHTML = '<span class="spinner-border spinner-border-sm me-2"></span> Merekam...';
            
            setTimeout(() => {
                showNotification('Wajah berhasil direkam!', 'success');
                
                // Reset button
                registerFaceBtn.disabled = false;
                registerFaceBtn.innerHTML = '<i class="bi bi-camera me-2"></i> Rekam Wajah';
            }, 1500);
        });
        
        // Registration form submission
        registrationForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const employeeId = document.getElementById('employee-id').value;
            const department = document.getElementById('department').value;
            const position = document.getElementById('position').value;
            
            // Simulate registration process
            const submitBtn = registrationForm.querySelector('button[type="submit"]');
            submitBtn.disabled = true;
            submitBtn.innerHTML = '<span class="spinner-border spinner-border-sm me-2"></span> Memproses...';
            
            setTimeout(() => {
                showNotification(`Karyawan ${name} berhasil didaftarkan!`, 'success');
                
                // Reset form
                registrationForm.reset();
                
                // Reset button
                submitBtn.disabled = false;
                submitBtn.innerHTML = '<i class="bi bi-check-circle me-2"></i> Daftar Karyawan';
                
                // Add to report table (simulate)
                addEmployeeToReport(employeeId, name, department, position);
            }, 2000);
        });
        
        // Generate report
        generateReportBtn.addEventListener('click', () => {
            const date = document.getElementById('report-date').value;
            const department = document.getElementById('report-department').value;
            
            // Simulate report generation
            generateReportBtn.disabled = true;
            generateReportBtn.innerHTML = '<span class="spinner-border spinner-border-sm me-2"></span> Generate...';
            
            setTimeout(() => {
                showNotification(`Laporan untuk tanggal ${date} berhasil dibuat!`, 'success');
                
                // Reset button
                generateReportBtn.disabled = false;
                generateReportBtn.innerHTML = '<i class="bi bi-file-earmark-text me-2"></i> Generate Laporan';
            }, 1500);
        });
        
        // Update report table
        function updateReportTable(employeeId, name, checkinTime, checkoutTime, status) {
            const rows = document.querySelectorAll('#report-tbody tr');
            
            rows.forEach(row => {
                if (row.cells[0].textContent === employeeId) {
                    if (checkinTime) row.cells[4].textContent = checkinTime;
                    if (checkoutTime) row.cells[5].textContent = checkoutTime;
                    
                    // Update status
                    const statusCell = row.cells[6];
                    statusCell.innerHTML = `<span class="status-indicator status-${status.toLowerCase()}"></span> ${status}`;
                }
            });
        }
        
        // Add employee to report table
        function addEmployeeToReport(employeeId, name, department, position) {
            const tbody = document.getElementById('report-tbody');
            const newRow = tbody.insertRow(0);
            
            newRow.innerHTML = `
                <td>${employeeId}</td>
                <td>${name}</td>
                <td>${department}</td>
                <td>${position}</td>
                <td>-</td>
                <td>-</td>
                <td><span class="status-indicator status-pending"></span> Belum Absen</td>
                <td>-</td>
            `;
        }
        
        // Initialize the app
        document.addEventListener('DOMContentLoaded', () => {
            initializeVideos();
            
            // Set today's date as default
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('report-date').value = today;
        });
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    window.scrollTo({
                        top: target.offsetTop - 70,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>
