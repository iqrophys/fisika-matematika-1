# Invers Matriks

Invers \(A^{-1}\) membatalkan kerja matriks \(A\): \(A^{-1}A = AA^{-1} = I\). Invers ada hanya bila \(\det A \neq 0\).

## Rumus adjoin

$$
A^{-1} = \frac{1}{\det A}\,\operatorname{adj}(A)
$$

Adjoin adalah transpos dari matriks kofaktor. Untuk matriks \(2\times 2\), hasilnya ringkas:

$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad-bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}
$$

## Contoh

Untuk \(A = \begin{pmatrix} 2 & 1 \\ 5 & 3 \end{pmatrix}\), determinannya \(2\cdot 3 - 1\cdot 5 = 1\), sehingga

$$
A^{-1} = \begin{pmatrix} 3 & -1 \\ -5 & 2 \end{pmatrix} .
$$

!!! warning "Periksa hasilnya"
    Kalikan kembali \(A^{-1}A\). Kalau hasilnya bukan matriks identitas, biasanya ada tanda kofaktor yang tertukar.
