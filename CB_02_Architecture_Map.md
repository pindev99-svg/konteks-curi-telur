# CB_02 — Architecture Map (diperbarui 2026-12-09)

## Struktur umum (sama di 3 Place, warisan SPD)
- `ServerScriptService`: `ServerBootstrap`, `DevTools` (test runner), `AntiFallRescue` (Main), `Server/`:
  - `Config` (CombatConfig, DataConfig, DevAccessConfig, HallOfFameConfig, StaffConfig, TravelConfig…)
  - `Data` (ProfileStore, ProfileSchema — kunci tak dikenal dipertahankan, ProfileMigrations, DataStoreBackend, MockBackend)
  - `Services` (PlayerDataService, InventoryService, CurrencyService, BeastCollectionService, HungerService, CheckInService, MallService, FarmService, PotionService, RobuxPurchaseService…)
  - `Net` (RemoteRouter, RateLimiter); `Combat` (CombatService, MonsterService, MonsterAI, KinematicRig, MonsterAttackCue, PlayerCombatService, PlayerSkillService, BeastAI…)
  - `Dungeon` (PlaceRole, SessionRegistry… sisa SPD); `Util` (Logger, DevAccess, StealStats)
- `StarterPlayerScripts`: `ClientBootstrap`; `Controllers/` (UIController, StealController, CombatFeedbackController…); `UI/` (Components, ScreenKit, Navigation, IconFactory, ItemArt, BeastArt, Feedback, ProgressRing, Responsive, `Screens/*`); `Adapters/` (DataAdapters, ServerAdapter, PrototypeAdapter).
- `ReplicatedStorage.Shared`: `Config/` (BeastConfig, HungerConfig, ItemConfig, UIConfig, CheckInConfig, ArenaConfig, MallConfig, AchievementConfig, **StealConfig hanya di Main**); `Modules/` (BeastStats, BeastProgression, PlaceFeatures, Signal, VFXPool…); `Net/Protocol`.
- **Alur data**: server `PlayerDataService.builders.<Domain>` → ProfileSync → client `ServerAdapter.toRecord` → `DataAdapters` (`Data.Beasts.*`…) → Screens. Aksi = `RemoteRouter` (route per domain, rate-limit, validasi server). Field baru harus ditambah di builder server **dan** `toRecord` client, di tiap Place.
- Menu baru = screen di `UI/Screens` + daftar `UIController.SCREENS` + tile di `HUDScreen` (NAV per role) / `MenuScreen`. `PlaceFeatures.HiddenInSteal` menyembunyikan fitur di Main.

## Main (Steal)
### `Server/Steal/`
- **StealService** — RemoteEvent `Remotes.Steal` (`{A=action,…}`; server→client `{A="Note"}` toast, `{A="Throw"}` visual). Atribut Player `Steal_*` (Coins, Speed, SwordLv/Xp/Need, Swords, Equipped, Owned, Treads, AchReady, IslandCode, Carry, CarrySafe, Chased, OnTread, ChaseGap, BossSpeed, BossFaster, Caught). Profil `profile.Steal = {SpeedPts, SwordLv, SwordXp, Treads, Gift, ArenaTeam, Stats, Ach, Frag}`. Send to Island, XP pedang, formasi arena, prestasi. Meneruskan permintaan skill pedang ke PlayerSkillService (sempat putus → Q/R mati; sudah disambung).
- **Dev hook** `ServerStorage.StealDev:Invoke(cmd,…)`: `egg` areaId · `beast` sp, grade, pos · `kill` area, cat, n · `coins` n · `night`/`day` [dtk] · `speed` pts · `alert` areaId · `checkin` claims, idx · `beasttest` speciesId, frag, ko (set fragmen + `HungerService.ArenaCost`).
- **StealEggs** — telur meteor, beast liar/jinak/dilepas, Feed, Release, TakeCarried; folder `workspace.StealEggs`/`StealBeasts`; jangkauan Feed = 16 + `Reach` (setengah bounding box, maks 14); prompt cari atribut `Id` naik terus di model bertingkat.
- **StealAreas** — geometri zona, pack monster, bos tidur, Alert/Calm, kejaran (auto-run, speed race). Bos `Damageable=false`, atribut `Steal_Boss`. `ATTACK_CLIPS={"Attack1","Attack2","Attack3"}`, `BOSS_HIT_FX` per bos, `stepUpTo()` (bos lari ke pemain, macet >3 dtk → teleport ke samping).
- **StealNight** — atribut ReplicatedStorage `CB_Night` (bool) + `CB_PhaseEnds`; lighting di-fade.
- **StealAchievements** (Stats/Ach), **IslandRegistry** (MemoryStore pulau buka, kode = UserId base36; `World/IslandRegistry` = forward).
- RemoteRouter `IslandVisit` menerima `{Code}`: kode salah → "That island code is not valid.", kode sendiri → ke pulau sendiri, lainnya → cek Friends/Public/Private + kapasitas → teleport.
### `Server/Arena/`
StealArenaMM (antrian same-server + MemoryStore `SPD_ArenaQueue_v1`, bot setelah 20 dtk, record `ArenaMatchRegistry` `SPD_ArenaMatches_v1` → teleport reserved), StealHallOfFame (Top 10 `SPD_ArenaTrophies_<Season>` + `CB_SpeedTop_v1`; JSON di atribut `SPD_ArenaTop`/`CB_SpeedTop`; `SubmitSpeed` sudah ada, belum ditampilkan).
### Client
StealController (HUD Steal: kartu profil ringkas, chip Speed/Sword/Pens/Day, hotbar buah, prompt E, carry panel, kejaran auto-run via Pathfinding + CAS sink, kamera runner, layar tertangkap, `DizzyStar`, `BossHitNumber`), ArenaLobbyController, BossIntroController, SpeedFXController, CombatFeedbackController (bar monster 50 px).
Screens: Achievements, Arena, Beast, CheckIn, ChestReward, DevTools, HUD, HallOfFame (Arena saja), Inventory, Lobby (Island + kode), Menu, Settings, Shop, (Egg/Farm/DungeonSelect/Potion/Result/Synthesis ada tapi tersembunyi).
ItemArt ikon baru: medal, calendar, home, speed.
ServerStorage: StealEggModels, BeastModels, MonsterModels, WeaponModels, MapLib, AssetLib, `Backup_CB_UI`, `XFER_REF`, `Backup_CB_Rune_2026-12-08`.

### StealConfig (Main) — angka penting
| Grup | Nilai |
|---|---|
| Speed | `WalkSpeed = 16 + 0.5·√SpeedPts`, maks 60; trail Flash mulai 22 |
| Treadmills | x1 gratis, x2 1.000, x5 5.000, x10 15.000, x25 40.000, x50 100.000 Mana Stone |
| Eggs | interval 8–15 dtk, BaseMax 3 (+1/2 pemain), HardMax 8, Hits 3, hidup 90 dtk, prompt 9 stud |
| Grades | Rare Need 10, Elite 25, Epic 60 (Special+Epic, MinTier 2), Legend 150 (MinTier 3), Mythos 400 (MinTier 4) |
| Fruits (poin/harga) | Fig 2/20, Pomegranate 5/60, Sidr 10/180, Melon 20/500, Cactus 40/1.500, Dragon Fruit 80/4.500 |
| Tame | FeedRange 16, FeedCooldown 0.45, FollowDistance 5 |
| Areas | A1 Bamboo bos (262,0,0); A21 Ice (452,0,-128); A22 Hell (452,0,128); A3 Anubis (636,0,0); A4 Dark (786,0,0) |
| Peluang telur grade 1–5 | A1 85/15/0/0/0 · A2x 45/45/10/0/0 · A3 0/40/45/14/1 · A4 0/0/45/42/13 |
| Monsters.Chase | StartGap 20, MinClose 3, CatchRange 3, Fling Up 55/Back 70, FlingSeconds 1.1, ExecuteHits 5, ExecuteInterval 0.5, Snap 45 |
| BossSpeed | A1 18, A21 24, A22 24, A3 32, A4 42 |
| Night | Day 360, Night 180, Fade 10; HP/Dmg ×1.5, Speed ×1.15, Detect ×1.4, Coins ×1.5, EggInterval ×0.75, EggBoost 1.8 |
| Monster koin | Normal 8 / Elite 25 / Boss 300; DropChance 0.25 / 0.45 |
| Lain | SafeZone X 0..200, Z -80..80; MaxOwnedBeasts 10; Arena Active 3, TeamSize 5; Synth MaxSend 10, FragPer 25, LowerFrag 5 |
| Sword | MaxLevel 20, +25%/lv, EXP kill Normal 1/Elite 3/Boss 20 × pengali area; BasePrice 150, PriceGrowth 1.35 |
| ShopSwords | Basic 0, Asura 5k (Elite), Crimson/Glacier/Zephyr 10k (Epic), Solar/Gaia (Legend), NEB_001/002 15k, SING_001/002 20k; ikan & Raijin = Mythos |

## Personal (Other)
- `Server/World/`: IslandService (akses, pengunjung), IslandRegistry, LobbyBoundsService, FarmWorldService (24 petak), **BeastHabitatService** (1 beast = 1 kandang tetap, `PenPos(uid)`), **SynthesisService**, PlaceTravelService (kembali ke Hub).
- **SynthesisService**: `Remotes.Synthesis` `{A="Herd"|"Send"|"Synth"|"ReturnAll"|"List"}`; client kirim posisi beast yang dilihat (`Pos[uid]`), server terima hanya jika di kandang beast itu; rute waypoint kandang → gerbang → avenue → air mancur → pintu → slot lingkaran; fragmen di `profile.Steal.Frag[uid]`; dev hook `ServerStorage.SynthDev:Invoke("grant", sp, n)` / `("state")`.
- Client: BeastHabitatController, IslandWorldController, `PersonalIslandDoorController` (gerbang & pintu tween, atribut `DoorOpen`; prompt "Open Gate"/"Close Gate"), SynthesisToast.
- Screens: Beast, CheckIn, DevTools, Farm, HUD, HallOfFame, Inventory, Lobby, Menu, Shop, Synthesis, Settings.
- Peta `workspace.World.PersonalIsland.Map`: CentralPlaza (0,0), BeastSafariPark (124,-2) timur, SynthesisChamber (0,-135) utara, SunnyFarm (-115,0) barat, KeepersHut (-119,99), WelcomePier (0,198) selatan, CoastalGazebo (224,0).
- Tidak ada StealConfig di Personal/Arena (require-nya bikin crash).

## Arena
- `Server/Arena/`: ArenaMatchService (Waiting → Countdown → Fighting → Ended; `e.Fought`, `HungerService.ArenaCost`, log "fullness cost on N Beasts"; tanpa record di Studio = DEV/open match), ArenaFighter, ArenaBot, ArenaTeamBuilder (`profile.Steal.ArenaTeam`, fallback 5 terkuat), ArenaProfile (Elo), ArenaLeaderboard, ArenaMatchRegistry. Kembali ke Main setelah match.
- ArenaConfig: MatchSeconds 180, Countdown 5, Active 3, Reserve 2, SwapCooldown 8, ArenaRadius 34, BeastScale 1.5, ResultSeconds 12, DevOpponentWait 4.
- Screen ArenaHUDScreen; menu Arena hanya Settings / Surrender / Prototype (BeastScreen ada tapi tak bisa dibuka).

## Bersama (jaga identik di Place yang memakai)
BeastScreen (Main = Personal; Arena varian lama), HungerConfig, HungerService, PlayerDataService (builder Beasts + Frag), ServerAdapter (toRecord + Frag), BeastConfig, ItemConfig, CheckInConfig + CheckInService (Main = Personal), RobuxProductConfig (ProductId 3741183328…3741183587), TopUpPanel, TravelLoading + `ReplicatedFirst/TravelArrival`, IslandVisitConfig, `DungeonConfig.Places`.

## Data
- `profile.Beasts.Instances[uid] = {SpeciesId, Grade, BaseGrade, CurrentGrade, Copies, Hunger, Locked, AcquiredAt, Level}`, uid "B1"…; maks 10. Slot aktif `profile.Equipment.ActiveBeasts["1".."5"]`.
- `profile.Arena = {Trophies, Best, Wins, Losses, Draws, Season, Pending, Claimed}`; `profile.Rewards.CheckIn = {Claims, LastAt, SwordIdx}`.
- HungerConfig: Max 100, LowThreshold 50, LowStatMultiplier 0.7, `DrainInPlaceRoles = {}`, ArenaCost 15, ArenaKnockoutCost 10. `HungerService.Feed(uid,itemId)` → route `Beasts.Feed`.
- BeastConfig.Fusion: StarThresholds {1,5,15,35,75}, MaxStar 5, StarMultipliers {1,1.15,1.35,1.65,2}. Route Fuse/Promote masih ada di RemoteRouter (tidak dipanggil UI).
- 22 spesies: Rare RAR_001–005 (Ignis Wolf, Boulder Tortoise, Verdant Stag, Volt Fox, Aqua Fang); Elite ELI_001–005 (Blazefang Tiger, Frostmaw Bear, Umbra Raven, Thunder Prowler, Mycelia Guardian); Special SPC_001–004 (Solflare Phoenix, Crystal Colossus, Nightveil Serpent, Tidal Leviathan); Epic EPC_001–003 (Astral Dragon, Solaris Lion, Dreadfang Reaper); Legend LGD_001–003 (Tempest Emperor, Aegis Worldturtle, Void Sovereign); Mythos MYT_001–002 (Eclipsion, Seraphis). Urutan Rare < Elite < Special < Epic < Legend < Mythos.
- Studio memakai DataStore asli `SPD_PlayerProfiles_STUDIO_v1` (dipakai bersama 3 Place).

## Rig monster/bos
Klip: Attack1–4, Death, Idle, ReactDamage, Roar, Run, Summon (**tanpa "Attack"**). `MonsterService.Hold` hanya mematikan otak AI; `rig:MoveDirect`/`PlayAction` tetap jalan. `CombatService.DealDamage(target, amt, source, fx)` → `SPD_MonHitFx`/`SPD_MonHitSeq`. `MonsterAttackCue.Attack(model, fx, {hitTimes})`. Bos: A1 ARMORED_PANDA, A21 FROST_YETI, A22 MAGMA_DEMON_KING, A3 ANUBIS_HIGH_PRIEST, A4 ONI_WARLORD. MonsterVFXController mengguncang kamera via `Humanoid.CameraOffset` (base `Steal_CamBase`).
