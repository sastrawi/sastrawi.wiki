Stemming Bahasa Indonesia
-------------------------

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

Sumber : Asian J. (2007) “Effective Techniques for Indonesian Text Retrieval”. PhD thesis School of Computer Science and Information Technology RMIT University Australia


Sastrawi Stemmer
----------------

Seperti tertulis di Readme, Sastrawi stemmer merupakan sebuah library stemmer sederhana yang didesain untuk dapat digunakan secara mudah. Meski begitu, Sastrawi stemmer berusaha menyelesaikan persoalan-persoalan di atas.

Ada beberapa algoritma Stemming Bahasa Indonesia, semuanya menghadapi tantangan yang serupa. Sastrawi stemmer menerapkan algoritma yang berbasis Nazief dan Adriani, kemudian ditingkatkan oleh Algoritma CS (Confix Stripping), kemudian ditingkatkan lagi oleh algortima ECS (Enhanced Confix Stripping), lalu ditingkatkan lagi oleh Modified ECS.

Dengan menggunakan algoritma-algoritma tersebut, banyak persoalan stemming berhasil diatasi:
- mencegah overstemming dengan kamus kata dasar
- mencegah understemming dengan aturan-aturan tambahan
- kata bentuk jamak berhasil distem: Buku-buku -> buku

Saat ini, Sastrawi stemmer memiliki lebih dari 40 aturan pemenggalan, dapat dilihat di functional test: https://github.com/sastrawi/sastrawi/blob/master/tests/SastrawiFunctionalTest/Stemmer/StemmerTest.php#L49

Belum semua permasalahan di atas terselesaikan:

- Word-Sense Ambiguity : berikan menjadi ber-ikan atau beri-kan? berdesakan menjadi ber-desa-kan atau ber-desak-an?

  Untuk menyelesaikan soal ini, proses stemming akan membutuhkan konteks yang lebih utuh. Sastrawi belum berencana akan ke arah sana, karena hal itu akan membuat library menjadi tidak sederhana lagi. Selain itu, akan dibutuhkan corpus, yang akan membuat instalasi library menjadi lebih rumit. Di sini saya ingin mendengar pendapat pengguna Sastrawi, apakah kerumitan yang ditimbulkan, sebanding dengan naiknya success rate stemmer yang mungkin tidak banyak?

- Pengguna Bahasa Indonesia tidak konsisten dalam menentukan stem (secara manual), seperti apakah "adalah" menjadi "ada", atau "sebagai" menjadi "bagai". Soal ini tidak bisa diselesaikan, karena kita tidak sepakat terhadap hasilnya.

- Akronim dan Proper Noun : seperti pemilu harusnya tidak distem menjadi pe-milu, dan nama orang Abdullah seharusnya tidak distem menjadi abdul. Soal ini menurut saya di luar fungsi stemmer. Fungsi untuk mengenali proper noun berada pada komponen NLP lainnya yaitu NER (Named Entity Recognizer). Sebelum distem, kata tersebut dikenali dulu apakah merupakan Proper Noun. Jika merupakan proper noun, tidak perlu distem menggunakan (Sastrawi) stemmer.

