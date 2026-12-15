# banana3-25d-parallax

[简体中文](README.md) | [English](README_en.md) | **日本語**

> 𝕏 **X で [@maobao_ai](https://x.com/maobao_ai) をフォロー**して、制御可能な AI ビジュアルスキルをもっとチェックしてください。

> **1 枚の平面画像を、Nano Banana 3 のネイティブ RGBA レイヤー分解、Original Pixel Grafting、定量的な SSIM 品質チェック、6 種類のシネマティックなカメラプリセットで、60fps のマルチプレーン 2.5D パララックス動画に変換します。**

> 🔥 **Part 2 姉妹スキル**: 商品写真やポートレートを、セールスポイントのコピーを自動生成した 60fps の商用 3D 空間タイポグラフィ・モーションポスターにしたいですか？ [banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) をご覧ください。

![2.5D パララックスのショーケース](assets/showcase_promo.png)

![5 レイヤーのネイティブ RGBA 分解と合成品質チェック](assets/showcase_layers.png)

---

## 機能

* **適応型の奥行きレイヤー分割（3〜6 レイヤー）**: シーンの奥行き平面と VFX の注意点（外枠、透かし、地面の反射、静止した雨の筋、前景の遮蔽順序）を確認してから、最適なレイヤー数を動的に決定します。
* **レート制限付きのバッチ RGBA 抽出（最大 3 並列）**: Antigravity 内蔵の `Nano Banana 3`（`image-generator`）を、**最大 3 並列**に制限した順次バッチで呼び出し、レート制限によるスロットリングを防ぎます。グリーンバック合成なしで、背景を自動補完したネイティブ 4 チャンネルの透過 PNG を出力します。
* **自動位置合わせ + Original Pixel Grafting**: 生成 AI によるレイヤー分割では、わずかな座標のずれ、露出のずれ、顔の軽い描き直しが生じることがあります。`verify_layers.py` はマスク付きの ECC サブピクセル位置合わせと均一なトーン合わせ（パララックス時の背景の継ぎ目を防止）を行い、そのうえで遮蔽されていない不透明な被写体の内部（`L2..LN`）に **`original_clean.png` の正確な RGB ピクセルを移植**します。AI による柔らかいアルファの境界と遮蔽部分の補完はそのまま残します（元の出力は `layers_raw/` に自動バックアップされます）。
* **自動誤差検出 + エージェント目視レビュー**: 全体と前景の被写体について忠実度（**SSIM / PSNR / MAE**）を算出し、4 倍に増幅した `qa_diff_heatmap.png` と 1:1 の `qa_detail_crops.png` を生成します。エージェントが問題箇所を目で確認し、必要に応じて不具合のある 1 レイヤーだけを再抽出できます。
* **6 種類のシネマティックなカメラプリセット + 6.3 倍高速なマルチプロセス 60fps レンダラー**: OpenCV による 3D ピンホールカメラのマルチプレーン透視投影レンダラーと FFmpeg エンコーダーを内蔵し、6 種類のカメラプリセット（`figure8_loop`、`aerial_roll`、`push_in`、`pull_out`、`pan_drift`、`dolly_zoom`）、構図に応じた自動カメラ選択、飛行被写体向けの弧線モーション（`motion.flight`）、3 段階の奥行き強度（`low` / `medium` / `high`）、黒縁を防ぐ自動ズームガード、マルチプロセス処理、1/4 解像度でのグロー最適化を備えています。
* **プロンプトの自動保存とタイムスタンプ付きワークスペース**: `prompts.md` と `prompts.json` を独立した `YYYYMMDD_HHMMSS` ワークスペース内に保存するため、個々のレイヤーを差し替えたり、途中から再開したりできます。

---

## 実測ベンチマークと適用範囲

### 1. 被写体の忠実度検証（`verify_layers.py` による実際の 5 レイヤーのアニメシーン）
| 段階 | 被写体再現度 (SSIM ↑) | ピクセル誤差 (MAE ↓) | 全体再現度 (SSIM ↑) | 備考 |
| :--- | :---: | :---: | :---: | :--- |
| AI の生レイヤーを再合成 | `0.8100` (81.0%) | `12.58` | `0.8312` | 軽いトーンのずれと細部の描き直し |
| **位置合わせ + トーン固定 + Pixel Grafting 後** | **`0.9685` (96.9%)** | **`1.76`（誤差 7.1 分の 1）** | **`0.9316`** | 被写体の内部は元のピクセルに固定され、背景は継ぎ目なく補完されたまま |

*（メインのレイヤーに人工的に `+6px / -4px` のずれを加えたストレステストでは、ECC が自動的に `-5.93px / +3.81px` を検出・補正し、レイヤーの NCC を `0.7878` から `0.9965` に回復しました。）*

### 2. レンダリング性能（`1080×1920@60fps`、8.0 秒 / 480 フレーム、5 レイヤー + 火の粉のグロー）
| バージョン | 実行時間 | 高速化 |
| :--- | :---: | :---: |
| v1.0 シングルスレッド `float32` + フル解像度グロー | `168.82s` | 1.0× |
| **v1.1 マルチプロセス（8 ワーカー）+ `uint8` ワープ + 1/4 解像度グロー** | **`26.79s`** | **6.3×** |

### 3. 技術的な適用範囲
* **アーキテクチャ**: 単眼深度マップによるメッシュ変形ではなく、**3D ピンホールカメラで投影したマルチプレーンの RGBA カード（2.5D 透視ホモグラフィ）**を使用します。これにより、完成したイラストや写真でゴムシートのように縁が引き伸ばされるのを防ぎます。
* **得意なこと**: 完成したイラスト、ポートレート、コンセプトアート、ポスターに、ゆっくりとしたシネマティックなプッシュ、パン、ヒッチコック風のドリーズーム、さりげない雰囲気のエフェクトを加え、エスタブリッシングショット、トランジション、モーションリールに使うこと。
* **想定していないこと**: リップシンクの会話、全身を使ったキャラクターの演技、360° に及ぶ大きな視点変更（これらには I2V やアバターモデルを使ってください）。

---

## 6 種類の内蔵カメラプリセット（`camera.preset` または `--camera`）

カメラ指定がない場合、エージェントが構図・被写体の姿勢・画面端の要素を分析し、最適なカメラワークを自動選択します（任意のプリセットを直接指定することも可能です）：

| プリセット | 動きのスタイル | 適した用途 |
| :--- | :--- | :--- |
| `figure8_loop` | 継ぎ目のない 3D の 8 の字パララックスの揺れ | 静かなポートレート、SNS 向けの環境ループ、ライブ壁紙 |
| `aerial_roll` | 主役を中央に保ったまま周囲の奥行きが傾き旋回する空撮ロール | 飛行キャラクター、空の渦、ダイナミックな追従ショット |
| `push_in` | Z 軸に沿ったスムーズなステディカム風のドリープッシュイン | 奥行きのある廊下、森、雰囲気のあるイントロ |
| `pull_out` | 主役からワイドなシーンへ引いていくシネマティックなリビール（`motion.flight` との併用可） | エスタブリッシングでのリビール、空へ飛び去る締めショット |
| `pan_drift` | 逆方向のヨーを伴うワイドな横方向のカメラトラック | パノラマ、街並み、レイヤーを重ねた横スクロール |
| `dolly_zoom` | 本物の光学的なヒッチコックの「めまい」効果（主役の大きさは一定のまま背景が +45%〜65% 迫ってくる） | ドラマチックな主役の強調、サスペンスやリビールのショット |

*（CLI で上書き: `python scripts/render_25d_parallax.py --config scene_config.json --camera aerial_roll`。往復ループには `"ping_pong": true`、一方向の飛行ショットには `"dissolve_loop_frac": 0.12` を設定すると逆再生にならず滑らかにループします。）*

---

## 必要条件

1. **エージェント環境**: [Google Antigravity](https://antigravity.google/)（内蔵の `Nano Banana 3` 画像編集機能付き、または互換性のある任意の Agent Skills ランナー）
2. **Python 3.10+** と依存パッケージ:
   ```bash
   pip install -r requirements.txt
   ```
   *（軽量なパッケージのみ: `pillow`、`numpy`、`opencv-python`）*
3. **FFmpeg**: インストール済みで、システムの `PATH` から利用できること（60fps の H.264 MP4 エンコード用）

---

## インストール

### 方法 1: Antigravity へのグローバルインストール（推奨）

**Windows (PowerShell):**
```powershell
git clone https://github.com/maobao-ai/banana3-25d-parallax.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-parallax"
pip install -r "$env:USERPROFILE\.gemini\config\skills\banana3-25d-parallax\requirements.txt"
```

**macOS / Linux:**
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git ~/.gemini/config/skills/banana3-25d-parallax
pip install -r ~/.gemini/config/skills/banana3-25d-parallax/requirements.txt
```

### 方法 2: ワークスペースローカルへのインストール
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git .agents/skills/banana3-25d-parallax
```

---

## 使い方

インストール後、任意の平面画像を Antigravity にドロップし、プロンプトを 1 つ送るだけです:

```text
Use banana3-25d-parallax to turn this image into a 2.5D parallax video (auto-selects best camera, or specify dolly_zoom / aerial_roll / push_in)
```

エージェントが全工程を自動で実行します:
1. `./25d-tasks/YYYYMMDD_HHMMSS/` を作成し、単色の外枠を自動でトリミングします。
2. 奥行きレイヤーを計画し、`prompts.md` / `prompts.json` を保存します。
3. 最大 3 並列のバッチで Nano Banana 3 を呼び出し、ネイティブ RGBA PNG レイヤーを抽出します。
4. `verify_layers.py` を実行して、自動位置合わせ、トーン固定、Original Pixel Grafting、忠実度チェック、目視確認（`qa_diff_heatmap.png` + 1:1 の `qa_detail_crops.png`）を行い、必要に応じて不具合のあるレイヤーだけを再抽出します。
5. 構図に最適なカメラワークを自動選択（または指定プリセットを適用）して `scene_config.json` を書き出し、`output/parallax_25d_60fps.mp4` と 4 フレームの品質チェックシートをレンダリングします。

---

## 出力ディレクトリ構成

```text
25d-tasks/20261210_002600/
├── original_raw.jpg          # Original source backup
├── original_clean.png        # Border-cropped clean base image (source for splitting & pixel grafting)
├── prompts.md                # Depth analysis + web & per-layer prompts
├── prompts.json              # Structured layer manifest
├── scene_config.json         # 3D camera preset, Z-depth, micro-motion & FX config
├── layers_raw/               # Untouched raw AI layer backups
├── layers/                   # Verified, aligned & pixel-grafted L1.png .. LN.png
├── qa/                       # Layer composite + 4x diff heatmap + 1:1 crops + video keyframes
└── output/
    └── parallax_25d_60fps.mp4
```

---

## 作者

* X (Twitter): [@maobao_ai](https://x.com/maobao_ai)
* ライセンス: [MIT](LICENSE)
