# Sistem Persamaan Linear dan Representasi Matriks

**Pertemuan 1**

Banyak persoalan fisika berujung pada beberapa persamaan yang harus berlaku sekaligus. Di bagian ini kita pelajari cara menuliskan persamaan-persamaan itu, mencari selesaiannya, lalu meringkasnya menjadi sebuah matriks.

## Latar belakang

Tinjau sebuah mistar ringan yang ditumpu di tengahnya. Di atasnya diletakkan tiga benda. Satu benda diketahui bermassa 2 kg, sedangkan massa \(c\) dan \(h\) belum diketahui. Percobaan memberikan dua keadaan setimbang berikut.

![Dua keadaan setimbang. Keadaan 1: h berjarak 40 cm dan c berjarak 15 cm di kiri tumpuan, benda 2 kg berjarak 50 cm di kanan. Keadaan 2: c berjarak 25 cm di kiri tumpuan, benda 2 kg berjarak 25 cm dan h berjarak 50 cm di kanan.](timbangan.svg)

**Gambar 1.** Dua keadaan setimbang dengan benda yang sama. Skala tidak sebenarnya.

Bagaimana mengetahui nilai \(c\) dan \(h\)?

Mistar setimbang bila momen gaya di kiri tumpuan sama besar dengan momen gaya di kanannya. Setiap benda menyumbang momen gaya sebesar massa \(\times\, g\, \times\) jarak ke tumpuan. Karena \(g\) muncul di semua suku, ia dapat dicoret. Dengan massa dalam kg dan jarak dalam cm, keadaan 1 memberikan

$$
40h + 15c = 50 \cdot 2 = 100 ,
$$

dan keadaan 2 memberikan

$$
25c = 25 \cdot 2 + 50h \quad\Longrightarrow\quad -50h + 25c = 50 .
$$

Satu persamaan saja tidak cukup. Persamaan pertama, misalnya, dipenuhi oleh \(h = 2{,}5\) dan \(c = 0\), tetapi juga oleh \(h = 1\) dan \(c = 4\). Nilai \(c\) dan \(h\) yang kita cari harus memenuhi **kedua** persamaan itu sekaligus:

$$
\begin{aligned}
40h + 15c &= 100 \\
-50h + 25c &= 50 .
\end{aligned}
$$

Inilah contoh sistem persamaan linear. Kita akan kembali menyelesaikannya di akhir bagian ini.

## Persamaan linear

!!! note "Definisi: kombinasi linear"
    Suatu **kombinasi linear** dari \(x_1, x_2, \dots, x_n\) memiliki bentuk

    $$
    a_1x_1 + a_2x_2 + a_3x_3 + \dots + a_nx_n ,
    $$

    dengan \(a_1, a_2, \dots, a_n \in \mathbb{R}\) merupakan **koefisien** kombinasi.

!!! note "Definisi: persamaan linear"
    Suatu **persamaan linear** (PL) dalam peubah \(x_1, x_2, \dots, x_n\) memiliki bentuk

    $$
    a_1x_1 + a_2x_2 + a_3x_3 + \dots + a_nx_n = d ,
    $$

    dengan \(d \in \mathbb{R}\) merupakan tetapan.

Pada persamaan linear, setiap peubah hanya berpangkat satu dan tidak dikalikan dengan peubah lain. Jadi, \(3x + 2y = 7\) linear, sedangkan \(x^2 + y = 1\), \(xy = 4\), dan \(\sin x + y = 0\) tidak linear.

## Sistem persamaan linear dan selesaiannya

Susunan bilangan terurut \((s_1, s_2, \dots, s_n) \in \mathbb{R}^n\) disebut **selesaian** suatu persamaan linear apabila penggantian \(x_1 = s_1,\; x_2 = s_2,\; \dots,\; x_n = s_n\) menghasilkan pernyataan yang benar:

$$
a_1s_1 + a_2s_2 + a_3s_3 + \dots + a_ns_n = d .
$$

Urutannya penting. Pasangan \((1, 2)\) memenuhi \(3x + 2y = 7\), sedangkan \((2, 1)\) tidak.

**Sistem persamaan linear** (SPL) dengan \(m\) persamaan dan \(n\) peubah berbentuk

$$
\begin{aligned}
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 + \dots + a_{1n}x_n &= d_1 \\
a_{21}x_1 + a_{22}x_2 + a_{23}x_3 + \dots + a_{2n}x_n &= d_2 \\
&\;\;\vdots \\
a_{m1}x_1 + a_{m2}x_2 + a_{m3}x_3 + \dots + a_{mn}x_n &= d_m .
\end{aligned}
$$

Pada koefisien \(a_{ij}\), indeks pertama \(i\) menandai persamaan dan indeks kedua \(j\) menandai peubah. Susunan \((s_1, s_2, \dots, s_n)\) merupakan selesaian SPL jika ia menjadi selesaian bagi **seluruh** persamaan di dalamnya.

Jika \(d_1 = d_2 = \dots = d_m = 0\), sistem itu disebut **SPL homogen**. SPL homogen selalu memiliki sedikitnya satu selesaian, yaitu \(x_1 = x_2 = \dots = x_n = 0\).

## Mencari selesaian

SPL diselesaikan dengan mengubahnya sedikit demi sedikit menjadi sistem yang lebih sederhana. Ada tiga operasi yang boleh dilakukan:

1. menukar tempat dua PL;
2. mengalikan suatu PL dengan bilangan taknol;
3. menjumlahkan suatu PL dengan kelipatan PL yang lain, atau menguranginya.

Ketiga operasi ini dapat dibalik. Karena itu, sistem yang baru memiliki selesaian yang persis sama dengan sistem semula, apa pun urutan operasi yang dipilih.

!!! warning "Perhatikan"
    Pengali pada operasi kedua tidak boleh nol. Mengalikan PL dengan nol mengubahnya menjadi \(0 = 0\), sehingga keterangan yang dibawanya hilang dan tidak dapat dikembalikan.

### Contoh soal 1

Tentukan selesaian dari

$$
\begin{aligned}
2y + x &= 2 \\
-y + 3x &= 6 .
\end{aligned}
$$

**Penyelesaian.** Tulis kedua persamaan dengan urutan peubah yang sama, \(x\) lalu \(y\):

$$
\begin{aligned}
x + 2y &= 2 && \text{(P1)} \\
3x - y &= 6 && \text{(P2)}
\end{aligned}
$$

*Langkah 1.* Hilangkan \(x\) dari P2 dengan menghitung \(\text{P2} - 3\,\text{P1}\):

$$
(3x - y) - 3(x + 2y) = 6 - 3\cdot 2 \quad\Longrightarrow\quad -7y = 0 \quad\Longrightarrow\quad y = 0 .
$$

*Langkah 2.* Masukkan \(y = 0\) ke P1:

$$
x + 2\cdot 0 = 2 \quad\Longrightarrow\quad x = 2 .
$$

*Uji.* Untuk \((x, y) = (2, 0)\), P1 memberikan \(2 + 0 = 2\) dan P2 memberikan \(6 - 0 = 6\). Keduanya benar, jadi selesaiannya \((2, 0)\).

### Contoh soal 2

Tentukan selesaian dari

$$
\begin{aligned}
x + y - z &= 3 && \text{(P1)} \\
2x - y + 2z &= -3 && \text{(P2)} \\
-x + 3y + 2z &= 11 && \text{(P3)}
\end{aligned}
$$

**Penyelesaian.** *Langkah 1.* Hilangkan \(x\) dari P2 dan P3 dengan menghitung \(\text{P2} - 2\,\text{P1}\) dan \(\text{P3} + \text{P1}\):

$$
\begin{aligned}
x + y - z &= 3 \\
-3y + 4z &= -9 && \text{(P2 baru)} \\
4y + z &= 14 && \text{(P3 baru)}
\end{aligned}
$$

*Langkah 2.* Hilangkan \(y\) dari P3 dengan menghitung \(3\,\text{P3} + 4\,\text{P2}\):

$$
3(4y + z) + 4(-3y + 4z) = 3\cdot 14 + 4\cdot(-9) \quad\Longrightarrow\quad 19z = 6 \quad\Longrightarrow\quad z = \frac{6}{19} .
$$

*Langkah 3.* Substitusi mundur, dari bawah ke atas. Dari P3 pada langkah 1,

$$
4y = 14 - z = 14 - \frac{6}{19} = \frac{260}{19} \quad\Longrightarrow\quad y = \frac{65}{19} ,
$$

lalu dari P1,

$$
x = 3 - y + z = \frac{57}{19} - \frac{65}{19} + \frac{6}{19} = -\frac{2}{19} .
$$

*Uji.* P2 memberikan \(\dfrac{-4 - 65 + 12}{19} = -\dfrac{57}{19} = -3\), dan P3 memberikan \(\dfrac{2 + 195 + 12}{19} = \dfrac{209}{19} = 11\). Jadi, selesaiannya

$$
(x, y, z) = \left(-\frac{2}{19},\; \frac{65}{19},\; \frac{6}{19}\right) .
$$

## Tiga tipe selesaian

Tidak setiap SPL memiliki tepat satu selesaian. Ada tiga kemungkinan:

- selesaian tunggal;
- tak hingga banyaknya selesaian;
- tidak memiliki selesaian.

Untuk dua peubah, setiap PL adalah sebuah garis pada bidang \(xy\), dan selesaian SPL adalah titik yang dilalui semua garis itu.

![Tiga grafik. Kiri: dua garis berpotongan di titik (1, 2). Tengah: dua garis sejajar yang tidak berpotongan. Kanan: dua garis yang berimpit.](gambaran-geometris.svg)

**Gambar 2.** Gambaran geometris ketiga tipe selesaian.

Tipe itu juga terlihat dari perhitungannya.

| SPL | Operasi | Hasil | Artinya |
|---|---|---|---|
| \(3x+2y=7\), \(\;x-y=-1\) | \(\text{P1} + 2\,\text{P2}\) | \(5x = 5\) | garis berpotongan di \((1, 2)\) |
| \(3x+2y=7\), \(\;3x+2y=4\) | \(\text{P1} - \text{P2}\) | \(0 = 3\) | mustahil, garis sejajar |
| \(3x+2y=7\), \(\;6x+4y=14\) | \(\text{P2} - 2\,\text{P1}\) | \(0 = 0\) | selalu benar, garis berimpit |

Pada baris terakhir, satu peubah dapat dipilih bebas. Dengan \(y = t\), selesaiannya \(\left(\dfrac{7 - 2t}{3},\; t\right)\) untuk sembarang \(t \in \mathbb{R}\).

??? note "Mengapa tidak mungkin tepat dua selesaian?"
    Andaikan \(\mathbf{p}\) dan \(\mathbf{q}\) dua selesaian yang berbeda. Tinjau \(\mathbf{p} + t(\mathbf{q} - \mathbf{p})\) dengan \(t\) sembarang bilangan real. Jika dimasukkan ke ruas kiri persamaan ke-\(i\), hasilnya

    $$
    d_i + t(d_i - d_i) = d_i ,
    $$

    sehingga ia juga selesaian. Karena \(t\) sembarang, selesaiannya tak hingga banyaknya. Jadi, begitu ada dua selesaian, pasti ada tak hingga.

## Representasi matriks

Pada kedua contoh soal tadi, sekilas kita seolah melakukan operasi terhadap peubahnya. Padahal, yang kita olah hanyalah koefisien dan tetapan di ruas kanan. Lambang \(x\), \(y\), dan \(z\) tidak berubah sama sekali. Jadi, kita dapat menyingkirkannya terlebih dahulu dan menuliskan bilangannya saja.

Untuk Contoh soal 1, dengan kolom berurutan \(x\), \(y\), dan ruas kanan:

$$
\begin{aligned}
x + 2y &= 2 \\
3x - y &= 6
\end{aligned}
\qquad\longrightarrow\qquad
\left[\begin{array}{rr|r}
1 & 2 & 2 \\
3 & -1 & 6
\end{array}\right]
$$

Untuk Contoh soal 2:

$$
\begin{aligned}
x + y - z &= 3 \\
2x - y + 2z &= -3 \\
-x + 3y + 2z &= 11
\end{aligned}
\qquad\longrightarrow\qquad
\left[\begin{array}{rrr|r}
1 & 1 & -1 & 3 \\
2 & -1 & 2 & -3 \\
-1 & 3 & 2 & 11
\end{array}\right]
$$

Dari sinilah muncul gagasan tentang **matriks**, yaitu susunan bilangan dalam baris dan kolom. Bagian di kiri garis tegak disebut **matriks koefisien**, sedangkan keseluruhannya disebut **matriks lengkap** (*augmented matrix*).

!!! warning "Perhatikan"
    Setiap kolom harus mewakili peubah yang sama di semua baris. Samakan dulu urutan peubahnya sebelum menulis matriks. Jika suatu peubah tidak muncul dalam sebuah persamaan, koefisiennya ditulis 0.

Operasi pada persamaan kini menjadi operasi pada baris. Dengan \(B_i\) menyatakan baris ke-\(i\), penyelesaian Contoh soal 2 dapat ditulis ringkas:

$$
\left[\begin{array}{rrr|r}
1 & 1 & -1 & 3 \\
2 & -1 & 2 & -3 \\
-1 & 3 & 2 & 11
\end{array}\right]
\;\xrightarrow[B_3 + B_1]{B_2 - 2B_1}\;
\left[\begin{array}{rrr|r}
1 & 1 & -1 & 3 \\
0 & -3 & 4 & -9 \\
0 & 4 & 1 & 14
\end{array}\right]
\;\xrightarrow{3B_3 + 4B_2}\;
\left[\begin{array}{rrr|r}
1 & 1 & -1 & 3 \\
0 & -3 & 4 & -9 \\
0 & 0 & 19 & 6
\end{array}\right]
$$

Baris terakhir berbunyi \(19z = 6\), sama seperti hasil sebelumnya. Cara ini akan kita susun menjadi prosedur yang teratur pada pertemuan tentang eliminasi Gauss.

### Kembali ke mistar

Dengan urutan kolom \(h\), \(c\), dan ruas kanan, SPL dari Gambar 1 menjadi

$$
\left[\begin{array}{rr|r}
40 & 15 & 100 \\
-50 & 25 & 50
\end{array}\right]
\;\xrightarrow[\frac{1}{25}B_2]{\frac{1}{5}B_1}\;
\left[\begin{array}{rr|r}
8 & 3 & 20 \\
-2 & 1 & 2
\end{array}\right]
\;\xrightarrow{B_1 + 4B_2}\;
\left[\begin{array}{rr|r}
0 & 7 & 28 \\
-2 & 1 & 2
\end{array}\right]
$$

Baris pertama memberikan \(7c = 28\), sehingga \(c = 4\). Baris kedua memberikan \(-2h + 4 = 2\), sehingga \(h = 1\). Jadi, massa kedua benda itu adalah \(c = 4\) kg dan \(h = 1\) kg.

*Uji.* Keadaan 1: \(40\cdot 1 + 15\cdot 4 = 100\). Keadaan 2: \(25\cdot 4 = 100\) di kiri, dan \(25\cdot 2 + 50\cdot 1 = 100\) di kanan. Keduanya setimbang.

## Ringkasan

- SPL adalah kumpulan persamaan linear yang harus dipenuhi sekaligus.
- Menukar PL, mengalikannya dengan bilangan taknol, dan menjumlahkannya dengan kelipatan PL lain tidak mengubah selesaian.
- SPL memiliki selesaian tunggal, tak hingga banyaknya selesaian, atau tidak memiliki selesaian.
- Matriks lengkap menyimpan seluruh isi SPL tanpa menuliskan peubahnya.

## Latihan

**1.** Tulis matriks lengkap SPL berikut, lalu tentukan selesaiannya.

$$
\begin{aligned}
2x + y &= 5 \\
x - 3y &= -1
\end{aligned}
$$

??? note "Penyelesaian"
    Matriks lengkapnya, dan operasi \(B_1 - 2B_2\) untuk menghilangkan \(x\) dari baris pertama:

    $$
    \left[\begin{array}{rr|r}
    2 & 1 & 5 \\
    1 & -3 & -1
    \end{array}\right]
    \;\xrightarrow{B_1 - 2B_2}\;
    \left[\begin{array}{rr|r}
    0 & 7 & 7 \\
    1 & -3 & -1
    \end{array}\right]
    $$

    Baris pertama memberikan \(7y = 7\), sehingga \(y = 1\). Baris kedua memberikan \(x - 3 = -1\), sehingga \(x = 2\).

    *Uji.* \(2\cdot 2 + 1 = 5\) dan \(2 - 3 = -1\). Selesaiannya \((2, 1)\).

**2.** Tinjau SPL

$$
\begin{aligned}
x + 2y &= 3 \\
2x + ky &= \ell
\end{aligned}
$$

dengan \(k\) dan \(\ell\) tetapan. Untuk nilai \(k\) dan \(\ell\) berapakah SPL ini memiliki selesaian tunggal, tidak memiliki selesaian, dan memiliki tak hingga banyaknya selesaian?

??? note "Penyelesaian"
    Hitung \(\text{P2} - 2\,\text{P1}\):

    $$
    (k - 4)\,y = \ell - 6 .
    $$

    - Jika \(k \neq 4\), kedua ruas dapat dibagi \(k - 4\), sehingga \(y\) hanya memiliki satu nilai. Selesaiannya tunggal.
    - Jika \(k = 4\) dan \(\ell \neq 6\), persamaannya menjadi \(0 = \ell - 6 \neq 0\), yang mustahil. SPL tidak memiliki selesaian.
    - Jika \(k = 4\) dan \(\ell = 6\), persamaannya menjadi \(0 = 0\). Selesaiannya tak hingga banyaknya.

**3.** Sebuah baterai 10 V dirangkai seri dengan hambatan \(2\,\Omega\), kemudian arusnya bercabang ke hambatan \(4\,\Omega\) dan \(2\,\Omega\) yang tersusun paralel. Arus dari baterai adalah \(I_1\), arus pada hambatan \(4\,\Omega\) adalah \(I_2\), dan arus pada cabang \(2\,\Omega\) adalah \(I_3\). Susun SPL untuk ketiga arus itu dengan hukum Kirchhoff, lalu tentukan nilainya.

??? note "Penyelesaian"
    Hukum arus di titik cabang memberikan \(I_1 = I_2 + I_3\). Hukum tegangan pada simpal yang memuat baterai dan hambatan \(4\,\Omega\) memberikan \(2I_1 + 4I_2 = 10\). Kedua cabang paralel bertegangan sama, sehingga \(4I_2 = 2I_3\). Dengan urutan kolom \(I_1, I_2, I_3\):

    $$
    \left[\begin{array}{rrr|r}
    1 & -1 & -1 & 0 \\
    2 & 4 & 0 & 10 \\
    0 & 4 & -2 & 0
    \end{array}\right]
    \;\xrightarrow{B_2 - 2B_1}\;
    \left[\begin{array}{rrr|r}
    1 & -1 & -1 & 0 \\
    0 & 6 & 2 & 10 \\
    0 & 4 & -2 & 0
    \end{array}\right]
    \;\xrightarrow{B_2 + B_3}\;
    \left[\begin{array}{rrr|r}
    1 & -1 & -1 & 0 \\
    0 & 10 & 0 & 10 \\
    0 & 4 & -2 & 0
    \end{array}\right]
    $$

    Baris kedua memberikan \(I_2 = 1\) A. Baris ketiga memberikan \(4\cdot 1 = 2I_3\), sehingga \(I_3 = 2\) A. Baris pertama memberikan \(I_1 = I_2 + I_3 = 3\) A.

    *Uji.* \(2\cdot 3 + 4\cdot 1 = 10\) V, sesuai tegangan baterai.

Soal latihan lainnya tersedia di LMS.

## Rujukan

- J. Hefferon, *Linear Algebra*. Sumber masalah mistar pada Gambar 1 dan contoh SPL pada Gambar 2, yang digambar ulang untuk catatan ini.
