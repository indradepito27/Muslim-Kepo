# MuslimKepo — Portal Islami

Starter website Jekyll untuk GitHub Pages.

## Sebelum upload
1. Buka `_config.yml`.
2. Ganti `USERNAME` pada `url` dengan username GitHub kamu.
3. Jika nama repository bukan `muslimkepo`, ubah `baseurl` menjadi `/NAMA-REPO`.
4. Jika memakai repository khusus `USERNAME.github.io`, ubah `baseurl: ""`.

## Upload ke GitHub
Buat repository public bernama `muslimkepo`, lalu upload seluruh isi folder ini ke root repository.
Buka Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → Folder: /(root) → Save.
Tunggu build selesai. Alamat umumnya: `https://USERNAME.github.io/muslimkepo/`.

## Menambah artikel dari HP
1. Buka repository GitHub → folder `_posts`.
2. Pilih Add file → Create new file.
3. Nama file wajib: `YYYY-MM-DD-judul-artikel.md`.
4. Isi dengan format contoh:

---
layout: post
title: "Judul artikel"
date: 2026-12-02 09:00:00 +0800
categories: doa
excerpt: Ringkasan singkat artikel.
---

Tulis isi artikel di sini dalam Markdown.

5. Tekan Commit changes. Setelah GitHub Pages selesai membangun, artikel tampil di website.

Kategori yang disarankan: doa, sunnah, adab, kisah, pengetahuan.

## Catatan
GitHub Pages pada paket gratis memerlukan repository public. Situs ini statis; tidak ada panel admin/login bawaan. Artikel dikelola melalui editor file GitHub. Jangan memasukkan data pribadi atau rahasia ke repository public.
