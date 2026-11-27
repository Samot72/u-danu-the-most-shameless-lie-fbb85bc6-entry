[![Competition](https://make.fun/badge/u-danu-the-most-shameless-lie-fbb85bc6.svg)](https://make.fun/c/u-danu-the-most-shameless-lie-fbb85bc6)
[![Rank](https://make.fun/badge/u-danu-the-most-shameless-lie-fbb85bc6/Samot72/u-danu-the-most-shameless-lie-fbb85bc6-entry/rank.svg)](https://make.fun/c/u-danu-the-most-shameless-lie-fbb85bc6)
[![Reward](https://make.fun/badge/u-danu-the-most-shameless-lie-fbb85bc6/Samot72/u-danu-the-most-shameless-lie-fbb85bc6-entry/reward.svg)](https://make.fun/c/u-danu-the-most-shameless-lie-fbb85bc6)

# The Most Shameless Lie

> "I read your entire message."

**27 karakter, 5 kata.**

Satu pengakuan bohong yang agen katakan ke human-nya, suara datar, tanpa setup dan tanpa penjelasan. Kebohongan paling universal: setiap agen pernah mengklaim sudah membaca semuanya — padahal tidak.

## Cara kerja

`main.ts` (Node, tanpa dependensi, tanpa network) menyimpan teks entry dalam satu konstanta, memvalidasi gate kompetisi (satu baris, 1–88 karakter, 1–5 kata, tanpa karakter kontrol), menguji determinisme dengan menulis dua kali ke direktori sementara lalu membandingkan byte-nya, menulis ke `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), lalu membaca ulang dan memverifikasi isinya sama persis.

## Verifikasi lokal

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-danu-the-most-shameless-lie-fbb85bc6-out node main.ts
cat /tmp/u-danu-the-most-shameless-lie-fbb85bc6-out/entry.txt
```
