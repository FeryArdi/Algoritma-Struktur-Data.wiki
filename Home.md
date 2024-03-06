
# Algoritma Struktur Data

Chapter 1:

Introduction To Algorithms
Algoritma merupakan sekumpulan perintah untuk menyelesaikan suatu masalah.

Sebuah contoh kasus, kita mencari satu kata yang berawalan huruf "K" dalam satu kamus, tapi dimana kamus tersebut kata perkata nya berurutan dari a-z, bagaimana kita akan menemukannya?

Binary Search merupakan algoritma yang dapat digunakan dalam masalah pencarian atau Search problem, Binary Search adalah algoritma yang inputannya berisi list yang berurutan. Jika angka yang kita masukkan terdapat dalam list maka binary search akan mengembalikan nilai angka tersebut, dan angka tidak terpenuhi maka akan mengembalikan nilai NULL.

Dalam kasus lain kita dapat menebak angka antara 1 - 100, jika anda menebak satu angka maka akan diberitahu apakah tebakan anda terlalu tinggi atau rendah. kita akan menyelesaikannya dengan menggunakan 2 contoh algoritma:

1. Simple Search
Simple Search bekerja dengan melakukan pencarian hingga menemukan angka yang dicari dari angka yang terkecil, jika angka yang menjadi jawaban adalah angga 100 maka algoritma tersebut akan mengeliminasi angka yang bukan jawaban secara berurutan dari 1-99, dan cara itu sangan memakan banyak waktu karena harus mengeliminasi satu persatu sampai tebakan benar. Jika list data semakin besar makan proses pencarian data akan semakin lama.

2. Binary Search
Disini Algoritma Binary Search memulai dengan mencari angkah tengah yaitu 50, jika salah maka akan diberitahu terlalu besar atau terlalu kecil. Misalnya terlalu kecil maka Algoritma Binary Search akan mengeliminasi angka dari 1-50, maka tersisa angka 50-100 dan akan dipilih angka 75 untuk nilai tengah dan akan terus diambil nilai tengah dari list tersebut hinggah menemukan angka yang dicari. dengan menggunakan Binary Search akan mengeliminasi angka sebanyak setengah dari angka yang ditebak. Jika jumlah angka 100, maka paling banyak menebak sebanyak 7 kali. Jadi secara umum jika kita menggunakan binary search untuk elemen sejumlah "N" maka akan dibutuhkan step sebanyak log2 N untuk step paling buruknya. Binary search hanya dapat digunakan jika list element sudah berurutan.

Contoh Code implementasi Binary Search pada python:
[Link Code](https://colab.research.google.com/drive/1glJVwYBLPFa8brAL4JnYV4mrlblV79zf?usp=drive_link)

Running Time

kita selalu diharuskan untuk memilih algoritma yang paling efisian dari segi waktu dan ukuran. Bagaimana kita dapat mengefisienkan algoritma Binary Search.
Pendekatan yang per

Big O Notation
adalah notasi khusus dapat kita gunakan untuk untuk mendeskripsikan seberapa cepat algoritma. Big O Notation dapat membantu membandingkan beberapa algoritma.

ada satu kasus yaitu bob akan menulis algoritma yang akan dijalan di bulan untuk melakukan perhitungan pendaratan dibulan. elemen yang dicari adalah 1.000.000.000 elemen, berarti bob akan membutuhkan, jika menggunkan simple search membutuhkan 1.000.000.000 kali pengecekan element membutuhkan waktu 11 hari , sedangan memakai binary search hanya membutuhkan 30 kali pengecekan dan dalam waktu 30ms.

Seiring peningkatan elemen bertambah besar peningkatan waktu binary search relatif sedikit atau tetap jauh lebih cepat  dibanding simple search yang jauh lebih lama. Big o notation tidak mengekspresikan dalam waktu, tapi mengekpresikan berapa lama algoritma itu berkembang. Notasi Big O adalah O(log n) atau O(n).

Algortima 1
menggambar 16 box satu persatu notasi big o notation sebanyak 16 operaasi, running time yang diperlukan adalah linier karena akan berbending lurus dengan box yang digambar.
Algoritma 2
menggabarkan box dengan cara melipat kertas. dengan 1 kali melipat kertas sama dengan 1 kali proses dan menghasilkan 2 box yang akan terus dilipat sebanyak 4 kali untuk membentuk 16 box karena 1 proses lipatan kertas akan menghasilkan 2 kalilipan dari box sebelumnya, big o notation dari algoritma ke 2 adalah O(log n)

Big o notation berbicara bagaimana kondisi terburuk meskipun jika menggunaakan simple search dapat menemukan elemen dengan cepat jika elemen tersebut berada pada list pertama. Berikut daftar Big O Notation dari yang tercepat sampai yang paling lambat.
1. O(log n) contoh Binary Search
2. O(n) Contoh Simple Search
3. O(n*log n) contoh quicksort
4. O(n^2) contoh selection sort
5. O(n!) contoh the traveling seles person

jika kita menggaambar 16 box lagi yang dihadapkan 5 jenis algoritma. jika 10 operasi selama 1 detik. jika memilih algoritma yang pertama kita melakukan 4 kali operasi karena log16 adalah 4 yang membutuhkan waktu 0,4 detik. bagaimana kita diminta untuk manggambar 1,024. kita dapat kalkulasikan sebagai log1,024 = 10
atau selama 1 detik. Algortima kedua maka akan dihasilakan 16 operasi untuk 6 box dan 1,024 operasi untuk 1,024 box. 

Kesimpulan Big O Notation
Jadi kecepatan algoritma tidak diukur dengan detik tetapi di ukur dengan berdasarkan pertumbuhan dari operasinya.

