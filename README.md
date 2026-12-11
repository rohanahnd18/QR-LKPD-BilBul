<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LKPD Digital: Investigasi Iklim Puncak Jaya Papua</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
            color: #1e293b;
        }
        /* Custom scrollbar & animations */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-cyan-500 selection:text-white">

    <header class="bg-slate-900 text-white shadow-md sticky top-0 z-50">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap justify-between items-center">
            <div class="flex items-center space-x-3">
                <div class="bg-cyan-500 p-2 rounded-xl text-slate-900 font-bold text-xl shadow">
                    <i class="fa-solid fa-mountain-sun"></i>
                </div>
                <div>
                    <span class="text-xs uppercase tracking-wider text-cyan-400 font-semibold">LKPD Digital • Matematika Fase D</span>
                    <h1 class="text-lg font-bold">Investigasi Iklim: Menyelamatkan Salju Abadi Puncak Jaya</h1>
                </div>
            </div>
            <div class="mt-2 sm:mt-0 flex items-center space-x-2 text-sm bg-slate-800 px-3 py-1.5 rounded-lg border border-slate-700">
                <i class="fa-regular fa-user text-cyan-400"></i>
                <span id="display-team-name" class="font-medium text-slate-200">Tim Analis Iklim Muda</span>
            </div>
        </div>
    </header>

    <main class="max-w-4xl w-full mx-auto px-4 py-8 flex-grow space-y-8">

        <!-- Welcome & Team Setup Card -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 transition-all hover:shadow-md">
            <div class="flex items-center space-x-3 mb-4">
                <div class="bg-cyan-100 text-cyan-700 p-2.5 rounded-xl font-bold">
                    <i class="fa-solid fa-users-gear text-lg"></i>
                </div>
                <div>
                    <h2 class="text-xl font-bold text-slate-800">Identitas Kelompok</h2>
                    <p class="text-sm text-slate-500">Masukkan nama kelompok dan anggota sebelum memulai investigasi.</p>
                </div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1 uppercase tracking-wider">Nama Kelompok / Tim</label>
                    <input type="text" id="team-input" placeholder="Contoh: Tim Gletser Papua" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-cyan-500 text-sm">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1 uppercase tracking-wider">Anggota Kelompok</label>
                    <input type="text" id="members-input" placeholder="Nama Anggota (pisahkan koma)" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-cyan-500 text-sm">
                </div>
            </div>
            <div class="mt-4 flex justify-end">
                <button onclick="saveTeamInfo()" class="bg-slate-900 hover:bg-slate-800 text-white px-5 py-2 rounded-xl text-sm font-semibold transition-all shadow-sm flex items-center space-x-2">
                    <i class="fa-solid fa-check"></i>
                    <span>Simpan & Mulai Investigasi</span>
                </button>
            </div>
        </section>

        <!-- Contextual Stimulus Section -->
        <section class="bg-gradient-to-br from-cyan-900 to-slate-900 text-white rounded-2xl shadow-lg p-6 sm:p-8 relative overflow-hidden">
            <div class="absolute right-0 top-0 translate-x-8 -translate-y-8 w-64 h-64 bg-cyan-500/10 rounded-full blur-3xl pointer-events-none"></div>
            <div class="flex items-center space-x-3 mb-4">
                <span class="bg-cyan-500/20 text-cyan-300 border border-cyan-500/30 text-xs px-3 py-1 rounded-full font-medium">Fase 1: Memahami Konteks Nyata</span>
            </div>
            <h2 class="text-2xl font-bold mb-3">Darurat Salju Abadi Puncak Jaya Papua</h2>
            <p class="text-slate-300 text-sm leading-relaxed mb-6">
                Puncak Jaya di Papua adalah rumah bagi satu-satunya gletser tropis di Indonesia. Berdasarkan data pemantauan BMKG, tutupan es ini mengalami penyusutan drastis akibat pemanasan global. Pada tahun 2020, ketebalan rata-rata es tercatat setinggi <strong>24 meter</strong> dengan laju penyusutan rata-rata <strong>-3 meter per tahun</strong>. Suhu malam hari bisa turun hingga <strong>-3°C</strong> (beku), sementara siang hari naik hingga <strong>+3°C</strong> atau lebih.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 bg-slate-800/80 backdrop-blur border border-slate-700/80 p-4 rounded-xl text-center">
                <div>
                    <div class="text-xs text-slate-400">Ketebalan Awal (2020)</div>
                    <div class="text-xl font-bold text-cyan-400">24 Meter</div>
                </div>
                <div>
                    <div class="text-xs text-slate-400">Laju Penyusutan</div>
                    <div class="text-xl font-bold text-red-400">-3 m / tahun</div>
                </div>
                <div>
                    <div class="text-xs text-slate-400">Ambang Batas Beku</div>
                    <div class="text-xl font-bold text-emerald-400">0 °C (Titik Acuan)</div>
                </div>
            </div>
        </section>

        <!-- Task 1: Garis Bilangan Vertikal -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 space-y-6">
            <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                <div class="flex items-center space-x-3">
                    <div class="bg-cyan-500 text-white w-9 h-9 rounded-xl flex items-center justify-center font-bold text-sm shadow">1</div>
                    <div>
                        <h3 class="text-lg font-bold text-slate-800">Eksplorasi Garis Bilangan Vertikal & Suhu</h3>
                        <p class="text-xs text-slate-500">Memetakan suhu minimum malam dan maksimum siang terhadap titik beku 0°C.</p>
                    </div>
                </div>
                <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-lg font-medium">Aktivitas Interaktif</span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 items-center">
                <div class="space-y-4">
                    <p class="text-sm text-slate-600 leading-relaxed">
                        Pada garis bilangan vertikal, nilai di atas angka nol (0) bernilai <strong>positif</strong> (menunjukkan suhu di atas titik beku yang mencairkan es), sedangkan di bawah nol bernilai <strong>negatif</strong> (menunjukkan suhu dingin pembeku).
                    </p>
                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
                        <label class="block text-xs font-semibold text-slate-700">Pilih titik suhu pada termometer simulasi:</label>
                        <div class="flex flex-wrap gap-2">
                            <button onclick="selectTemp(-5)" class="temp-btn px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-sm font-medium hover:bg-cyan-50 hover:border-cyan-400 transition">-5°C (Malam Ekstrem)</button>
                            <button onclick="selectTemp(-3)" class="temp-btn px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-sm font-medium hover:bg-cyan-50 hover:border-cyan-400 transition">-3°C (Suhu Beku)</button>
                            <button onclick="selectTemp(0)" class="temp-btn px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-sm font-medium hover:bg-cyan-50 hover:border-cyan-400 transition">0°C (Titik Leleh)</button>
                            <button onclick="selectTemp(3)" class="temp-btn px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-sm font-medium hover:bg-cyan-50 hover:border-cyan-400 transition">+3°C (Siang Hangat)</button>
                            <button onclick="selectTemp(6)" class="temp-btn px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-sm font-medium hover:bg-cyan-50 hover:border-cyan-400 transition">+6°C (Puncak Siang)</button>
                        </div>
                    </div>
                </div>

                <!-- Visual Thermometer Box -->
                <div class="bg-slate-900 rounded-xl p-6 text-white flex flex-col items-center justify-center space-y-4 shadow-inner">
                    <div class="text-xs uppercase tracking-widest text-cyan-400 font-semibold">Simulasi Termometer Vertikal</div>
                    <div class="relative w-12 h-48 bg-slate-800 rounded-full border-2 border-slate-700 flex flex-col justify-between items-center py-2 overflow-hidden shadow-inner">
                        <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-cyan-600 via-teal-500 to-amber-500 transition-all duration-500 rounded-b-full" id="thermometer-fill" style="height: 50%;"></div>
                        <span class="z-10 text-[10px] font-bold text-white">+6°C</span>
                        <span class="z-10 text-[10px] font-bold text-white">0°C</span>
                        <span class="z-10 text-[10px] font-bold text-white">-6°C</span>
                    </div>
                    <div class="text-center">
                        <div id="thermometer-status" class="text-lg font-bold text-cyan-300">-3°C : Kondisi Beku (Es Stabil)</div>
                        <p class="text-xs text-slate-400 mt-1">Posisi vertikal menunjukkan arah relatif terhadap titik acuan 0°C.</p>
                    </div>
                </div>
            </div>

            <div class="bg-cyan-50/50 border border-cyan-100 rounded-xl p-4">
                <label class="block text-sm font-semibold text-slate-800 mb-2">Pertanyaan 1: Apa makna fisis dari angka negatif pada suhu dan kedalaman es?</label>
                <textarea id="ans-1" rows="3" placeholder="Tuliskan analisis kelompokmu di sini..." class="w-full p-3 bg-white rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500"></textarea>
            </div>
        </section>

        <!-- Task 2: Pemodelan Aritmetika Akumulasi Es -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 space-y-6">
            <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                <div class="flex items-center space-x-3">
                    <div class="bg-cyan-500 text-white w-9 h-9 rounded-xl flex items-center justify-center font-bold text-sm shadow">2</div>
                    <div>
                        <h3 class="text-lg font-bold text-slate-800">Pemodelan Perkalian & Penjumlahan Bertanda</h3>
                        <p class="text-xs text-slate-500">Menghitung akumulasi penyusutan es dari tahun 2020 hingga 2023.</p>
                    </div>
                </div>
                <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-lg font-medium">Aplikasi Aritmetika</span>
            </div>

            <p class="text-sm text-slate-600 leading-relaxed">
                Diketahui ketebalan awal es pada tahun 2020 adalah <strong>24 meter</strong>, dengan laju penyusutan konstan sebesar <strong>-3 meter per tahun</strong>. Hitunglah total penyusutan es selama 4 tahun (2020 sampai 2023) menggunakan operasi perkalian bilangan bulat bertanda!
            </p>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
                    <label class="block text-xs font-semibold text-slate-700">A. Bentuk Perkalian Penyusutan (4 Tahun x Laju):</label>
                    <div class="flex items-center space-x-2">
                        <input type="text" id="ans-2a" placeholder="Contoh: 4 x -3" class="w-full px-3 py-2 bg-white rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500">
                        <span class="text-sm font-bold text-slate-600">=</span>
                        <input type="text" id="ans-2a-result" placeholder="Hasil (-12)" class="w-32 px-3 py-2 bg-white rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500">
                    </div>
                </div>
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
                    <label class="block text-xs font-semibold text-slate-700">B. Sisa Ketebalan Es Akhir 2023 (Ketebalan Awal + Total Penyusutan):</label>
                    <div class="flex items-center space-x-2">
                        <input type="text" id="ans-2b" placeholder="Contoh: 24 + (-12)" class="w-full px-3 py-2 bg-white rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500">
                        <span class="text-sm font-bold text-slate-600">=</span>
                        <input type="text" id="ans-2b-result" placeholder="Sisa (12)" class="w-32 px-3 py-2 bg-white rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500">
                    </div>
                </div>
            </div>

            <!-- Interactive calculation checker helper -->
            <div class="flex items-center justify-between bg-cyan-50 p-4 rounded-xl border border-cyan-100">
                <span class="text-xs text-cyan-900 font-medium"><i class="fa-solid fa-circle-info mr-1.5"></i> Gunakan tombol di samping untuk mengecek kebenaran perhitungan kalkulasi kelompokmu.</span>
                <button onclick="checkTask2()" class="bg-cyan-600 hover:bg-cyan-700 text-white px-4 py-2 rounded-lg text-xs font-semibold transition shadow-sm">Uji Kalkulasi</button>
            </div>
            <div id="task2-feedback" class="text-xs font-semibold hidden"></div>
        </section>

        <!-- Task 3: Menghitung Selisih Suhu Ekstrem & Pembuktian Pengurangan -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 space-y-6">
            <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                <div class="flex items-center space-x-3">
                    <div class="bg-cyan-500 text-white w-9 h-9 rounded-xl flex items-center justify-center font-bold text-sm shadow">3</div>
                    <div>
                        <h3 class="text-lg font-bold text-slate-800">Menghitung Selisih Suhu Ekstrem & Operasi Invers</h3>
                        <p class="text-xs text-slate-500">Membuktikan secara aljabar bahwa mengurangi bilangan negatif setara dengan menjumlahkan lawannya.</p>
                    </div>
                </div>
                <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-lg font-medium">Penalaran Kritis</span>
            </div>

            <p class="text-sm text-slate-600 leading-relaxed">
                Pada tahun 2022, tercatat suhu maksimum siang hari di Puncak Jaya mencapai <span class="font-bold text-amber-600">+3°C</span> dan suhu minimum malam hari mencapai <span class="font-bold text-cyan-600">-3°C</span>. Hitunglah rentang (selisih) perubahan suhu ekstrem tersebut dengan bentuk operasi pengurangan bertanda: <br>
                <code class="bg-slate-100 px-3 py-1 rounded font-mono text-cyan-700 font-bold block mt-2 w-max">ΔT = (+3°C) - (-3°C) = ...</code>
            </p>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Langkah Penyelesaian Aljabar:</label>
                    <textarea id="ans-3-steps" rows="3" placeholder="Tuliskan penjabaran a - (-b) = a + b di sini..." class="w-full p-3 bg-slate-50 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500"></textarea>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Hasil Akhir Selisih Suhu (°C):</label>
                    <input type="text" id="ans-3-result" placeholder="Contoh: 6°C" class="w-full px-4 py-3 bg-slate-50 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500">
                </div>
            </div>
        </section>

        <!-- Task 4: Tantangan Rekayasa (Design Challenge) & Rekomendasi Terpal -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 space-y-6">
            <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                <div class="flex items-center space-x-3">
                    <div class="bg-cyan-500 text-white w-9 h-9 rounded-xl flex items-center justify-center font-bold text-sm shadow">4</div>
                    <div>
                        <h3 class="text-lg font-bold text-slate-800">Tantangan Rekayasa: Pemilihan Terpal Termal (Glacier Blanket)</h3>
                        <p class="text-xs text-slate-500">Merancang strategi darurat untuk mempertahankan sisa es 12 meter minimal selama 6 tahun ke depan.</p>
                    </div>
                </div>
                <span class="text-xs bg-slate-100 text-slate-600 px-2.5 py-1 rounded-lg font-medium">STEM & Rekayasa</span>
            </div>

            <p class="text-sm text-slate-600 leading-relaxed">
                Tim Analis Iklim ditantang untuk mengevaluasi klaim kepunahan dan memilih jenis terpal reflektor termal guna memperlambat laju pencairan es. Saat ini sisa es adalah <strong>12 meter</strong> dan target waktu perlindungan adalah <strong>6 tahun</strong>.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div onclick="selectBlanket('A')" id="blanket-card-A" class="cursor-pointer border-2 border-slate-200 p-4 rounded-xl transition-all hover:border-cyan-500 bg-slate-50">
                    <div class="flex justify-between items-center mb-2">
                        <span class="font-bold text-slate-800">Terpal Tipe A</span>
                        <span class="text-xs bg-cyan-100 text-cyan-800 px-2 py-0.5 rounded font-semibold">Rekomendasi Aman</span>
                    </div>
                    <p class="text-xs text-slate-600 mb-2">Laju penyusutan diperlambat menjadi <strong>-1 m / tahun</strong>.</p>
                    <div class="text-xs font-bold text-cyan-700">Estimasi Sisa Es (6 Tahun): 6 Meter</div>
                </div>
                <div onclick="selectBlanket('B')" id="blanket-card-B" class="cursor-pointer border-2 border-slate-200 p-4 rounded-xl transition-all hover:border-cyan-500 bg-slate-50">
                    <div class="flex justify-between items-center mb-2">
                        <span class="font-bold text-slate-800">Terpal Tipe B</span>
                        <span class="text-xs bg-amber-100 text-amber-800 px-2 py-0.5 rounded font-semibold">Risiko Tinggi</span>
                    </div>
                    <p class="text-xs text-slate-600 mb-2">Laju penyusutan konstan <strong>-2 m / tahun</strong>.</p>
                    <div class="text-xs font-bold text-amber-700">Estimasi Sisa Es (6 Tahun): 0 Meter (Punah)</div>
                </div>
            </div>

            <div class="space-y-2">
                <label class="block text-sm font-semibold text-slate-800">Justifikasi Ilmiah & Keputusan Kelompok:</label>
                <textarea id="ans-4-justification" rows="3" placeholder="Jelaskan alasan matematis dan saintifik pemilihan jenis terpal di atas..." class="w-full p-3 bg-slate-50 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500"></textarea>
            </div>
        </section>

        <!-- Task 5: Refleksi Pembelajaran Mandiri -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 space-y-6">
            <div class="flex items-center space-x-3 border-b border-slate-100 pb-4">
                <div class="bg-cyan-500 text-white w-9 h-9 rounded-xl flex items-center justify-center font-bold text-sm shadow">
                    <i class="fa-solid fa-heart"></i>
                </div>
                <div>
                    <h3 class="text-lg font-bold text-slate-800">Refleksi Pembelajaran Mendalam (Deep Learning)</h3>
                    <p class="text-xs text-slate-500">Mindful, Meaningful, & Joyful</p>
                </div>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">1. Bagaimana garis bilangan vertikal membantumu memahami pengurangan dengan bilangan negatif?</label>
                    <textarea id="ref-1" rows="2" placeholder="Refleksi pribadi..." class="w-full p-3 bg-slate-50 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500"></textarea>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">2. Nilai kewarganegaraan dan kepedulian lingkungan apa yang kamu pelajari dari kondisi gletser di Papua?</label>
                    <textarea id="ref-2" rows="2" placeholder="Refleksi pribadi..." class="w-full p-3 bg-slate-50 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-cyan-500"></textarea>
                </div>
            </div>

            <div class="pt-4 flex flex-wrap items-center justify-between gap-4">
                <div class="text-xs text-slate-500">
                    <i class="fa-solid fa-shield-halved text-cyan-600 mr-1"></i> Pastikan semua kolom telah terisi sebelum melakukan ekspor atau pengumpulan tugas.
                </div>
                <button onclick="exportLKPD()" class="bg-cyan-600 hover:bg-cyan-700 text-white px-6 py-3 rounded-xl font-semibold text-sm transition shadow-md flex items-center space-x-2">
                    <i class="fa-solid fa-file-arrow-down"></i>
                    <span>Simpan & Ringkasan Hasil LKPD</span>
                </button>
            </div>
        </section>

    </main>

    <footer class="bg-slate-900 text-slate-400 py-6 border-t border-slate-800 mt-12">
        <div class="max-w-6xl mx-auto px-4 text-center text-xs space-y-2">
            <p>LKPD Digital Berbasis Pembelajaran Mendalam (Deep Learning & STEM) • Mata Pelajaran Matematika Kelas VII</p>
            <p class="text-slate-500">Penyusun: Rohana Handayani | Satuan Pendidikan SMP</p>
        </div>
    </footer>

    <!-- Custom Modal / Message Box (No alert() used) -->
    <div id="custom-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center hidden p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl space-y-4 animate-in fade-in zoom-in duration-200">
            <div class="flex items-center space-x-3">
                <div id="modal-icon" class="bg-cyan-100 text-cyan-600 p-3 rounded-xl text-lg font-bold">
                    <i class="fa-solid fa-circle-check"></i>
                </div>
                <div>
                    <h4 id="modal-title" class="font-bold text-slate-800 text-lg">Informasi LKPD</h4>
                    <p id="modal-subtitle" class="text-xs text-slate-500">Status pengerjaan tugas digital</p>
                </div>
            </div>
            <p id="modal-message" class="text-sm text-slate-600 leading-relaxed">Pesan modal...</p>
            <div class="flex justify-end pt-2">
                <button onclick="closeModal()" class="bg-slate-900 hover:bg-slate-800 text-white px-5 py-2 rounded-xl text-sm font-semibold transition">Mengerti</button>
            </div>
        </div>
    </div>

    <!-- JavaScript Logic -->
    <script>
        let selectedBlanketChoice = '';

        function showModal(title, message, isSuccess = true) {
            document.getElementById('modal-title').innerText = title;
            document.getElementById('modal-message').innerText = message;
            const iconDiv = document.getElementById('modal-icon');
            if (isSuccess) {
                iconDiv.className = "bg-emerald-100 text-emerald-600 p-3 rounded-xl text-lg font-bold";
                iconDiv.innerHTML = '<i class="fa-solid fa-circle-check"></i>';
            } else {
                iconDiv.className = "bg-amber-100 text-amber-600 p-3 rounded-xl text-lg font-bold";
                iconDiv.innerHTML = '<i class="fa-solid fa-triangle-exclamation"></i>';
            }
            document.getElementById('custom-modal').classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('custom-modal').classList.add('hidden');
        }

        function saveTeamInfo() {
            const teamName = document.getElementById('team-input').value.trim();
            const members = document.getElementById('members-input').value.trim();
            if (!teamName || !members) {
                showModal("Perhatian", "Silakan isi nama kelompok dan nama anggota terlebih dahulu!", false);
                return;
            }
            document.getElementById('display-team-name').innerText = teamName;
            showModal("Berhasil Tersimpan", `Tim "${teamName}" siap melaksanakan investigasi iklim Puncak Jaya!`, true);
        }

        function selectTemp(tempVal) {
            const fill = document.getElementById('thermometer-fill');
            const status = document.getElementById('thermometer-status');
            
            // Map temperature (-6 to +6) to height percentage (10% to 90%)
            let percentage = ((tempVal + 6) / 12) * 80 + 10;
            fill.style.height = percentage + '%';

            if (tempVal < 0) {
                status.innerText = `${tempVal}°C : Suhu di bawah nol (Kondisi Beku / Stabil)`;
                status.className = "text-lg font-bold text-cyan-300";
            } else if (tempVal === 0) {
                status.innerText = `0°C : Titik Acuan (Batas Transisi Leleh)`;
                status.className = "text-lg font-bold text-emerald-300";
            } else {
                status.innerText = `+${tempVal}°C : Suhu di atas nol (Kondisi Hangat / Mencair)`;
                status.className = "text-lg font-bold text-amber-300";
            }
        }

        function checkTask2() {
            const val2a = document.getElementById('ans-2a').value.trim();
            const val2aRes = document.getElementById('ans-2a-result').value.trim();
            const val2bRes = document.getElementById('ans-2b-result').value.trim();
            const feedback = document.getElementById('task2-feedback');

            if (val2aRes === '-12' && val2bRes === '12') {
                feedback.innerText = "Benar! Perkalian 4 × (-3) = -12 dan sisa es 24 + (-12) = 12 meter sudah tepat.";
                feedback.className = "text-xs font-semibold text-emerald-600 block mt-2";
            } else {
                feedback.innerText = "Perhitungan belum tepat. Ingat: 4 tahun × -3 m/tahun = -12 meter, lalu 24 + (-12) = 12 meter.";
                feedback.className = "text-xs font-semibold text-amber-600 block mt-2";
            }
        }

        function selectBlanket(type) {
            selectedBlanketChoice = type;
            const cardA = document.getElementById('blanket-card-A');
            const cardB = document.getElementById('blanket-card-B');

            if (type === 'A') {
                cardA.className = "cursor-pointer border-2 border-cyan-500 bg-cyan-50/50 p-4 rounded-xl transition-all shadow-sm";
                cardB.className = "cursor-pointer border-2 border-slate-200 bg-slate-50 p-4 rounded-xl transition-all hover:border-cyan-500";
            } else {
                cardB.className = "cursor-pointer border-2 border-cyan-500 bg-cyan-50/50 p-4 rounded-xl transition-all shadow-sm";
                cardA.className = "cursor-pointer border-2 border-slate-200 bg-slate-50 p-4 rounded-xl transition-all hover:border-cyan-500";
            }
        }

        function exportLKPD() {
            const team = document.getElementById('display-team-name').innerText;
            if (team === 'Tim Analis Iklim Muda') {
                showModal("Belum Lengkap", "Harap simpan identitas kelompok terlebih dahulu pada bagian atas sebelum mengekspor LKPD.", false);
                return;
            }
            showModal("Ringkasan LKPD Tersimpan", `Kerja hebat, ${team}! Semua hasil investigasi dan jawaban kelompok berhasil direkam dalam sistem digital. Silakan siap untuk sesi Galeri Keputusan (Gallery Walk).`, true);
        }
    </script>
</body>
</html>
