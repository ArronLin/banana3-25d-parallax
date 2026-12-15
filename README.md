# banana3-25d-parallax

**简体中文** | [English](README_en.md) | [日本語](README_ja.md)

> 𝕏 **Follow [@maobao_ai](https://x.com/maobao_ai) on X** for more controllable AI visual skills（关注 X 获取更多可控 AI 视觉开源 Skill）

> **一张静态图 → 原生 RGBA 拆层与原图像素回贴 → 60fps 2.5D 电影级视差短视频**  
> Turn ONE flat image into a 60fps multi-plane 2.5D parallax reel with Nano Banana 3 native RGBA decomposition, Original Pixel Grafting, quantitative SSIM QA, and 6 cinematic camera presets.

> 🔥 **Part 2 商业海报新技能**：想把商品图 / 人像照做成带 AI 卖点分析 & 3D 空间文字穿插的 60fps 杂志/电商动态海报？请看姊妹仓库 [banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster)

![2.5D 宣传效果预览](assets/showcase_promo.png)

![5层原生RGBA拆图与回叠校验](assets/showcase_layers.png)

---

## 核心功能

* **智能动态分层（3~6 层）**：先分析画面的物理景深与避坑点（外边框、水印、地面倒影、静态雨丝、前景缺口顺序），按画面结构动态决定最优层数，不硬凑层数。
* **分批并发直出原生真透明 PNG（最多 3 路防风控）**：按**最多 3 路并发**分批调用 Antigravity 内置 `Nano Banana 3`（`image-generator`），前批完成后再启下一批，避免高并发触发限流风控；无需绿幕抠图，直接输出 4 通道原生 RGBA PNG 并自动补全被遮挡背景。
* **自动对齐 + 原图像素无损回贴**：生成式拆层难免产生细微位移、偏色或五官轻度重绘。`verify_layers.py` 会先对每层与原图做遮罩 ECC 亚像素配准与全局色调锁（防止背景补全区在运镜时露缝），再把前景/主体层（`L2..LN`）的未遮挡内部区域**无损贴回 `original_clean.png` 原图像素**，仅保留模型的软 Alpha 边缘与遮挡补全区（原始层自动备份至 `layers_raw/`）。
* **自动误差检测 + Agent 视觉复检**：自动输出整体与主体区域的还原度（SSIM）、PSNR、像素误差（MAE）数值报告，以及 4 倍放大差异热力图 `qa_diff_heatmap.png` 和 1:1 局部放大对比图 `qa_detail_crops.png`，由 Agent 视觉审图定位残缺区域，有问题时仅重拆对应的单层。
* **6 种专业运镜 + 60fps 多进程透视投影渲染**：基于 OpenCV 针孔 3D 相机多平面透视投影 + FFmpeg 编码，内置 6 种运镜预设（`figure8_loop` 循环摆动 / `aerial_roll` 航拍滚转追拍 / `push_in` 缓推 / `pull_out` 缓拉 / `pan_drift` 横摇 / `dolly_zoom` 希区柯克变焦），支持看图自动匹配运镜、飞行主体弧线缩远（`motion.flight`）、`low`/`medium`/`high` 三档景深强度、自动防黑边缩放保护，以及多进程并行 + 1/4 分辨率辉光加速。
* **强制留存提示词与独立时间戳目录**：每次任务自动按 `YYYYMMDD_HHMMSS` 建目录并生成 `prompts.md` / `prompts.json`，配额受限时可去网页端补齐单层后无缝续跑。

---

## 实测数据与适用范围

### 1. 主体保真度实测（真实 5 层二次元场景，`verify_layers.py`）
| 阶段 | 主体还原度 (SSIM ↑) | 像素误差 (MAE ↓) | 整体还原度 (SSIM ↑) | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| 原始 AI 拆层直接回叠 | `0.8100` (81.0%) | `12.58` | `0.8312` | 存在轻微曝光偏移与局部细节重绘 |
| **自动对齐 + 色调锁 + 原图像素回贴后** | **`0.9685` (96.9%)** | **`1.76`（误差降 7.1×）** | **`0.9316`** | 前景主体像素锁定原画，背景保留平滑无痕补全 |

*(人工将主体层偏移 `+6px / -4px` 压测时，ECC 自动测得并纠偏 `-5.93px / +3.81px`，主体 NCC 由 `0.7878` 恢复至 `0.9965`。)*

### 2. 渲染速度实测（`1080×1920@60fps`，8 秒 / 480 帧，5 图层 + 辉光粒子）
| 版本 | 耗时 | 提速比 |
| :--- | :---: | :---: |
| v1.0 单线程 `float32` + 全分辨率 Glow | `168.82s` | 1.0× |
| **v1.1 多进程（8 workers）+ `uint8` 加速 + 1/4 分辨率 Glow** | **`26.79s`** | **6.3×** |

### 3. 技术定位与边界
* **实现原理**：渲染器采用的是 **多平面 RGBA 卡片 + 3D 针孔相机透视投影（2.5D Multi-Plane Homography）**，并非单目深度网格置换——在插画与定稿图上可避免传统 Depth Map 边缘橡皮泥拉扯畸变。
* **最适合**：给已定稿的插画、人像、场景概念图或海报加入电影级缓慢推拉摇移、希区柯克变焦与氛围粒子，制作定场镜头、转场、动态壁纸或社媒短视频。
* **不适合**：需要人物开口说话/对口型、大幅肢体表演或复杂 360° 视角旋转的镜头（这类场景请直接使用 I2V / 数字人模型）。

---

## 6 种内置运镜预设（`camera.preset` 或 `--camera`）

不指定运镜时，Agent 会先分析画面构图、主体姿态与前景边界，自动挑选最合适的运镜方案；也可以直接指定任意一种：

| 预设名 | 效果说明 | 推荐场景 |
| :--- | :--- | :--- |
| `figure8_loop` | 8 字形三维无缝循环摆动 | 静谧肖像、氛围循环短视频、动态壁纸 |
| `aerial_roll` | 航拍滚转追拍（主体居中不离框，景深分层压弯滚转） | 飞行角色、高空云涡、动感追拍镜头 |
| `push_in` | 沿 Z 轴平滑电影缓推（带微弧稳定器感） | 纵深街景/森林、开场入戏镜头 |
| `pull_out` | 从主体平滑拉远揭示全景（可搭配 `motion.flight` 弧线飞向天际） | 宏大定场、角色起飞远去收束 |
| `pan_drift` | 水平横摇扫景 + 反向偏航视差绕飞 | 宽幅风景、建筑群、横版长图 |
| `dolly_zoom` | 经典希区柯克变焦（主体等大锁死、背景暴涨 +45%~65%） | 强情绪主体特写、电影感视觉冲击 |

*(命令行可直接覆盖运镜：`python scripts/render_25d_parallax.py --config scene_config.json --camera aerial_roll`；纯运镜可设 `"ping_pong": true` 无缝往返，单向飞行镜头可设 `"dissolve_loop_frac": 0.12` 柔和溶回避免倒飞。)*

---

## 环境要求

1. **Agent 环境**：[Google Antigravity](https://antigravity.google/)（已内置 `Nano Banana 3` 图像编辑能力，也可搭配支持 Agent Skills 的工具使用）
2. **Python 3.10+** 及依赖：
   ```bash
   pip install -r requirements.txt
   ```
   *(依赖：`pillow`、`numpy`、`opencv-python`，零重型深度学习依赖)*
3. **FFmpeg**：需安装并加入系统 `PATH`（用于 H.264 60fps MP4 编码）

---

## 安装方式

### 方式 1：Antigravity 全局安装（推荐，所有项目生效）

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

### 方式 2：单项目工作区安装
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git .agents/skills/banana3-25d-parallax
```

---

## 使用方法

安装完成后，在 Antigravity 对话框里**直接拖入一张图**，发一句话即可：

```text
用 banana3-25d-parallax 把这张图做成 2.5D 视频（自动匹配最佳运镜，也可指定 dolly_zoom / aerial_roll / push_in 等）
```

Agent 会自动完成全流程：
1. 自动创建 `./25d-tasks/YYYYMMDD_HHMMSS/` 并裁去纯色外灰边；
2. 分析最佳景深分层方案并写入 `prompts.md` / `prompts.json`；
3. 分批调用 Nano Banana 3（每次最多 3 路并发，其余排队等待）拆出所有原生透明 RGBA 图层；
4. 运行 `verify_layers.py` 执行自动对齐、色调锁、原图像素无损回贴，并生成还原度报告、`qa_diff_heatmap.png` 与 1:1 `qa_detail_crops.png`，由 Agent 视觉复检（必要时仅重拆对应单层）；
5. 按画面构图自动匹配运镜（或使用用户指定运镜），生成 `scene_config.json` 并多进程渲染 `output/parallax_25d_60fps.mp4` + 关键帧验收图。

---

## 产物目录结构

```text
25d-tasks/20261210_002600/
├── original_raw.jpg          # 原始图片备份
├── original_clean.png        # 自动去边框后的底图（用于拆层与原图像素回贴）
├── prompts.md                # 中文分析 + 网页端/逐层英文提示词
├── prompts.json              # 结构化分层配置
├── scene_config.json         # 3D 摄像机预设、Z轴深度、微动与粒子参数
├── layers_raw/               # 未经修改的原始 AI 拆层备份
├── layers/                   # 经对齐与原图像素回贴校验后的 L1.png .. LN.png
├── qa/                       # 图层回叠图 + 4x 差异热力图 + 1:1 放大对比图 + 视频关键帧
└── output/
    └── parallax_25d_60fps.mp4
```

---

## Author

* X (Twitter): [@maobao_ai](https://x.com/maobao_ai)
* License: [MIT](LICENSE)
