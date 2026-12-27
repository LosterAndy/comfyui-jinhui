# 锦绘 · Jinhui

一套基于 Krea 2 Turbo FP8 的 ComfyUI 纯文生图**纯 2D 高精细商稿插画**工作流。

与依赖重光效/体积雾轰炸的风格不同，锦绘彻底移除了强光效与暗沉半写实 LoRA，转而用 **2048 × 1152 高分辨率首段起稿 + 纯净 CLIP 非对称 7→8 项纯 2D 精绘链**，靠细墨线作画精度、干爽根根分明发丝、明艳哑光瓷肌、克制斜切窗影和繁复金丝雕花饰纹撑起画面。不含任何角色 LoRA，默认输出标准 2K（**2560 × 1440**），全程使用 ComfyUI 内置节点，无需第三方自定义节点。

![锦绘默认示例，令 · 醒狮梅花新春](preview.jpg)

**令 · 醒狮梅花新春**：仓库默认提示词与首段种子 `548291736` 纯文生图直出（零角色 LoRA、零参考图）。预览图压缩为 JPEG，实际输出为 2560 × 1440 PNG。

## 更多示例（零角色 LoRA · 跨题材验证）

以下全部由同一套工作流纯文生图直出，对应提示词收录在 `examples/` 目录，可用命令行直接复现。

![锦绘示例，黍 · 醒狮梅花繁景](preview_shu.jpg)

**黍 · 醒狮梅花繁景**：[examples/shu_cny.txt](examples/shu_cny.txt)，首段种子 `514928371`。

![锦绘示例，年 · 醒狮梅花新春](preview_nian.jpg)

**年 · 醒狮梅花新春**：[examples/nian_cny.txt](examples/nian_cny.txt)，首段种子 `317492856`。

![锦绘示例，夕 · 醒狮梅花团扇](preview_dusk.jpg)

**夕 · 醒狮梅花团扇**：[examples/dusk_cny.txt](examples/dusk_cny.txt)，首段种子 `418293657`。

![锦绘示例，颉 · 醒狮梅花新春](preview_jie.jpg)

**颉 · 醒狮梅花新春**：[examples/jie_cny.txt](examples/jie_cny.txt)，首段种子 `751928463`。

![锦绘示例，林 · 醒狮梅花新春](preview_lin.jpg)

**林 · 醒狮梅花新春**：[examples/lin_cny.txt](examples/lin_cny.txt)，首段种子 `294817563`。

![锦绘跨题材示例，银发少女 · 古窗茶案](preview_study.jpg)

**银发少女 · 古窗茶案（跨题材）**：[examples/silver_study.txt](examples/silver_study.txt)，首段种子 `882419635`。

![锦绘跨题材示例，阿尔托莉雅 · 圣堂精绘](preview_saber.jpg)

**阿尔托莉雅 · 圣堂精绘（跨题材）**：[examples/saber_cathedral.txt](examples/saber_cathedral.txt)，首段种子 `514928371`。

## 安装

在 Windows 11、RTX 4070 Laptop 8 GB、64 GB 内存、ComfyUI 0.49.0 上实测，单张 2560 × 1440 约 **4.4 分钟**。全部 11 个模型文件共约 **18.98 GiB（20.38 GB）**（若已安装过 `comfyui-ranfeng` 或 `comfyui-suiying`，底模/CLIP/VAE 与部分 LoRA 可直接复用，脚本会自动跳过已校验文件）。

1. [下载本仓库 ZIP](https://github.com/LosterAndy/comfyui-jinhui/archive/refs/heads/main.zip) 并解压，或 `git clone https://github.com/LosterAndy/comfyui-jinhui.git`。
2. 已有支持 Krea 2 的 ComfyUI 可跳到下一步；Windows NVIDIA 新环境可下载 [ComfyUI 0.49.0 便携包](https://github.com/Comfy-Org/ComfyUI/releases/download/v0.49.0/ComfyUI_windows_portable_nvidia.7z)。
3. 在本仓库目录打开 PowerShell，将第一行路径改成自己的 ComfyUI 便携包根目录：

```powershell
$Portable = 'D:\AI\ComfyUI_windows_portable'
$Python = Join-Path $Portable 'python_embeded\python.exe'
$Comfy = Join-Path $Portable 'ComfyUI'
& $Python -X utf8 .\install.py $Comfy
```

看到 `11 models verified` 后启动 ComfyUI，把 [jinhui.json](jinhui.json) 拖入画布，在 **Positive prompt** 节点中修改提示词即可运行。图片默认输出至 `ComfyUI/output`，前缀为 `Jinhui`。

源码安装的 ComfyUI 可直接运行：

```bash
python install.py /path/to/ComfyUI
python install.py /path/to/ComfyUI --check
```

### 下载与校验说明

- [models.json](models.json) 列出 11 个文件的直链、精确字节数、SHA-256 和相对 `ComfyUI/models` 的路径。所有 11 个文件均来自 HuggingFace、魔搭社区（ModelScope）和 GitHub Release 公开源，无需登录墙。
- 手动下载时请**严格使用 `path` 字段中的目标文件名**（例如 `fuzichoco_style_krea2_v1.safetensors` 需命名为 `krea2_fuzichoco.safetensors`，`Detailer_-_Krea2_project.safetensors` 需命名为 `Detailer_Beauty_Krea2.safetensors`）。
- 需要代理时在当前终端设置 `HTTPS_PROXY`，断线重跑自动断点续传，`--check` 为只读校验。

## 命令行出图

先启动本机 ComfyUI（默认 `127.0.0.1:8188`，其他端口加 `--port`）：

```powershell
& $Python -X utf8 .\render.py
& $Python -X utf8 .\render.py --prompt-file .\examples\shu_cny.txt --seed 514928371
& $Python -X utf8 .\render.py --prompt-file .\examples\nian_cny.txt --seed 317492856
& $Python -X utf8 .\render.py --prompt-file .\examples\silver_study.txt --seed 882419635
& $Python -X utf8 .\render.py --prompt-file .\examples\saber_cathedral.txt --seed 514928371
& $Python -X utf8 .\render.py --prompt-file .\prompt.txt --frame portrait --seed 123456
```

`--frame` 支持 `landscape`（2048×1152 → 2560×1440）和 `portrait`（1152×2048 → 1440×2560）。

## 核心参数与 LoRA 配比

| 环节 | 设置 |
| --- | --- |
| 底模 | `krea2_turbo_fp8_scaled.safetensors`（Krea 2 Turbo FP8） |
| 文本编码与解码 | `qwen3vl_4b_fp8_scaled.safetensors`（type `krea2`，纯净 CLIP 直连）、`qwen_image_vae.safetensors`（`VAEDecodeTiled` 512 / 64） |
| 第一段起稿 | `2048 × 1152`，8 步，`euler / simple`，CFG `1.0`，降噪 `1.0` |
| 潜空间放大 | `LatentUpscaleBy`（`bislerp`，`×1.25`）→ `2560 × 1440` |
| 第二段精修 | `2560 × 1440`，9 步，`euler / simple`，CFG `1.0`，降噪 `0.44`，固定种子 `43` |
| 负向条件 | `ConditioningZeroOut`（零负向） |

两段均仅加载模型权重（`LoraLoaderModelOnly`），避免污染 Qwen3-VL 文本理解。首段直接用 `2048 × 1152` 起稿（相比 `1280 × 720` 多出 2.56 倍潜空间像素），确保单根发丝、腕间雕花金镯、透纱刺绣与织锦暗纹在结构阶段就画实；二段追加 `si_(wooupp)` 专精眼睫墨线与瞳孔通透度。

| 顺序 | LoRA 文件 | 一段权重 | 二段权重 | 作用 |
| --- | --- | --- | --- | --- |
| 1 | `Krea2_CleanLine_SoftModernAnime_Mugi.safetensors` | 0.46 | 0.46 | 纯 2D 干净墨线骨架 |
| 2 | `Krea2_SoftCel_ThinImpasto_Mugi_v1.1.safetensors` | 0.45 | 0.45 | 干爽根根分明发丝与薄厚涂质感 |
| 3 | `Krea2_ruoganzhao_style.safetensors` | 0.55 | 0.55 | 利落斜切建筑阴影与丝绸褶皱 |
| 4 | `Krea2Rella_c1-st8000.safetensors` | 0.42 | 0.42 | 精细金丝饰品、瞳光与细发梢 |
| 5 | `krea2_fuzichoco.safetensors` | 0.36 | 0.36 | 花卉、织锦与繁复装饰层次 |
| 6 | `light_c1-st7000.safetensors` | 0.48 | 0.48 | 干净克制的斜切日光束（零重光雾） |
| 7 | `Detailer_Beauty_Krea2.safetensors` | 0.40 | 0.40 | 高频精细锐化 |
| 8 | `si_(wooupp)_000001000.safetensors` | — | 0.28 | 二段专精双目对称度与眼睫墨线 |

## 实测避坑经验

- **不要重复堆叠肢体部位词**：在 `2048 × 1152` 宽幅起稿下，如果提示词同时出现 `on both forearms` 以及 `right hand ... left hand`，容易额外生出第三只手；统一只用一对清晰的双手动作描写（如 `Her slender right hand firmly grips ... while her delicate left hand lightly steadies ...`）即可稳定双臂十指。
- **对称横图需主动铺陈两侧背景**：去掉海报文字后，对称居中的 16:9 横图左右两侧容易出现素色空墙；在提示词中明确安排两侧鎏金牡丹织锦、雕花隔扇窗格、宫灯垂穗、探入梅枝与斜切窗影，可获得饱满的商稿满构图。
- **保持干爽发丝与哑光瓷肌**：推荐明确写入 `dry silky ... separating cleanly into airy root-to-tip wispy individual strands` 与 `matte porcelain fair skin, zero plastic gloss, zero wet hair sheen, zero muddy bloom haze`，末尾统一加 `Continuous clean full-bleed illustration extending cleanly into all four empty corners.` 避免底角伪签名。

## 同系列其他开源工作流

- **碎影（Suiying）**：NVFP4 电影明暗锐线工作流 — [LosterAndy/comfyui-suiying](https://github.com/LosterAndy/comfyui-suiying)
- **染风（Ranfeng）**：FP8 厚涂油画平头刷笔触工作流 — [LosterAndy/comfyui-ranfeng](https://github.com/LosterAndy/comfyui-ranfeng)

## 来源与许可

感谢底模与各 LoRA 原作者及开源镜像维护者：
- [Comfy-Org / Krea-2](https://huggingface.co/Comfy-Org/Krea-2) 提供底模、文本编码器与 VAE。
- 魔搭社区 [Q491791643](https://www.modelscope.cn/models/Q491791643/Krea-2-Turbo_Fantasy_Anime_Style_Mugi_v1.1) 提供 `CleanLine` 与 `SoftCel_ThinImpasto`；[liangren26](https://www.modelscope.cn/models/liangren26/Krea_2_ruoganzhao_style) 提供 `ruoganzhao`。
- [k2loras / krea2-lora-archive](https://huggingface.co/k2loras/krea2-lora-archive) 提供 `Krea2Rella_c1-st8000` 与 `light_c1-st7000`；[RunningHubAI](https://huggingface.co/RunningHubAI/rh-krea-2-fuzichoco-style-lora) 提供 `fuzichoco_style_krea2_v1`。
- [kailongshu / comfyui-krea2-workflow-05 v1.0](https://github.com/kailongshu/comfyui-krea2-workflow-05/releases/tag/v1.0) 提供 `Detailer_Beauty_Krea2` 与 `si_(wooupp)_000001000`。

本仓库原创脚本、工作流配置和说明采用 [MIT 许可](LICENSE)，不包含模型权重。各第三方模型与生成图片的使用遵循各自许可。
