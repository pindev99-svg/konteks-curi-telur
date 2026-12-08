# CB_01 — Game Overview: Curi Beast (diperbarui 2026-12-09, setelah putaran 5)

## Identitas
- Nama kerja **Curi Beast** ("mencuri telur"); nama publik belum diputuskan. Pemilik: akun "erpaan99" (UserId 11445981104), bikin model 3D sendiri (Blender), suka mekanik logis, ingin game ramai & cepat jadi.
- Dibangun di atas *Superhuman Portal Dungeon* (SPD); kode UI/combat/data SPD dipakai ulang.
- Universe 10781945362, 3 Place utama:
  - **Main** "mencuri telur" (124584450603144) — hub + dunia telur, PlaceRole `Steal`.
  - **Personal / Pribadi** (98903603610158) — pulau pribadi, PlaceRole `Other`.
  - **Arena** (97923560675913) — adu 5 beast PvP/bot, PlaceRole `Arena`.
  - **Referensi** (72625044223639) — salinan MainLobby SPD, sumber layar matang, bukan untuk pemain.
- Kode ada di Roblox Studio pada PC pemilik (folder kerja `E:\Roblox\Dungeon`, doc lokal di `claude\`). Dikerjakan lewat Remote Control + MCP Roblox_Studio.
- Teks pemain = English. Bicara dengan pemilik = Bahasa Indonesia.
- Mata uang **Mana Stone** (tetes biru), top-up Robux. Gaya kartun cerah; UI = kit SPD (panel navy, bingkai emas, tombol permen, tile ikon ber-badge). Detail visual: CB_05.

## Loop inti (Main)
1. **Safe zone** (tanpa monster): beli buah & pedang di Mall, naikkan **Speed** di treadmill (x1…x50), level pedang naik dari kill.
2. **Area monster**: A1 Bamboo Forest → A21 Ice Temple / A22 Hell Temple → A3 Anubis Temple → A4 Dark Temple. Makin jauh makin kuat & grade makin bagus.
3. **Telur meteor** tiap 8–15 dtk (maks 3, +1 per 2 pemain, batas 8). Pukul 3x → **beast liar**.
4. **Jinakkan**: lempar buah dari hotbar (slot 1–6: Fig 2 poin, Pomegranate 5, Sidr 10, Melon 20, Cactus 40, Dragon Fruit 80) sampai `Need` grade: Rare 10, Elite 25, Epic 60, Legend 150, Mythos 400. MinTier buah: Epic ≥2, Legend ≥3, Mythos ≥4. Semua 22 spesies bisa diberi makan (prompt E).
5. **Tamed!** Beast mengikuti. Di luar safe zone → **bos area bangun** (roar + cut-scene ±3.5 dtk). Toast "Tamed! The <area> boss woke up - RUN to the safe zone!"
6. **Kejaran bos = balapan kecepatan**: bos mulai 20 stud di belakang. Speed bos A1 18, A21/A22 24, A3 32, A4 42 (×1.15 malam). Pemain **lari otomatis** ke safe zone (analog/gerak & lompat manual diblok, skill F/Q/R tetap bisa). Lebih cepat → lolos. Sama/lebih lambat → bos menutup jarak (min 3 stud/s) dan **menabrak**. Panel atas "BOSS N STUDS BEHIND" + "Boss is faster than you! (x vs y)" / "You're faster - keep running!".
7. **Tertangkap**: terlempar 1.1 dtk → stun ("CAUGHT BY THE BOSS! / Stunned!") + 5 bintang pusing berputar di atas kepala → bos lari ke pemain (≥30 stud/s) dan memukul **5× cepat** (jeda 0.5 dtk, Attack1/2/3 + VFX khas bos, angka "-200" merah) → pukulan ke-5 pasti membunuh → beast bawaan lepas jadi liar.
8. **Safe zone**: "Safe! Send your Beast to your island or release it." → **Send to Island** (tanpa pindah place) atau **Release**. Maks 10 beast dimiliki (chip PENS x/10).
9. **Monster biasa**: kill → Mana Stone (Normal 8 / Elite 25) + XP pedang. Skill pedang ATTACK (LMB/F), TWIN FANG (Q), TRI-EDGE (R). **Bos kebal**, tanpa bar HP. Bar HP monster lain pendek (50 px), tanpa angka.

## Siang/Malam (StealNight, Main)
Siang 360 dtk, malam 180 dtk, fade 10 dtk. Malam: monster HP/Dmg ×1.5, speed ×1.15, deteksi ×1.4, koin ×1.5, telur lebih sering (×0.75 interval) & grade lebih bagus (EggBoost 1.8), cut-scene bos ×0.6. Toast "Night has fallen! Monsters are enraged" / "Dawn breaks - the monsters calm down". Chip HUD "DAY m:ss" (matahari) / "Night" (bulan ungu).

## Pulau Pribadi (Personal)
- 10 kandang (BeastSafariPark), Island Farm 24 petak, **Synthesis Chamber** (kubah kaca utara), plaza air mancur, dermaga, KeepersHut, Gazebo.
- Akses pengunjung Friends Only / Public / Private; pengunjung hanya melihat.
- **Kunjungi pulau orang lewat kode unik** (IslandCode = UserId base36): panel Island di Main menampilkan "YOUR ISLAND CODE" + kolom "Enter island code" + Visit; server validasi kode, akses & kapasitas.
- **Sintesis**: pilih ≤10 beast → jalan sendiri kandang → gerbang (buka otomatis) → avenue → mengitari air mancur → pintu chamber (buka otomatis) → lingkaran sihir. **Synthesize** gabung ke beast terkuat: grade sama = +copy; 1 grade di bawah = +5 fragmen; ≥2 di bawah = +1 fragmen; **25 fragmen = 1 copy**. Pulang lewat rute sama.

## Bintang beast
Copies kumulatif ★1=1, ★2=5, ★3=15, ★4=35, ★5=75. Pengali stat ★1 1.00 / 1.15 / 1.35 / 1.65 / 2.00 (speed tidak naik). Bintang naik **otomatis lewat sintesis**; Fuse & Grade Promotion dihapus dari menu Beasts; ada bar **Star Progress** = (Copies + Frag/25) di antara ambang.

## Fullness (dulu Hunger)
0–100%, baru 100. **Tidak turun karena waktu.** Turun hanya setelah match Arena: -15% per beast yang bertarung, -10% lagi jika KO. <50%: semua stat -30%; 0%: tidak mau bertarung. Isi ulang dengan buah di menu Beasts (+40…+80%).

## Arena
Main → tile **Arena** → "Beast Arena": tim 5 slot (3 Active + 2 Reserve, tombol Auto) → **Find Opponent** (antrian lintas server, bot setelah 20 dtk; Studio 4 dtk) → teleport ke Arena. Match 3 menit, 3 aktif otomatis, cadangan swap (cooldown 8 dtk). Menang +20 trofi (Elo). Musim (mis. 2026-Q4); Top 10 dapat Mana Stone (Hall of Fame).

## Fitur pendukung
- **Daily Reward (7-Day Check-in)**: 1 hadiah/24 jam, bolong tidak reset. Hari 1–6 buah. **Hari 7 = pedang bergilir** Asura (Elite) → Crimson → Glacier → Zephyr (Epic), tanpa pedang ikan & Raijin; yang sudah dimiliki dilewati (`CheckIn.SwordIdx`); semua dimiliki → 10.000 Mana Stone.
- **Awards**: tab Taming / Combat / Island / Power / Arena, 75 prestasi.
- **Hall of Fame** (Main): hanya papan Arena musim (tab Dungeon dihapus).
- **Mall**: Swords / Beast Food (Taming Fruit) / Mana Stone (di Main).
- **Rune dihapus total** (putaran 4): UI & route hilang di 3 Place; script di `ServerStorage.Backup_CB_Rune_2026-12-08`; data lama tetap di profil.
- **Prototype Tools** (Studio/akun dev saja), di Main tinggal: +5,000 Mana Stone, Check-in reset Day 1, Save Now, Layout simulation.

## Keputusan pemilik (wajib dihormati)
- Semua menu pakai kit UI SPD; jangan bikin kit sendiri. UI English.
- 3 Place (Main, Personal, Arena); kirim beast ke pulau tanpa pindah place; 5 copy se-grade untuk ★2; sintesis lewat tombol kirim (beast jalan sendiri, maks 10).
- Kejaran bos = balapan speed murni, lari otomatis, tabrak → stun → dipukul bertubi-tubi sampai mati. Bos kebal tanpa bar HP. Skill pedang Q/R tetap dipakai.
- Sistem malam di Main. Fullness turun hanya karena Arena. Bintang hanya dari sintesis. Rune dihapus. Check-in hari 7 = pedang.
- Prototype Tools dipangkas (bukan dihapus).
- Tile HUD Main: Mall, Island, Arena, Awards, Fame, Menu; kalender check-in kiri bar Mana Stone; "+" top-up.
- **Menunggu jawaban**: (1) fallback 10.000 Mana Stone hari 7; (2) pedang Legend (Solar/Gaia) ikut urutan hari 7?
