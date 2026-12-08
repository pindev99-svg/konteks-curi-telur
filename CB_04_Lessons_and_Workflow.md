# CB_04 — Lessons & Workflow (diperbarui 2026-12-09)

## Aturan kerja (pemilik)
- Prioritas: (1) hasil pasti jalan, (2) hemat token, (3) ide seru setelah 1–2 aman.
- **Reuse dulu**: UI wajib kit SPD (`C.panel`, `C.card`, `C.tabs`, `C.button`, `C.chip`, `C.bar`, `C.glyph`, `C.starRow`, `C.tile`, `C.sectionTitle`, `Kit.Detail`, `Kit.Toast`, `Feedback.Confirm`). Jangan bikin TextLabel/UIStroke manual sebagai kit baru — pemilik menilainya jelek. Cek Personal / Referensi 72625044223639 sebelum bikin layar baru.
- Teks UI English; laporan Bahasa Indonesia singkat: dikerjakan → hasil tes nyata → belum dites/risiko → 1 langkah berikut.
- Server authoritative (validasi tipe, jarak, kepemilikan, cooldown, rate).
- Jangan klaim berhasil tanpa playtest (`start_stop_play` + `get_console_output` + `screen_capture`).
- Jangan buat Place/Experience baru; `save_place` di akhir putaran; publish = pemilik; script dihapus → `ServerStorage.Backup_CB_<topik>_<tanggal>`.
- Yang disebut pemilik = keputusan pemilik; yang tidak = Claude putuskan lalu lapor. Tanya dulu sebelum menghapus fitur prototipe yang kegunaannya tidak jelas.

## Cara akses
- Kode hanya ada di Studio PC pemilik ("DESKTOP-MSSMHIL", folder `E:\Roblox\Dungeon`). Thread proyek memakai **Remote Control** di folder itu (MCP Roblox_Studio tersedia di sana). Doc lokal di `E:\Roblox\Dungeon\claude\`; salinan dokumen konteks disimpan di folder proyek bersama (CB_01–CB_05).

## Workflow MCP Roblox Studio
- Selalu `list_roblox_studios` dulu (studio_id berubah tiap sesi/restart). "mencuri telur" = Main, "Pribadi" = Personal, "Arena".
- `execute_luau` Edit/Server/Client = VM terpisah (`require` = instance baru). Sentuh service hidup lewat `ServerStorage.StealDev` (Main) / `ServerStorage.SynthDev` (Personal). Instance (GUI, part, remote) sama, jadi client VM boleh `FireServer`. `task.spawn` di execute Server tetap jalan setelah call selesai.
- Klik UI: `user_mouse_input` dengan `instance_path` (datamodel Client), beri `Name` unik dulu bila ambigu. Path: `SPD_Panels.Viewport.Root.Panels.<Name>.Header.Close`, tombol HUD `SPD_UI.Viewport.Root.HUD.NavGrid.<Id>`. Id: `Shop`=Mall, `Lobby`=Island, `Achievements`=Awards, `HallOfFame`=Fame, `Inventory`=Bag. Koordinat mouse ≠ koordinat screenshot.
- Sembunyikan panel saat tes di `SPD_Panels.Viewport.Root.Panels.<Nama>`, jangan anak ScreenGui (menyembunyikan seluruh Viewport).
- `script_read` per baris (`should_read_entire_file=false` + start/end line).
- Edit hanya di mode Edit (stop play dulu); `multi_edit` old_string persis. Blok besar: `ScriptEditorService:UpdateSourceAsync`. Samakan file antar-Place: edit sama lalu bandingkan panjang + hash.
- `script_grep` saat play bisa melewatkan ServerScriptService → cari lewat execute Server (`GetDescendants` + `Source:find`).
- **Plugin MCP ter-update** → playtest macet ("Start play hasn't finished yet", "Failed to load plugin … PlayServer"). Solusi: pemilik Shift+F5 → Ctrl+S → restart Studio. Jangan tutup sebelum Ctrl+S.
- Pindah banyak script antar-Place: clipboard antar-window gagal; siapkan `ServerStorage.XFER`, pemilik copy-paste manual. `AssetService:CreateAssetAsync` belum tersedia.
- Studio DataStore `SPD_PlayerProfiles_STUDIO_v1` dipakai 3 Place → data uji terbawa; bisa "took over stale session lock".
- Screenshot peta: lakukan di mode Edit (saat play area/streaming & panel menutupi).

## Pelajaran teknis (bug yang pernah terjadi)
1. Membuat UI dari nol (StealPanels manual) → jelek, ditolak. Pakai kit SPD.
2. Teks UI bahasa Indonesia → salah; harus English.
3. `StealConfig` hanya di Main; require di Personal/Arena = crash. Cek modul ada di Place target.
4. Kamera chase awal pakai CameraOffset + zoom → bos menutupi layar. Solusi kamera Scriptable runner (tinggi 22, mundur 25).
5. Rig bos tidak punya klip "Attack" (hanya Attack1–4) → `PlayAction("Attack")` diam, bos berdiri diam. Cek daftar klip rig.
6. `MonsterService.Hold` hanya hapus otak AI; rig tetap bisa `MoveDirect`/`FaceTowards`. Untuk mendekati pemain naikkan `rig.MoveSpeed` + batas waktu + teleport cadangan; abaikan flag `Blocked` basi 0.25 dtk pertama.
7. Posisi model beast di server sintesis = (0,0,0) karena habitat digerakkan di client → "blink ke tengah taman". Client kirim posisi yang terlihat, server terima jika di kandangnya.
8. ProximityPrompt di model bertingkat: cari atribut `Id` naik terus (Umbra Raven, Solflare Phoenix, Seraphis).
9. Beast besar (Astral Dragon, Eclipsion): jarak dari tepi tubuh (`Reach` = setengah bounding box, maks 14).
10. Skill Q/R mati karena StealService berhenti meneruskan permintaan skill ke PlayerSkillService.
11. Tile "Leave Dungeon" muncul karena role Steal ikut dihitung dungeon.
12. `IconFactory.Create` fallback "sparkle" untuk nama ikon tak dikenal.
13. Fungsi lokal Luau harus didefinisikan sebelum dipakai (mis. `hungerColor` di atas `renderGrid`).
14. `C.bar`: opsi `ShowText`, `Corner`, `Color`, `Name`, `Size`, `Position`, `AnchorPoint`, `Parent`; API `:Set(ratio,text,instant)`, `:SetColor`, `.Outline/.Fill/.Label`; di atas card `ZIndex = 2`.
15. Data client hanya membawa field dari builder server + `toRecord`; field baru (mis. `Frag`) tambah di keduanya di 3 Place.
16. HungerService hanya jalan di role pada `DrainInPlaceRoles` (Main=Steal, Personal=Other, Arena=Arena).
17. Radar gerbang sintesis dulu terlalu pendek (offset Out 5, radar 9/11).
18. ProgressionTestRunner Personal sempat require RuneService yang dipindah → diganti `nil :: any`.
19. Uji kejaran: `speed 0` (ws 16 < bos A1 18), teleport pemain ke (300,y,20), tunggu `workspace.ActiveMonsters.ARMORED_PANDA_7`, lalu `alert A1`; area aktif hanya bila ada pemain dekat.
20. `string.gsub` dengan pengganti berisi `%` error → pakai find/sub. `UIAssets.Images[key]` bisa string atau tabel sprite `{Image, Offset, Size}`.

## Alur tes standar
Edit (stop play) → `start_stop_play` → hook dev / remote dari Client → `get_console_output` bersih → `screen_capture` → stop → `save_place` → doc ringkasan.
