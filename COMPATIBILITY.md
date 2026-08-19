# 相容性與固定版本

本節點是依特定版本組合開發與測試。更新後若出現問題，幾乎總是因為 ComfyUI 或某個節點套件版本變動，而不是本節點本身。這份文件讓你能精確對照已測試的版本組合。

## 測試環境

| 元件 | 版本 |
|-----------|---------|
| ComfyUI | 0.33.0 |
| Python | 3.12.10 |
| PyTorch | 2.9.1+cu130 |
| OS | Windows 10/11 (portable ComfyUI) |

## 自訂節點套件

以下是本節點開發時所使用的提交 SHA。除非遇到問題，否則不必鎖定這些版本；這張表可作為備查。

| 套件 | 連結 | 測試提交 | 用途 |
|------|------|---------------|---------|
| ComfyUI-H3-Motion-Context-MultiRef | [GitHub](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) | `87de57b` | 串接／關鍵影格／延伸影片模式 |
| comfyui-vrgamedevgirl | [GitHub](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) | `3931613` | 音訊驅動模式 |
| ComfyUI-VideoHelperSuite | [GitHub](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) | `4ee72c0` | 不儲存時的預覽（關閉自動儲存） |
| ComfyUI-SeedVR2_VideoUpscaler | [GitHub](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) | `4490bd1` | 放大模式（SeedVR2） |
| Nvidia_RTX_Nodes_ComfyUI | [GitHub](https://github.com/Comfy-Org/Nvidia_RTX_Nodes_ComfyUI) | v0.1.3 | 放大模式（RTX VSR） |
| ComfyUI-MiniMax-H3-Turbo | [GitHub](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) | `4274783` | Turbo 預設 |
| ComfyUI-SolAttn_triton | [GitHub](https://github.com/kijai/ComfyUI-SolAttn_triton) | `842c4ea` | 快速預設 |
| comfyui-kjnodes | [GitHub](https://github.com/kijai/ComfyUI-KJNodes) | `3f20054` | 高品質預設（SageAttention）／即時預覽 |
| comfy-kitchen (pip) | [GitHub](https://github.com/Comfy-Org/comfy-kitchen) | 0.2.31 | Kitchen 晶片（ModelAttentionBackend） |
| ComfyUI-MiniMax-H3-Studio | [GitHub](https://github.com/thaakeno/ComfyUI-MiniMax-H3-Studio) | `99a868e` | 圖片模式 |

## 較新 ComfyUI 核心的已知問題

如果你的 ComfyUI 比測試版本新，而 H3 出現問題，請先將 ComfyUI 更新至最新版本；其中大多數問題已在上游修復。

### `ComfyUI-MiniMaxH3-Cache` 僅與串接及延伸影片衝突

本節點移除 H3 Cache 加速器，因為該套件尚未更新至較新的 ComfyUI 核心。它的啟動修補會以缺少原生 `denoise_mask`／`audio_denoise_mask` 參數與 `cond_audio` 區段的簽名取代 `MiniMaxH3Model._forward`；ComfyUI-H3-Motion-Context-MultiRef Update 6 會檢查這些內容，缺少時拒絕執行。上游 [PR #6](https://github.com/lihaoyun6/ComfyUI-MiniMaxH3-Cache/pull/6) 只移除 `time_shift_slope` 呼叫，沒有恢復這些簽名，因此更新套件也無法消除衝突。

該修補會在啟動時全域執行，因此即使節點圖中沒有快取節點，也會在 **ComfyUI 0.33 的串接與延伸影片** 中造成問題（已驗證：延伸影片會觸發 Motion-Context mask-engine 防護，串接會失敗並出現 `KeyError: 'cond_audio'`）。安裝套件時，關鍵影格與一般工作流（T2V／I2V／R2V／音訊驅動）不受影響且可正常執行。如果因其他工作流而保留套件，只有在要執行串接或延伸影片時才停用它（將資料夾重新命名為以小寫 `.disabled` 結尾）；否則上方的 Motion-Context 防護會拒絕這些模式。

### R2V：`shape mismatch: value tensor of shape [...] cannot be broadcast to indexing result of shape [...]`

2026-08-06 至 2026-08-13 之間的版本有核心錯誤（在 `comfy/ldm/minimax/model.py` 的 `all_video_rows[~img_update] = cond_video_rows` 失敗）。上游已於 2026-08-13 修復（提交 `e01fb4c`）。修復方式：將 ComfyUI 更新至最新版本。這不是參考圖片數量造成的問題。

## 模型

全部為官方模型，來源是 [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)：

| 檔案 | 資料夾 |
|------|--------|
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | `diffusion_models/` |
| `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | `diffusion_models/` |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/` |
| `minimax_h3_video_vae_fp16.safetensors` | `vae/` |
| `minimax_h3_audio_vae_fp32.safetensors` | `vae/` |
