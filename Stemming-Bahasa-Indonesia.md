_Stemming_ (atau mungkin lebih tepatnya _lemmatization_?) adalah proses mengubah kata berimbuhan menjadi kata dasar. Aturan-aturan bahasa diterapkan untuk menanggalkan imbuhan-imbuhan itu.

Contohnya:

- membetulkan -> betul
- berpegangan -> pegang

Ada banyak persoalan yang dihadapi pada proses _stemming_ Bahasa Indonesia, di antaranya yaitu:

- Imbuhan pada Bahasa Indonesia cukup kompleks, terdiri dari:
  - Prefiks, imbuhan di depan kata: **ber**-tiga
  - Suffiks, imbuhan di akhir kata: makan-**an**
  - Konfiks, imbuhan di depan dan di akhir kata: **per**-ubah-**an**
  - Infiks, imbuhan di tengah kata: k**em**ilau.
  - Imbuhan dari bahasa asing: final-**isasi**, sosial-**isasi**
  - Aturan perubahan prefiks, seperti (me-) menjadi (meng-, mem-, men-, meny-)

- Word-Sense Ambiguity (Ambiguitas Rasa Kata), yaitu satu kata dapat memiliki dua makna (seperti misalnya homonim), dan berasal dari kata dasar yang berbeda. Contohnya:
  - Berikan -> Ber-ikan
  - Berikan -> Beri-kan

- Overstemming
  - Kata berikan berdasarkan aturan pemenggalan, dapat dipenggal menjadi Ber-i-kan. Menjadi kata dasar i. Untuk mencegah overstemming, algoritma membutuhkan daftar kata dasar. Jika kata yang dipenggal ada di kata dasar, hentikan proses pemenggalan.

- Understemming
  - Mengecek -> menjadi meng-ecek, seharusnya menge-cek. Hal ini dapat disebabkan karena pada kamus kata dasar, ecek juga merupakan kata dasar.

- Ketergantungan terhadap kamus / daftar kata dasar
  - Untuk mencegah overstemming, algoritma menjadi tergantung pada kata dasar. Adanya kekurangan atau kelebihan pada kata dasar dapat menyebabkan overstemming atau understemming.

- Pengguna Bahasa Indonesia tidak konsisten dalam menentukan stem (secara manual)
  - Kita, manusia, juga kadang berbeda pendapat dalam menentukan stem sebuah kata. Contohnya, apakah "adalah" merupakan kata berimbuhan dari kata dasar "ada"? Apakah "bagian" adalah kata berimbuhan dari kata dasar "bagi"?

- Kata bentuk jamak = buku-buku (kata dasar nya buku)
- Kata serapan dari bahasa asing = mengakomodir -> meng-akomodir
- Kesalahan penulisan = penambahanan, harusnya penambahan, sehingga tidak dapat distem.
- Akronim = pemilu distem menjadi pe-milu.
- Proper Noun (Nama Benda), misal nama orang, nama kota: Abdullah distem menjadi abdul, seharusnya tidak distem.


Sastrawi Stemmer
----------------

