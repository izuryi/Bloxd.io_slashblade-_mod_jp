# Bloxd.io 抜刀剣MOD (SlashBlade Addon) [APD] v1.2

Bloxd.io に19種類の抜刀剣・抜刀奥義(SA)・幻影剣・ジャストガード・魂鍛錬システム・専用装備・自動生成ダンジョン・ターゲットHPバーを追加するカスタムワールドコード＆テクスチャパックです。  
A custom World Code & Texture Pack addon for Bloxd.io that adds 19 Katanas, Special Arts (SA), Summoned Swords, Just Guard, Soul Refinement, special gear, auto-generated dungeons, and a target HP bar.

> **🌐 言語切り替え / Language Switch**  
> ワールド導入後、ゲーム内チャットに `!language` と入力すると、いつでも **日本語 / English** を切り替えられます（アイテム名・UI・ガイドすべて対応）。  
> After installing this add-on, type `!language` in the chat to toggle between **Japanese and English** (translates all blade names, materials, UI, and guides).

---

## 🆕 アップデート情報 / Changelog

### 🇯🇵 日本語 (Japanese)
今回のアップデートでは、以下の新要素と改善を追加しました！
* **ダンジョンタワーの追加**：チャンク読み込み時に自動で生成される4層構造の巨大ダンジョン塔を追加しました（各階層のチェスト・スポナー・最上階のボス「Tower Guardian」・建築保護＆自動修復機能付き）。
* **ターゲットHPバーの追加**：視線を向けたモブの名前・現在HP・最大HP・ダメージゲージを画面右側のUIパネルに表示するようにしました。
* **その他の修正・バランス調整**：
  * 魂アイテムによる強化成功率の調整（薄魂片 25% / 魂片 50% / 魂塊 75% / 魂珠 100%）および破損時の「刀の魂片」100%確定修復の実装
  * ジャストガードの受付時間（0.4秒）とクールタイム調整、一部アイテムの内部ID・レシピの最適化
  * 抜刀剣のスタック・複製防止処理および満腹度の死亡時リセット・オフライン時のデータ最適化

### 🇺🇸 English
In this update, we have added the following new features and improvements:
* **Added Dungeon Towers**: Huge 4-story dungeon towers now automatically generate as new chunks load (complete with tiered loot chests, mob spawners, the top-floor boss "Tower Guardian", and block protection/auto-repair).
* **Added Target HP Bar**: Looking at a mob now displays its name, current/max HP, and a visual health/damage bar on the right-side UI panel.
* **Other Fixes & Balance Adjustments**:
  * Adjusted Soul refinement success rates (Tiny Proud Soul 25% / Proud Soul 50% / Soul Ingot 75% / Soul Sphere 100%) and guaranteed 100% repair for broken blades using Proud Soul.
  * Fine-tuned Just Guard parry timing (0.4s window) and cooldowns, along with recipe and item ID optimizations.
  * Added anti-stacking/duplication protection for blades, hunger reset on death, and offline player data cleanup.

---

## 🇯🇵 日本語ガイド (Japanese Guide)

### 📥 導入方法

1. **ワールドコードの導入**
   * 配布ファイルのワールドコード（`.txt` / `.js`）を開き、中のコードをすべてコピーします。
   * 自分の Bloxd.io カスタムワールドの **「World Code」** に貼り付けて保存します。
   * *(※管理者コマンドを使いたい場合は、コード1行目の `ADMIN_NAME` を自分のプレイヤー名に書き換えてください)*

2. **テクスチャパックの導入**
   * テクスチャパック（`.zip`）をダウンロードします（**解凍は不要**です）。
   * Bloxd.io の設定（歯車マーク）→ **「Texture Pack」→「Custom」** にダウンロードした `.zip` ファイルをそのままドラッグ＆ドロップ（または選択）して **「Apply」** を押します。

### ⚔️ 主な特徴・操作方法

* **19種類の抜刀剣＆抜刀奥義 (SA)**：立ち止まって **Eキー（右クリック）** で固有の抜刀奥義を発動。魂（Soul）と撃破数（Kills）を溜めると「封印 → 通常 → 封刀 → 妖刀」と覚醒します。
* **多彩なコンボ＆アクション**：
  * **地上コンボ**：連続攻撃（3連斬・範囲攻撃） / 2撃目後に少し待って攻撃（高威力ディレイ横薙ぎ）
  * **打ち上げ・空中戦**：後退＋攻撃（打ち上げ斬り） / 空中攻撃（滞空斬り） / 空中＋しゃがみ＋攻撃（兜割り）
  * **突進・回避**：移動＋Eキー（神速突進 Rapid Slash / 密着時打ち上げ Rising Star） / 移動＋しゃがみ一瞬（3連続回避ステップ）
  * **ジャストガード**：立ち止まってタイミングよくしゃがみ（0.4秒受付）で敵の攻撃を弾き返します。
  * **幻影剣＆居合**：しゃがみ＋Eキー（幻影剣・急襲6連射・列風包囲・空中五月雨） / しゃがみ＋攻撃（円陣幻影剣＆居合の構え） / 空中しゃがみ一瞬（エアトリックワープ）
* **EX強化システム**：空腹状態（満腹度 **6/20 以下**）になると全技・コンボが **EX強化** されます（死亡時に満腹度20へリセット）。
* **魂鍛錬＆修復**：刀の **すぐ右隣** に魂素材を置いて **しゃがみ (Shift) ＋ Eキー** で強化（薄魂片25% / 魂片50% / 魂塊75% / 魂珠100%）。折れた刀は **「刀の魂片」** で100%完全修復できます。
* **ダンジョンタワー＆HPバー**：チャンク探索中に4階建てのダンジョン塔が自動生成され、最上階ではボス「Tower Guardian」と戦えます。視線を向けたモブは画面右側にHPバーが表示されます。

### 💬 チャットコマンド一覧

初回参加時に配布される **「抜刀剣MOD 鍛造・奥義指南書」** を持ってEキー（右クリック）で読むほか、チャットで以下のコマンドが使えます。

| コマンド | 権限 | 効果 |
| :--- | :--- | :--- |
| `!help` | 全員 | 遊び方・基本システムガイドを表示 |
| `!action` | 全員 | 全技・コンボ・回避・幻影剣の操作一覧を表示 |
| `!recipe` | 全員 | 全19刀剣・材料箱・魂精錬のレシピ一覧を表示 |
| `!language` | 全員 | 日本語 / English の表示切り替え（`!language en` / `!language ja` も可） |
| `!katana` | 管理者 | 初期刀「無銘刀『木偶』」1本と「刀の薄魂片」1個を入手 |
| `!soul` | 管理者 | テスト用の魂素材（刀の薄魂片×16、刀の魂片×8）を入手 |
| `!getall` | 管理者 | 全19種の抜刀剣・材料箱10種・魂装防具・護符・柄・全素材を一括入手 |

---

## 🇺🇸 English Guide

### 📥 How to Install

1. **Install World Code**
   * Open the World Code file (`.txt` / `.js`) and copy the entire script.
   * Paste it into your Bloxd.io custom world's **World Code** and save.
   * *(Note: To use admin commands, change `ADMIN_NAME` on line 1 to your in-game username.)*

2. **Install Texture Pack**
   * Download the Texture Pack (`.zip`) file (**do not unzip/extract**).
   * In Bloxd.io, go to **Settings (Gear Icon) → Texture Pack → Custom**, drag & drop (or select) the `.zip` file directly, and click **Apply**.

### ⚔️ Features & Controls

* **19 Katanas & Special Arts (SA)**: Stand still and press **E (Right-Click)** to unleash each blade's unique Special Art. Blades awaken through stages (**Sealed → Normal → Awakened → Bewitched**) as you gather Souls and Kills.
* **Combos & Actions**:
  * **Ground Combos**: Chain Attacks (3-hit AoE slash) / Pause slightly after 2nd hit + Attack (Delayed Heavy Sweep)
  * **Launch & Aerials**: Backward + Attack (Upper Slash) / Mid-air Attack (Aerial Rave) / Mid-air + Crouch + Attack (Helm Breaker)
  * **Dash & Dodge**: Move + E (Rapid Slash / Rising Star at point-blank) / Move + Tap Crouch (3-step Dodge)
  * **Just Guard**: Stand still and tap Crouch right before an enemy strikes (0.4s window) to deflect attacks.
  * **Summoned Swords & Iaido**: Crouch + E (Shoot Sword, Blistering 6-shot, Storm Swords, Heavy Rain) / Crouch + Attack (Orbiting Swords & Iai Stance) / Mid-air + Tap Crouch (Air Trick Warp)
* **EX State**: When your hunger drops to **6/20 or lower**, all skills and combos enter **EX Enhanced Mode** (resets to 20 upon death).
* **Soul Refinement & Repair**: Place a Soul material **directly to the right slot** of your katana and press **Crouch (Shift) + E** to refine (Tiny 25% / Proud 50% / Ingot 75% / Sphere 100%). Use **Proud Soul** to repair broken blades (100% success).
* **Dungeon Towers & Target HP Bar**: 4-story dungeon towers automatically generate in newly loaded chunks with loot chests and the top-floor boss "Tower Guardian". Looking at any mob displays its HP bar on the right-side UI.

### 💬 Chat Commands

Right-click (press E) while holding the **Forging & Arts Guidebook** given on join, or type these commands in chat:

| Command | Permission | Description |
| :--- | :--- | :--- |
| `!help` | Everyone | Displays the basic gameplay & system guide |
| `!action` | Everyone | Displays the full list of combos, parries & controls |
| `!recipe` | Everyone | Displays all 19 blade, material box & smelting recipes |
| `!language` | Everyone | Toggles display language between English and Japanese (`!language en` / `!language ja`) |
| `!katana` | Admin | Grants 1 starter blade ("Wooden") and 1 Tiny Proud Soul |
| `!soul` | Admin | Grants test Soul materials (16 Tiny Proud Souls & 8 Proud Souls) |
| `!getall` | Admin | Grants all 19 SlashBlades, 10 Material Boxes, Soul Gear, Charms, Hilts & Materials |
