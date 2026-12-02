# Rencana Implementasi: Portofolio Minimalis Modern (Welcome.svelte)

Dokumen ini merinci rencana teknis untuk menerapkan struktur portofolio terinspirasi dari referensi [wahyusyahputra.com](https://wahyusyahputra.com/) dengan penyesuaian:

1. Menambahkan **line/border** pada container luar halaman.
2. Menghapus subjudul **"Popular videos on Pixel Developer"** (serta opsi penanganan konten videonya).
3. Mengadopsi struktur portofolio terbaik untuk developer (Hero, Availability, Featured Projects, Work Experience, Tech Stack, Contact).

---

## Deskripsi Tujuan

Mengubah halaman utama default [Welcome.svelte](file:///home/maspati/Dokumen/portfolio/resources/js/pages/Welcome.svelte) menjadi website portofolio pribadi yang responsif, bersih (_minimalist_), dan terstruktur rapi menggunakan **Inertia.js v3**, **Svelte 5** (Runes syntax), dan **Tailwind CSS v4**.

```mermaid
graph TD
    A[Root Page: Welcome.svelte] --> B[Outer Container: max-w-3xl with border-x]
    B --> C[Header / Hero Section]
    C --> C1[Profile Avatar & Name]
    C --> C2[Status Badge: Available for Work]
    C --> C3[Short Bio & Social Links]
    B --> D[Featured Projects Section]
    D --> D1[Project Cards with Live Demo & Github]
    B --> E[Work Experience & Career]
    B --> F[Skills & Technologies]
    B --> G[Contact / Footer Section]
```

---

## User Review Required

> [!IMPORTANT]
> **Keputusan terkait Bagian Video:**
> Pada referensi asli terdapat seksi video YouTube dengan subjudul _"Popular videos on Pixel Developer"_.
>
> - **Opsi 1 (Disarankan jika Anda tidak memproduksi video/kursus):** Menghapus seluruh seksi video dan menggantinya dengan seksi **Featured Projects** yang lebih relevan untuk portofolio software engineer / web developer.
> - **Opsi 2 (Jika Anda memiliki video proyek/demo):** Menghapus subjudul _"Popular videos on Pixel Developer"_, lalu mengganti judulnya menjadi _"Featured Project Demos"_ atau _"Showcase"_ dan menghubungkannya ke video/demo karya Anda sendiri.

> [!TIP]
> **Gaya Border Container:**
> Menggunakan **Opsi A: Vertical Side Borders (`border-x border-border`)**. Desain ini memberikan garis pembatas vertikal halus di sisi kiri dan kanan pada layar tablet/desktop, sangat identik dengan gaya portofolio modern (seperti Vercel, Linear, dan Tailwind Labs).

---

## Open Questions

1. **Apakah Anda ingin menghapus seluruh seksi video YouTube**, ataukah ingin mempertahankan komponen video tetapi dengan judul & video demo milik Anda sendiri?
2. **Data Profil Pribadi**: Apakah Anda ingin kita mengisi data awal (Nama, Bio, Foto, Link Sosial) dengan data Anda, atau menggunakan struktur placeholder modular yang siap Anda isi?

---

## Proposed Changes

### Frontend Page & Components

#### [MODIFY] `resources/js/pages/Welcome.svelte`

- Mengganti template bawaan Laravel starter kit dengan struktur layout portofolio.
- Membungkus seluruh halaman dalam kontainer luar berbatas garis:
    ```html
    <div
        class="flex min-h-screen flex-col items-center bg-background text-foreground"
    >
        <main
            class="flex min-h-screen w-full max-w-3xl flex-col gap-12 border-x border-border px-6 py-12 sm:px-10"
        >
            <!-- Sections -->
        </main>
    </div>
    ```
- Mengimplementasikan seksi-seksi utama:
    1. **Hero**:
        - Nama, role / spesialisasi (e.g. _Full Stack Developer_).
        - Availability Badge dengan status pulse animasi hijau:
            ```html
            <span
                class="inline-flex items-center gap-1.5 rounded-full border border-emerald-500/20 bg-emerald-500/10 px-3 py-1 text-xs font-medium text-emerald-600 dark:text-emerald-400"
            >
                <span
                    class="h-1.5 w-1.5 animate-pulse rounded-full bg-emerald-500"
                ></span>
                Available for new opportunities
            </span>
            ```
        - Deskripsi singkat dan tombol navigasi / link (GitHub, LinkedIn, Email, Resume).
    2. **Featured Projects**:
        - Grid atau list kartu proyek dengan judul, deskripsi ringkas, tag teknologi, link demo, dan link repo.
    3. **Work Experience / Journey**:
        - Timeline ringkas peran profesional, perusahaan, tahun, dan deskripsi kontribusi.
    4. **Skills & Tech Stack**:
        - Tag atau pill badges yang rapi untuk bahasa pemrograman dan framework.
    5. **Footer / Contact CTA**:
        - Area kontak langsung dan hak cipta.

---

## Verification Plan

### Automated Tests

1. **Pemeriksaan Tipe Svelte & TypeScript**:
    ```bash
    npm run types:check
    ```
2. **Build Test (Vite Asset Bundler)**:
    ```bash
    npm run build
    ```
3. **Pest PHP & Laravel Test Suite**:
    ```bash
    php artisan test --compact
    ```

### Manual Verification

1. Jalankan development server:
    ```bash
    composer run dev
    ```
2. Buka `http://localhost:8000` pada browser.
3. Periksa tampilan visual:
    - Garis sisi kiri dan kanan (`border-x`) tampak jelas dan proporsional di resolusi desktop.
    - Pada resolusi mobile, kontainer menyesuaikan secara responsif tanpa overflow horizontal.
    - Teks subjudul _"Popular videos on Pixel Developer"_ sudah tidak ada.
    - Uji tampilan tema terang (Light Mode) dan gelap (Dark Mode) untuk memastikan kontras border dan background optimal.
