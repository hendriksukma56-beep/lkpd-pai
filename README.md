<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LKPD PAI - Bersyukur kepada Allah</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&family=Inter:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8;
            color: #2d3748;
        }
        .header-font {
            font-family: 'Quicksand', sans-serif;
        }
        .paper {
            background: white;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
            border-radius: 1rem;
            max-width: 900px;
            margin: 2rem auto;
            padding: 3rem;
            border-top: 10px solid #3b82f6;
            position: relative;
            overflow: hidden;
        }
        .watermark {
            position: absolute;
            top: -20px;
            right: -20px;
            font-size: 8rem;
            opacity: 0.03;
            transform: rotate(15deg);
            pointer-events: none;
        }
        @media print {
            body { background: white; }
            .paper { 
                box-shadow: none; 
                margin: 0; 
                width: 100%; 
                max-width: none; 
                padding: 1.5rem;
                border: none;
            }
            .no-print { display: none; }
            .page-break { page-break-before: always; }
        }
        input[type="text"], textarea {
            border-bottom: 2px dashed #cbd5e0;
            width: 100%;
            padding: 0.5rem;
            background: transparent;
            outline: none;
        }
        input[type="text"]:focus, textarea:focus {
            border-bottom-color: #3b82f6;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 1rem 0;
        }
        th, td {
            border: 1px solid #e2e8f0;
            padding: 0.75rem;
            text-align: left;
        }
        th {
            background-color: #ebf4ff;
            color: #2b6cb0;
        }
        .section-title {
            background: #eff6ff;
            padding: 0.5rem 1rem;
            border-left: 4px solid #3b82f6;
            font-weight: bold;
            margin-bottom: 1rem;
            display: inline-block;
        }
    </style>
</head>
<body class="p-4">

    <div class="no-print text-center mb-4">
        <button onclick="window.print()" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-full font-bold shadow-lg transition duration-300">
            Cetak / Download PDF
        </button>
        <p class="text-xs text-gray-500 mt-2 italic">*Gunakan pengaturan "Save as PDF" saat jendela print muncul.</p>
    </div>

    <div class="paper">
        <div class="watermark header-font">PAI</div>

        <!-- Header -->
        <div class="text-center mb-8">
            <h1 class="header-font text-3xl font-bold text-blue-800 uppercase tracking-wide">Lembar Kerja Peserta Didik (LKPD)</h1>
            <div class="h-1 w-24 bg-blue-500 mx-auto my-2"></div>
            <p class="text-lg font-semibold italic text-gray-600">Pendidikan Agama Islam dan Budi Pekerti</p>
        </div>

        <!-- Info Mata Pelajaran -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8 bg-blue-50 p-4 rounded-lg">
            <div>
                <p><strong>Materi:</strong> Meraih Kenikmatan Hidup dengan Bersyukur</p>
                <p><strong>Fase / Kelas:</strong> D / VII</p>
            </div>
            <div class="text-right">
                <p><strong>Hari/Tanggal:</strong> <input type="text" class="w-32 inline-block"></p>
            </div>
        </div>

        <!-- 1. IDENTITAS -->
        <div class="mb-10">
            <h2 class="section-title">1. IDENTITAS KELOMPOK</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-4">
                <div>
                    <label class="block text-sm font-bold text-gray-700">Nama Kelompok:</label>
                    <input type="text" placeholder="Masukkan nama kelompok...">
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-700">Kelas:</label>
                    <input type="text" placeholder="Masukkan kelas...">
                </div>
            </div>
            <table>
                <thead>
                    <tr>
                        <th width="10%">No</th>
                        <th width="60%">Nama Lengkap Anggota</th>
                        <th width="30%">Jabatan / Peran</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>1</td><td><input type="text"></td><td>Ketua Kelompok</td></tr>
                    <tr><td>2</td><td><input type="text"></td><td>Sekretaris</td></tr>
                    <tr><td>3</td><td><input type="text"></td><td>Anggota</td></tr>
                    <tr><td>4</td><td><input type="text"></td><td>Anggota</td></tr>
                    <tr><td>5</td><td><input type="text"></td><td>Anggota</td></tr>
                </tbody>
            </table>
        </div>

        <!-- 2. TUJUAN -->
        <div class="mb-10 p-4 border border-blue-100 rounded-lg bg-gray-50">
            <h2 class="font-bold text-blue-800 mb-2">2. TUJUAN AKTIVITAS</h2>
            <ul class="list-disc list-inside space-y-1 text-sm text-gray-700">
                <li>Menganalisis fenomena ketidaktenangan hidup (Pinjol/Judi Online) akibat kurangnya rasa syukur.</li>
                <li>Membuktikan sifat keinginan manusia yang tidak terbatas melalui eksperimen <strong>"Spons Ekonomi"</strong>.</li>
                <li>Merumuskan solusi konkret berdasarkan pemahaman QS. Ibrahim ayat 7.</li>
            </ul>
        </div>

        <!-- 3. AKTIVITAS 1 -->
        <div class="mb-10">
            <h2 class="section-title">3. AKTIVITAS 1: ANALISIS VIDEO</h2>
            <p class="text-sm italic mb-4">Petunjuk: Simaklah tayangan video mengenai fenomena pinjol dan gaya hidup konsumtif, lalu diskusikan!</p>
            <table>
                <thead>
                    <tr>
                        <th width="5%">No</th>
                        <th width="40%">Pertanyaan Analisis</th>
                        <th width="55%">Hasil Diskusi</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>1</td>
                        <td class="text-sm">Apa masalah utama tokoh dalam video dan pemicunya?</td>
                        <td><textarea rows="2"></textarea></td>
                    </tr>
                    <tr>
                        <td>2</td>
                        <td class="text-sm">Mengapa tokoh tersebut sampai pada titik ekstrem ingin kriminal?</td>
                        <td><textarea rows="2"></textarea></td>
                    </tr>
                    <tr>
                        <td>3</td>
                        <td class="text-sm">Bagaimana kondisi batin tokoh saat memenuhi gaya hidup dengan cara salah?</td>
                        <td><textarea rows="2"></textarea></td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="page-break"></div>

        <!-- 4. AKTIVITAS 2 -->
        <div class="mb-10">
            <h2 class="section-title">4. AKTIVITAS 2: EKSPERIMEN "SPONS EKONOMI"</h2>
            <div class="bg-yellow-50 p-4 rounded-lg mb-4 text-sm">
                <strong>Simulasi:</strong> Spons = Gaya Hidup/Keinginan | Air = Nikmat/Rezeki.
            </div>
            <table>
                <thead>
                    <tr>
                        <th width="40%">Aspek Pengamatan</th>
                        <th width="60%">Deskripsi / Hasil Pengamatan</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>Kondisi Spons Awal</td><td><textarea rows="2"></textarea></td></tr>
                    <tr><td>Reaksi Spons saat air ditambah terus</td><td><textarea rows="2"></textarea></td></tr>
                    <tr><td>Kondisi saat Spons (Keinginan) diperbesar</td><td><textarea rows="2"></textarea></td></tr>
                </tbody>
            </table>
            <div class="mt-4">
                <p class="font-bold text-sm mb-2">Kesimpulan Eksperimen:</p>
                <p class="text-sm italic text-gray-600 mb-2">Jika kita terus memperbesar 'Spons Keinginan' tanpa rasa syukur, apakah rezeki akan pernah terasa cukup?</p>
                <textarea rows="3" class="w-full p-2 border border-gray-200 rounded" placeholder="Tulis analisis kelompok di sini..."></textarea>
            </div>
        </div>

        <!-- 5. AKTIVITAS 3 -->
        <div class="mb-10">
            <h2 class="section-title">5. AKTIVITAS 3: REFLEKSI QS. IBRAHIM AYAT 7</h2>
            <table>
                <thead>
                    <tr>
                        <th>Potongan Ayat</th>
                        <th>Makna / Janji Allah</th>
                        <th>Contoh Nyata di Masyarakat</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="italic font-serif text-sm">Lain syakartum la-azidannakum</td>
                        <td class="text-xs">Jika bersyukur, Allah pasti akan menambah nikmat-Nya.</td>
                        <td><textarea rows="2"></textarea></td>
                    </tr>
                    <tr>
                        <td class="italic font-serif text-sm">Wala-in kafartum</td>
                        <td class="text-xs">Jika mengingkari nikmat (Kufur).</td>
                        <td><textarea rows="2"></textarea></td>
                    </tr>
                    <tr>
                        <td class="italic font-serif text-sm">Inna 'adzabi lasyadid</td>
                        <td class="text-xs">Sesungguhnya azab-Ku sangat pedih.</td>
                        <td><textarea rows="2"></textarea></td>
                    </tr>
                </tbody>
            </table>
        </div>

        <!-- 6. AKSI NYATA -->
        <div class="mb-10">
            <h2 class="section-title">6. RENCANA AKSI NYATA (SOLUSI)</h2>
            <p class="text-sm mb-4">Tuliskan 3 langkah nyata agar tidak terjebak gaya hidup kufur nikmat:</p>
            <div class="space-y-4">
                <div class="flex items-center">
                    <span class="bg-blue-500 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0">1</span>
                    <input type="text" placeholder="Langkah pertama...">
                </div>
                <div class="flex items-center">
                    <span class="bg-blue-500 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0">2</span>
                    <input type="text" placeholder="Langkah kedua...">
                </div>
                <div class="flex items-center">
                    <span class="bg-blue-500 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0">3</span>
                    <input type="text" placeholder="Langkah ketiga...">
                </div>
            </div>
        </div>

        <!-- Quote -->
        <div class="mt-12 text-center p-6 border-t-2 border-blue-50">
            <p class="italic text-blue-900 font-semibold">“Barangsiapa yang tidak mensyukuri yang sedikit, maka ia tidak akan mampu mensyukuri yang banyak.”</p>
            <p class="text-sm text-gray-500 mt-1">(HR. Ahmad)</p>
        </div>

    </div>

</body>
</html>
