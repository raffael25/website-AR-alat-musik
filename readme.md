# cara jalankan
Install dependency
npm install

Menjalankan project
npm run dev

Build project
npm run build

Preview hasil build
npm run preview

**Tutorial Deploy Online**

- **Deploy via GitHub Pages (otomatis, menggunakan workflow):**
	1. Push repository ke GitHub (branch `main` atau `master`).
	2. Workflow GitHub Actions yang ditambahkan akan menjalankan `npm ci` dan `npm run build`, lalu menerbitkan isi folder `dist` ke GitHub Pages.
	3. Setelah workflow selesai, situs akan tersedia di `https://<username>.github.io/<repo>/` (ganti `<username>` dan `<repo>` sesuai akun Anda).

- **Deploy via Netlify:**
	1. Buat site baru di Netlify dan pilih repo GitHub Anda, atau gunakan drag-and-drop deploy.
	2. Jika terhubung ke repo, gunakan `npm run build` sebagai perintah build dan `dist` sebagai folder publik.

- **Langkah cepat (lokal -> build -> cek):**

```bash
# install
npm install

# jalankan dev server
npm run dev

# build untuk produksi
npm run build

# preview hasil build
npm run preview
```

- **Catatan:**
	- Project ini menggunakan Vite; hasil produksi ada di folder `dist` setelah `npm run build`.
	- Jika ingin domain khusus, konfigurasikan di pengaturan GitHub Pages atau Netlify.

