***- PT. ALAMOS GOLD.INC -***

PT ALAMOS GOLD INC merupakan suatu perusahaan yang bergerak dibidang industri pertambangan khususnya dibidang "emas". perusahaan ini sendiri telah diatur Oleh Business Corporation Act (Ontario) sehingga perusahaan tersebut resmi. perusahaan ini didirikan Toronto, Canada. saham pada perusahaan ini telah terdaftar Bursa Efek Toronto (TSX:AGI) dan Bursa Efek New York (NYSE:AGI). 
alasan saya mengambil perusahaan ini adalar, perusahaan ini saham bergerak secara terus meningkat sehingga dapat dikelola dengan baik, dengan menggunakan metode simulasi monte Carlo saya lebih mudas mensimulasikan prediksi saham tersebut. 
 
kita akan melihat terlebih dahulu harga sahamnya sehingga dapat diolah, namun disini arena saya menggunakan payton jadi harus instal terlebih dahulu.
saya mengambil data dari tanggal 13 Desember 2023 sampai 12 Desember 2024``

***- Simulasi Monte Carlo -***

Simulasi Monte Carlo adalah sebuah metode numerik yang digunakan sebagai deskripsi hasi statistika yang biasanya digunakan untuk memecahkan suatu permasalahan dan mengoptimalkan dari berbagai ketidkpastian. Metode ini juga sering digunakan untuk menganalisa, mengoptimalkan, dari berbagai masalah dengan bilangan acak untuk sebuhu simulasi. prediksi haag saham ini dapat dilakukan untuk menganalisasis harga saham untuk kedepan dengan mengikuti pola skokastik untuk menghasilkan solusi pendekatan model matematika persamaan Diferensial (PDS) dengan menghasilkan solusi untuk memperkirakan harca saham kedepannya bedasarkan nihai return dari periode sebelumnya.

***- Tujuan Penelitian -*** 

Untuk mensimulasikan pergerakkan saham PT> Alamos Gold inc. (AGI) menggunakan metode model arga saham dengen menggunakan metode simulasi monte carki dengin menggunakan harga saham selama setahun.

***- Bahasa Pemrograman -***

saya menggunakan Bahasa Mengrograman Phyton sebagai bahan untuk menganalisis


-----------------------------------------------------------------------------------------------

Hasil :

*** Harga Penutian Saham ***

![output](https://github.com/user-attachments/assets/55942c5e-a056-4624-a818-ac40c04ce48f)


Penjelasan : 

- Awal tahun (2024-Q1) = harga saham mengalami peurunan hingga mencapai titik terendah sekitaran bulan maret. Ini menunjukkan kemungkinan adanya tekanana bearish dipasar
- Pertengahan tahun(2024-Q1/Q2) = setelah maret, harga saham mulai pulih dan bergerak naik yang cukup konsistem, mencapai puncak pada pertengahan hingga akhir tahun.
- Akhir tahun (2024-Q4) = harga saham cenderung tetap tinggi dengan fluktasi cukup kecil, menunjukkan potensi stabilitas atau konsolidasi

*** Simulasi Log Returns ***

dengan rumus fisika sebagai berikut : 
            Menghitung Nilai Return R(t) = ln (s(t))/((t-1))

![output1](https://github.com/user-attachments/assets/cb04fe04-475b-4ba9-ae55-edfca8e9b016)

Penjelasan:

Pada visualisai ini dapatdisimpulkan bahwa volatilitas terlihat cukup tinggi dengan fluktasi harian berkisar antara -0.06 hingga +0.06 dengan mayoritak pergerakan terkonsentarasi kisaran +2%.

*** Simulasi Histogram Return Saham ***

Volatilitas saham ini konsistem tegkendali sehingga menghasilkan histogram distribusi return:

![output2](https://github.com/user-attachments/assets/46a89311-2fd8-4f4c-864a-b146452fe3af)

Terlihat pada pola diatas bahwa distribusi tersebut normal, dengan puncak kepadatan tertinggi berada disekitar rerun 0%. Distribusi ini menunjukkan sifat leptokuprosis ringan, dengan ditandai puncak sedikit lebih tinggi dari kurva normal teoritis dan ekor distribusi yang lebih tingg diharpkan dalam distribusi normal sempurna. Sehingga dapat disimpulkan bahwa: 

sehingga dapat disimpulkan *** distribusi harga prediksi Monte Carlo *** :

![output3](https://github.com/user-attachments/assets/0c8cc640-bf3f-43a5-a44e-aa5b4d96e071)

Terlihat pada pola diatas bahwa distribusi tersebut normal, dengan puncak kepadatan tertinggi berada disekitar rerun 0%. Distribusi ini menunjukkan sifat leptokuprosis ringan, dengan ditandai puncak sedikit lebih tinggi dari kurva normal teoritis dan ekor distribusi yang lebih tingg diharpkan dalam distribusi normal sempurna. Sehingga dapat disimpulkan bahwa: 

Hasil dari visualisasi diatas dengan prediksi monte carlo:

•	Harga actual saat ini : $19.55

•	Rata-rata prediksi = $19.61

•	Batas bawah (95% confidence : %17.82

•	Batas atas((95% confidence): $21.54 Distribusi prediksi menunjukkan kecenderungan harga bergerak dalam rentang $18-22, dengan probabilitas tertinggi di sekitar $19.50-20.00.

Dengan peroleh nilai uji kolmogrov-smirnov (KS):

•	Statistika KS : 0.05877

•	P-value : 0.5877

Dan UJI Jarque-Bera:

•	Statistika JB : 5.0263

•	P-Value : 0.0810

Interprestasi : Data Return mengikuti distribusi normal (P-value > 0.05)
Sehingga dapat disimpulkan bahwa prediksi monte carlo dengan akurasi tinggi menunjukkan harga AGI berpotensi stabil disekitar $19.61, dengan rentang aman antara $17.82 hingga $21.54 dan harga actual $19.55 berada dalam interval kepercayaan 95% mengkonfirmasi keakuratan model prediksi. Seuai dengan hasil uji normalitas (KS dan Jarque-Bera) yang menvaliadasi distribusi normal return saham, untuk mendukung reabilitas dari sebuah analisis tehnikal dan fundamental. Sehingga dapat, mengkombinasi AGI sebagai instrument investasi dengan profil resiko return yang seimbang.

dapat dihasilkan spss sebesar:

<img width="453" alt="Screenshot 2025-02-05 at 2 27 51 PM" src="https://github.com/user-attachments/assets/e2e27acb-c1b0-45ca-b60d-1b62951620a4" />

Bedasarkan table diatas, nilai pvalue 0.04922 > 0.05 data return saham AGI mengikuti distribusi normal, mendukung asumsi untuk analisis lanjutan dan pemodelan keuangan

Setelah mendapatkan nilai ekspetasi return dan volatilitas, maka selanjutnya perhitungan MAPE  dengan rumus: 
                 MAPE = (1/n) ∑_(t=1)^n▒|x_(t-f_t )/x_t ┤ 

Dimana Xt adalah data aktual pada periode (t) tertentu, Ft adalah nilai prediksi pada periode (t) tertentu dan n adalah jumlah data.

<img width="344" alt="Screenshot 2025-02-05 at 2 33 30 PM" src="https://github.com/user-attachments/assets/39e5bb5a-d6b5-47fb-b31e-cce98838df30" />
 
Bedasarkan data diatas data disimpulkan Bahia total dari MAPE atalha sebagai berikut: 

<img width="558" alt="Screenshot 2025-02-05 at 2 34 50 PM" src="https://github.com/user-attachments/assets/f7a437bf-ef7e-44b9-bfe4-8d62c4f391c0" />

dengan nilai dengan μ= 0.0018 AGI.

Model prediksi harga saham AGI, meskipun tidak sempurna, menunjukkan bahwa model ini cukup efektif untuk memperkirakan pergerakan harga saham dengan tingkat kesalahan yang relatif rendah. Fluktuasi harga yang terjadi menunjukkan volatilitas pasar yang khas, yang mungkin dipengaruhi oleh faktor eksternal yang tidak selalu dapat diprediksi dengan model matematis. Meskipun demikian, MAPE yang tercatat sebesar 5.74% memberikan indikasi bahwa model ini cukup andal dalam meramalkan harga saham dengan tingkat ketepatan yang baik, dan dengan sedikit perbaikan, kesalahan prediksi bisa lebih diminimalkan.


*** Menvisualisasikan Perbandingan Harga Saham Sebenarnya vs Simulasi Monte Carlo ***

<img width="576" alt="Screenshot 2025-02-05 at 2 37 12 PM" src="https://github.com/user-attachments/assets/aec8a092-4e57-4849-a3d7-76a4438a3e0c" />

Grafik harga saham AGI harian dan harga hasil
simulasi Monte Carlo dengan μ = 0.0018 dan σ = 0212

-selesai-

