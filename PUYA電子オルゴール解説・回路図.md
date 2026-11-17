Welcome to the PUYA_orgel_KittyCashier wiki!

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (KittyCashier)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、各自で基板を発注・製作して修理やカスタマイズに活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

---

# 🧸 「キティちゃん スーパーのレジスター」プロジェクト解説と回路図

2026年頭のおもちゃ修理における「キティちゃん スーパーのレジスター」のハードウェア設定解説です。
実際の応用事例の詳細は、[おもちゃ修理「電子カルテ」ブログ](https://blog.canpan.info/charts/archive/498) もあわせてご参照ください。

---

## 🛠 プロジェクトの概要と特徴
「キティちゃん たのしいおかいものスーパーマーケット」のキャラクター音声再生を目指し、マイコン換装による試作を行いました。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

- **orgel_SW_F002A_16** : 16ピンPY32F002Aを採用、「キティちゃん」の音声は SPIフラッシュに収録。
- **特上レベルの音質**：SYSCLK 48MHz、PWM周期は 21μs、PWMステップ数 999 などの優れた設計。
- **楽しく遊べる設計**：各種SW、CVDタッチセンス、LED点滅をサポート。
- **省エネ・省コスト**：電力消費効率に優れた`BTL=3`出力で、100均のままごとスキャナーレジスター に収まる省スペース設計。

<p align="center">
<a href="https://youtu.be/clbYnFssXDQ?si=nvBzV3k7mjIYtbYP"><img width="45%" alt="251213_super (0)" src="https://github.com/user-attachments/assets/f838c136-ee09-460b-88b5-45808f21da3f" />
<br>
<em>▶️ YouTubeで動作確認動画を再生する ↗</em>
</p>

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **操作制御入力**：各種SW、CVDタッチセンスによる操作制御をサポート。
- **音声出力モード**: `BTL=3` （ブリッジ出力による大音量・高効率化、ブリッジICのブレーキ出力）で歯切れ良い音質。
- **インジケータ**: LED 1個搭載（稼働時にインターバル点滅）。

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_KittyCashier* | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ、共通ファイルはビルド中に自動インクルードされるファイルあり要注意 |
| ├── **orgel_SW_F002A_16/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_KittyCashier/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |

---

## 📊 回路図・基板レイアウト・プロトタイプ

私は、10年前から「Fritzing」という回路図ソフト（当時の無料版）を使い始めましたが現行バージョンには無料版が無く、古い部品の一部しか使えないため、PUYAマイコンは手動で部品を書いています。
基板レイアウトは、片面ユニバーサル基板にジャンパも多用して配線を考えました。


### ⚙ 回路図 (Circuit Schematic)

<p align="center">
<img width="80%" alt="orgel_F002A_16_KittyCashier" src="https://github.com/user-attachments/assets/97a1140c-79fe-4910-a78b-df924dae186e" />
  <br>
  <em>▲ orgel_F002A_16_KittyCashier 回路図</em>
</p>
<br>


### 🗺 基板レイアウト (PCB Layout)

<p align="center">
<img width="45%" alt="orgel_F002A_16_KittyCashier_pb" src="https://github.com/user-attachments/assets/c174d874-723a-4c6d-9c81-af65eba2ddf3" />
  <br>
  <em>▲ orgel_F002A_16_KittyCashier 基板レイアウト</em>
</p>
<br>


### 💡 プロトタイプは ままごとスキャナーレジスター
1. **プロトタイプ**: リサイクルおもちゃは見た目のデザインも重要、100均の ままごとスキャナーレジスターに組み込み。
2. **CVDチューニング**: プロジェクトのメインソースでタッチセンスの微調整が可能。
3. **省エネ・低コスト**; 開発コストはゼロ、部品代は 500円弱（ケース・電池代込み）。
<p align="center">
<img width="30%" alt="251227_KITTYsuper (3)" src="https://github.com/user-attachments/assets/fd6f69a4-35f2-4bf5-b1b9-c46174253ec1" />
<img width="30%" alt="260107_Scanner" src="https://github.com/user-attachments/assets/29656bab-428a-4b70-bdee-1cc1a93143b6" />
<img width="30%" alt="260108_Mamagoto (3)" src="https://github.com/user-attachments/assets/8c8b3ef0-8dff-4a2d-b2e5-df11b178debc" />
  <br>
  <br>
  <br>
  <a href="https://github.com/user-attachments/files/33265769/CVD_tuning.xlsx"> <img width="45%" alt="260109_Tuning" src="https://github.com/user-attachments/assets/978230c2-b7e3-4544-ae5c-35ae48b91824" />
  <br>
       <br>▶️ ここをクリックすると、エクセル表をダウンロードできる

</a>
  <br>
  <br>
  <br>
  <a href="https://youtu.be/cwg11GPm2u4?si=OB2P8uufXGO93wEJ">
<img width="45%" alt="260107_Scanner" src="https://github.com/user-attachments/assets/820bbc12-0266-4113-a2ca-27c084c8bb87" />
  <br>
       <br><em>▶️ YouTubeで動作確認動画を再生する ↗</em>
  </a>
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版）
</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [PUYA電子オルゴールVer1_4 (初版) - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-925.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/498)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / Fritzing Version 0.9.4 

---
