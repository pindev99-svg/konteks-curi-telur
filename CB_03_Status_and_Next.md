# CB_03 — Status & Next (diperbarui 2026-12-09)

## Versi tersimpan (belum ada yang dipublish; publish = pemilik)
| Place | Versi | Catatan |
|---|---|---|
| Main "mencuri telur" (124584450603144) | **v66** | putaran 1–5 lengkap |
| Personal "Pribadi" (98903603610158) | setelah v42 (Ctrl+S pemilik) | putaran 4–5, dites setelah restart |
| Arena (97923560675913) | setelah v15 (Ctrl+S pemilik) | putaran 4–5, dites setelah restart |
| Referensi (72625044223639) | v4 | tidak diubah |

## Riwayat putaran
- **P1 (Main v46–47)**: HUD ringkas ala mockup (avatar berbingkai emas + bar HP kecil, chip Speed/Sword/Pens, hotbar berbingkai emas), Hall of Fame Arena saja, Island: tombol "Go to My Island" + kunjungan via kode unik, Hatchery & Leave Dungeon dihapus, ikon kalender Daily Reward & medali Awards ber-outline hitam, Prototype Tools dipangkas.
- **P3 (Main v54)**: skill Q/R diperbaiki, sistem malam, kejaran = balapan speed, bos kebal tanpa bar HP, bar monster 3× lebih pendek.
- **P4 (Main v61, Arena v15, Personal v42)**: fix jinakkan (prompt model bertingkat + jangkauan beast besar), rune dihapus, check-in hari 7 = pedang, lari otomatis saat dikejar, sintesis jalan lewat rute dengan pintu/gerbang otomatis.
- **P5 (Main v66 + Personal/Arena)**: bos memukul 5× setelah tabrakan + bintang pusing, Fullness hanya turun di Arena, Star Progress menggantikan Fuse/Promotion.

## Sudah dites nyata (Studio)
- Kejaran A1 (pemain 16 vs bos 18): bos lari 55→7 stud ±1.6 dtk, 5 pukulan, HP 1000→0 ±2.3 dtk, mati oleh pukulan; bintang muncul saat stun, hilang saat mati. Speed 26 lolos (gap 17→52).
- Malam via hook: stat ×1.5, lighting malam, chip Night, koin 8→12.
- Jinakkan 22/22 spesies.
- Visit kode salah ditolak; kode sendiri teleport ke Personal.
- Sintesis 4 beast pergi/pulang, 0 lompatan/teleport; Synthesize → frag → "STAR 1 > STAR 2 1%".
- Arena vs bot "Enceladus": menang KO, +20 trofi, Fullness 100→85.
- Menu Beasts: Fullness 75→60, Sidr +40% → 100; Star Progress 12/25 = 12%; tanpa Fuse/Promotion.
- Check-in hari 7: Asura → Crimson; semua dimiliki → 10.000 Mana Stone.
- Prototype Tools: +Mana, reset check-in, Save Now, simulasi Phone 844x390.
- Console bersih di 3 Place.

## Belum dites
- Perangkat sentuh asli (thumbstick, tombol skill, TouchGui disembunyikan saat kejaran), Device Emulator ponsel.
- Kejaran A21–A4 dan pada malam.
- Peluang telur malam grade 3+.
- Klaim hari 7 di Personal (kode identik Main).
- Arena 2 pemain nyata, teleport live, kunjungan pulau 2 akun, pembelian Robux live, HoF terisi (MemoryStore/OrderedDataStore live).
- Beast KO di match nyata (-10%).

## Masalah terbuka
1. Layar Synthesis: tombol bawah (Send / Synthesize / Return All) melebar keluar panel, tombol ke-3 terpotong.
2. BeastSlots HUD (Slot1–5 ProgressRing) ada di tree tapi tidak tampak — cek memang disembunyikan atau bug.
3. Arena: BeastScreen tak bisa dibuka; Fullness hanya terlihat di Main/Personal.
4. Route Fuse/Promote masih aktif di server (tidak dipanggil UI).
5. Personal: HoF masih punya tab Dungeon, panel Island masih tile Hatchery, Prototype Tools belum dipangkas (perubahan P1 hanya di Main).
6. Inventory/Beasts masih berbasis data SPD; tile Island Farm & Decorate nonaktif di Main.
7. Data uji Studio: B4 Crystal Colossus Frag 1, trofi 20. Stop play tanpa release → session lock ±2–3 menit.
8. Beast lama 2–4 copy turun ke ★1 karena ambang baru.

## Keputusan menunggu pemilik
1. Fallback 10.000 Mana Stone bila semua pedang hari 7 dimiliki?
2. Pedang Legend (Solar/Gaia) ikut urutan hari 7 setelah Zephyr?
3. (Usulan) Fullness Arena -15% / -10% KO sudah cocok?
4. (Usulan) Matikan route Fuse/Promote di server?

## Langkah & ide berikut
1. Rapikan tombol bawah layar Synthesis.
2. Uji kejaran A21–A4 dan malam.
3. Ide: tab "Speed" di Hall of Fame (data `CB_SpeedTop` sudah ada); "Recent Islands" (5 kode terakhir); notifikasi "Your Beast is being stolen!"; juice stun (suara boing, slow-mo 0.3 dtk pukulan terakhir); badge "Hungry!" saat Fullness < 50%; papan Hall of Fame fisik di safe zone; efek "STAR UP" saat sintesis.
