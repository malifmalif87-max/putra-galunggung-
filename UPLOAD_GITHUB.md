# Panduan Upload ke GitHub

## Step 1: Setup Git Local

Buka Command Prompt / PowerShell di folder `putra galunggung`, lalu jalankan:

```bash
# Inisialisasi git
git init

# Tambahkan semua file ke staging area
git add .

# Commit file pertama
git commit -m "Initial commit: UD Putra Galunggung website"
```

## Step 2: Hubungkan ke Remote Repository

```bash
# Tambahkan remote URL (ganti dengan URL repo Anda)
git remote add origin https://github.com/malifmalif87-max/putra-galunggung-.git

# Ubah branch default ke main (opsional)
git branch -M main

# Push ke GitHub
git push -u origin main
```

## Step 3: Deploy ke GitHub Pages (Gratis)

1. Buka repository di GitHub: https://github.com/malifmalif87-max/putra-galunggung-
2. Klik **Settings** → **Pages**
3. Di bagian "Source", pilih: **Deploy from a branch**
4. Pilih branch: **main**
5. Pilih folder: **/ (root)**
6. Klik **Save**
7. Website akan live di: `https://malifmalif87-max.github.io/putra-galunggung-/`

## Step 4: Update Konten

Setiap kali edit file:

```bash
# Cek perubahan
git status

# Stage perubahan
git add .

# Commit
git commit -m "Update: Deskripsi perubahan"

# Push ke GitHub
git push
```

## Alternatif Deploy (Tanpa GitHub Pages)

### Netlify (Recommended)
1. Buka https://netlify.com
2. Sign up dengan GitHub account
3. Pilih "New site from Git"
4. Hubungkan repository GitHub Anda
5. Klik Deploy
6. Website live secara otomatis

### Vercel
1. Buka https://vercel.com
2. Sign up dengan GitHub account
3. Pilih "New Project"
4. Import repository ini
5. Klik Deploy

## Tips

- Pastikan file `roster-beton.html` di root folder
- Commit message gunakan bahasa Inggris atau Bahasa Indonesia (konsisten)
- Update README.md jika ada perubahan signifikan
- Backup data penting sebelum push

## Troubleshooting

### Error: "repository not found"
- Pastikan URL GitHub benar
- Pastikan Anda sudah login di Git

### Error: "Permission denied"
- Setup SSH key untuk GitHub (recommended)
- Atau gunakan Personal Access Token

### File terlalu besar
- Gunakan `.gitignore` untuk exclude file besar
- Push hanya file penting (HTML, CSS, JS, dokumentasi)

---

**Untuk bantuan lebih lanjut:**
- 📞 WhatsApp: +62 851-0042-5254
- 📸 Instagram: @ud.putragalunggung
