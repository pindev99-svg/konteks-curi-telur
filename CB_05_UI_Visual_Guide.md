# CB_05 — UI & Visual Guide (dari screenshot Studio 2026-12-09, viewport ±1147x793)

Tujuan: membayangkan tampilan game hanya dari teks. Bila Main dan Personal berbeda, ditandai.

## Gaya umum (kit SPD)
- **Panel**: kotak navy bergradien halus, bingkai emas tipis, ornamen sudut emas; wajik emas di tengah garis bawah judul dan di tengah tepi bawah panel. Judul di tengah atas: ikon tile + teks tebal kuning-krem ber-outline gelap. Tombol tutup = kotak merah membulat "X" putih di kanan atas. Latar game di belakang panel digelapkan.
- **Tombol**: utama kuning-oranye "permen" (gradien, teks gelap, ikon ✓/+); sekunder navy berbingkai; nonaktif abu.
- **Tab**: terpilih = pil oranye terang + ikon; lainnya teks putih + ikon.
- **Card item/beast**: kotak membulat, latar sunburst warna grade (Rare biru, Elite hijau, Special ungu, Epic oranye/merah, Legend emas, Mythos merah muda), gambar besar di tengah, bawah label grade kecil berwarna + nama tebal putih; kanan atas badge "xN"/"Owned 1"/ikon peran; terpilih = bingkai emas tebal + centang kiri atas.
- **Tile menu/HUD**: kotak membulat berwarna cerah bergradien, kilau ✦ di sudut kiri atas, ikon kartun besar ber-outline hitam tebal, label putih tebal ber-outline di bawah.
- **Chip**: pil kecil berwarna dengan ikon. **Bar**: pil gelap, isi gradien (hijau Fullness/HP, emas Star Progress), teks putih tengah.
- **Toast**: atas tengah (Good hijau, Bad/Danger merah, Info biru).

## HUD Main ("mencuri telur") — landscape ponsel
- **Kiri atas** (di bawah tombol Roblox): avatar pemain dalam bingkai persegi emas dengan potret bulat bercincin emas, wajik emas kiri & kanan; pil merah "HP" + ikon hati menimpa tepi bawah bingkai.
- **Kiri tengah**: 4 chip stat bertumpuk rapat (pil navy berbingkai emas, badge bulat berwarna di kiri, label kecil + nilai besar): SPEED "29.9" (» biru) · SWORD "Lv 2" (pedang merah-oranye) · PENS "9/10" (rumah hijau) · DAY "5:40" (matahari kuning; malam "Night" + bulan sabit ungu).
- **Atas tengah**: pil kecil coklat-emas "MAIN HUB" (ikon portal ungu). Admin: tag nama "Admin" oranye melayang di atas kepala.
- **Kanan atas**: ikon kalender check-in (angka hari, badge merah "!") di kiri pil mata uang navy "34,143" bertetes biru + tombol kotak kuning "+" (Top Up); di bawahnya tombol pink "PROTOTYPE TOOLS" (dev saja).
- **Kanan**: grid tile 2 kolom × 3: Mall (merah, toko berkanopi) · Island (tosca, pulau bertunas) / Arena (biru, dua pedang bersilang) · Awards (ungu, medali) / Fame (biru, piala) · Menu (emas, tiga garis).
- **Kanan bawah**: tombol bulat skill Roblox mobile + tombol lompat.
- **Bawah tengah**: baris hint skill "ATTACK [LMB / F]" (merah), "TWIN FANG [Q]" (biru), "TRI-EDGE [R]" (biru); di bawahnya **hotbar buah** 6 slot dalam panel gelap berbingkai emas, sudut berornamen, wajik di atas/bawah/kiri/kanan. Slot: kotak emas kecil bernomor 1–6 di kiri atas, gambar buah, "xN" kanan bawah, latar warna tier: 1 Fig (hijau), 2 Pomegranate (biru), 3 Sidr (ungu), 4 Melon (coklat/emas), 5 Cactus Fruit (merah), 6 Dragon Fruit (pink). Terpilih = bingkai kuning.
- **Carry**: saat membawa beast di safe zone muncul panel Send to Island / Release.
- **Dikejar bos**: panel atas "BOSS N STUDS BEHIND" + bar jarak, teks "Boss is faster than you! (20.7 vs 16)" atau "You're faster - keep running!"; kamera runner (belakang-atas, tinggi); thumbstick disembunyikan.
- **Tertangkap**: layar "CAUGHT BY THE BOSS!" / "Stunned!" + kilat merah + guncangan; 5 bintang emas berputar di atas kepala; "-200" merah melayang tiap pukulan.
- Monster biasa: bar HP kecil 50 px di atas kepala tanpa angka. Bos: tanpa bar.

## HUD Personal (pulau)
- Kanan atas sama (kalender, Mana Stone, PROTOTYPE TOOLS) tanpa "+".
- Grid 4×2: Bag (coklat, tas) · Beasts (hijau, tapak) · Mall (merah) · Farm (hijau muda, tunas) / Island (biru) · Synth (ungu, ✦) · Fame (biru, piala) · Settings (abu, gear).
- Atas tengah "MAIN HUB" + teks ungu status sintesis "Send Beasts to the magic circle (0/2)".
- Tanpa kartu pemain, chip stat, dan hotbar.

## HUD Arena
- Kiri atas: kartu pemain (avatar, nama, 🏆 trofi, 5 titik status beast hijau/merah/abu) + "VS" kuning + kartu lawan (avatar planet ungu, nama mis. "Enceladus", 🏆).
- Atas tengah: pil timer "2:47" + status ("Fight!" / "erpaan99 wins!").
- Kanan atas: Mana Stone + tombol "☰ Menu" (Settings, Surrender, Prototype).
- Kiri: "ACTIVE" + 3 lingkaran potret beast dengan ring HP hijau dan "%" (merah bila rendah); "RESERVE" + 2 lingkaran.
- Akhir: panel "VICTORY" kuning besar, "vs Enceladus", "All Beasts knocked out.", "+20 trophies -> 20", tombol kuning "Return to Lobby".
- Dunia: stadion bundar malam berbintang, cincin oranye-emas, lantai bercahaya pola oktagon cyan, pilar biru-emas, bulan.

## Layar (panel)
- **Menu (Main)**: grid 5×2 tile besar: Inventory (coklat, koper) · Beasts (hijau, tapak) · Mall (merah) · Hall of Fame (biru, piala) · Island (tosca) / Arena (merah-pink, pedang) · Awards (ungu, medali ber-outline hitam) · Daily Reward (pink, kalender ber-outline hitam) · Settings (abu, gear) · Prototype (pink, labu; dev). Leave Dungeon sudah dihapus.
- **Beast Collection**: filter dropdown "Grade: All", "Role: All", "Element: All", "Sort: Power", toggle "Owned" (oranye) / "All 22"; teks "Owned 3 / 22 species - 3 Beasts".
  - Kiri: grid card beast; tiap card nama + grade, ikon peran kanan atas, slot aktif = centang emas kiri atas; di bawah gambar **bar Fullness tipis** (hijau; oranye <50%; merah 0%) lalu strip 5 bintang (wajik emas = terisi).
  - Kanan (detail): potret bulat besar + nama emas; chip grade/peran/elemen; bintang + "1 owned"; "Power Index 160 - SPC_002"; **STATS** 2×2 (STRENGTH, MAX HP, AGILITY, SPEED) + teks kecil "From BaseStats: Star x1.00…"; **STAR PROGRESS** bar emas "STAR 1 > STAR 2 12%" + "1 copy + 12/25 fragments - next star at 5 copies. Stars rise automatically through Synthesis." (★5: "STAR 5 - MAX"); **FULLNESS** "Well fed - full strength" / "Hungry - all stats -30%" / "Starving…" + bar "85%" + grid 2 kolom kartu makanan (ikon + xN | nama | "+40%" hijau) + teks aturan Arena; **Skill**; tombol kuning lebar "✓ Set Active" / "Remove (Slot N)". Tidak ada Fusion/Grade Promotion.
- **Mall**: judul + pil saldo + X; tab (Main) Swords / Beast Food / Mana Stone (Personal masih punya Potions/Seeds); kiri grid card 3 kolom (Basic Sword Rare "OWNED", Asura Elite 5,000, Crimson/Glacier/Zephyr Epic 10,000, Solar Legend…), harga di pil gelap bertetes biru; kanan detail (ikon besar, nama emas, chip grade/"Weapons"/"Owned 1", deskripsi, "Status Owned", "You can own at most 1…", tombol abu "Owned" / kuning "Buy").
- **Inventory**: tab All / Weapons / Potions / Eggs / Beast Food / Seeds / Other; kolom "Search..." + "8 items"; grid card 4 kolom (badge hijau "EQUIPPED", "x9"); kanan kosong "i" + "Select an item to see its details."
- **7-Day Check-in**: subjudul "One reward every 24 hours. Missing a day never resets your progress."; 7 kartu tinggi DAY 1–DAY 7 (DAY 7 lebih lebar) berisi ikon + "x25" + nama; kartu siap = pil hijau "READY" + bingkai emas; DAY 7 = pedang (mis. "Crimson Sword x1"); tombol kuning "✦ Claim Day 1".
- **Personal Island (Main)**: kiri kartu "erpaan99's Island" (avatar, chip "Owner", "Friends Only"); **VISITOR ACCESS** radio Friends Only / Public / Private (terpilih: bingkai kuning, radio kuning); teks aturan pengunjung. Kanan **ISLAND**: tombol kuning "Go to My Island", tile Farm (nonaktif), Beasts, Decorate (abu, "not designed yet"); **YOUR ISLAND CODE** kode besar bisa diseleksi; kolom "Enter island code" + tombol Visit; **VISITORS**; **VISIT ISLANDS** + Refresh. (Versi Personal: tombol "Return to Main Hub", masih ada tile Hatchery, "PLAYERS ON THIS ISLAND".)
- **Hall of Fame (Main)**: langsung papan Arena tanpa tab; "Season 2026-Q4 · ends in 23d 17h", kanan "Your trophies: 0" kuning; kolom RANK / PLAYER / TROPHIES / REWARD; kosong = piala abu + "No arena champions this season yet. Win arena fights to claim a spot!" (Personal masih tab Arena/Dungeon.)
- **Awards**: tab Taming / Combat / Island / Power / Arena; "0 / 75 completed - 7 ready to claim"; baris: ikon, judul, bar hijau "10 / 10", "Reward: 100 Mana Stone", tombol kuning "✓ Claim" atau pil "0%".
- **Beast Arena (Main)**: kiri piala besar, "20 TROPHIES", "1 W 1 L", "Season 2026-Q4", "Top 10 each season win Mana Stone.", tombol "Hall of Fame"; kanan **TEAM** 5 kotak "+" (3 "Active" biru, 2 "Reserve" emas) + "1-3 fight first, the rest are reserves - tap to remove"; **YOUR BEASTS - tap to add**; bawah "✦ Auto" + kuning "Find Opponent". Saat mencari: pill pencarian, layar VS, loading.
- **Synthesis (Personal)**: "3 Beasts - 0 selected - 0 at the chamber (max 10)" + "+ Auto Pick"; card beast badge "1/5" + pil "In pen"; kanan tile ungu "Synthesis Chamber", chip "0 selected"/"0 ready", penjelasan copy/fragmen; bawah "Send (0)", "Synthesize", "Return All" (tombol ke-3 terpotong — bug).
- **Island Farm (Personal)**: grid petak coklat "#1 + Tap to plant / Empty plot"; "Ready 0 · Growing 0 · Producing 0 · Empty 24", "⚙ Auto: OFF", "Harvest All"; kanan "PLOT #1 … Choose a seed: / No seeds. Buy some in the Mall." + "Buy Seeds".
- **Settings**: tab General / Controls / Display; AUDIO slider emas Music Volume 70%, Sound Effects 80%, toggle hijau Interaction Sounds ON; INTERFACE UI Scale 100%; STAFF; bawah "Reset to Default" (biru) + "✓ Done" (kuning).
- **Prototype Tools (Main)**: chip "PROTOTYPE"; tombol +5,000 Mana Stone, Check-in: reset Day 1, Save Now, Layout simulation (Phone / Small / Tall phone / Tablet / Real viewport). (Personal masih versi lama: Take 150 Damage, Heal, +250 EXP, Victory/Defeat, Dungeon Portal, Grant Beasts, dll.)

## Dunia
- **Main**: satu pulau panjang melayang di langit biru cerah, memanjang ke +X, awan putih di tepi.
  - **Safe zone** (X 0–200): spawn barat (x 35), jalan paving + air mancur (x 120); aula **TREADMILLS** beratap biru di kanan/selatan (6 treadmill x1…x50 berjajar, papan "x2 SPEED"); **SHOP** pagoda beratap merah dengan kanopi merah-putih di kiri/utara; lampu taman, pohon, rumput, bola emas bercahaya di jalan; batas = gerbang torii (x 200).
  - **A1 Bamboo Forest** (x ±273, bos Armored Panda) → cincin jembatan: **A21 Ice Temple** kiri (salju, kristal es, Frost Yeti) / **A22 Hell Temple** kanan (lantai hitam-oranye lava, Magma Demon King) → **A3 Anubis Temple** (gurun pasir-emas, x ±640, Anubis) → **A4 Dark Temple** (ungu-hitam, kristal magenta, x ±800, Oni).
  - Malam: langit gelap biru-ungu, ambient redup.
- **Personal**: pulau bundar berpasir/berumput, laut tosca, tebing batu. Tengah plaza bundar + air mancur biru; utara kubah kaca **Synthesis Chamber** (lantai gelap, lingkaran sihir pink/kuning/cyan, pintu ganda ter-tween); timur 10 kandang berpagar (2 baris × 5, kolam kecil, gerbang "Open Gate") kiri-kanan avenue; barat farm 24 petak (4×6); barat daya KeepersHut; selatan dermaga + jalan papan (WelcomePier); tenggara laguna; pinggir palem & pelampung batas.
- **Arena**: stadion bundar malam berbintang (lihat HUD Arena).
