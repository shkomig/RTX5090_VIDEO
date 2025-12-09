# 🚀 Quick Reference Card - AI Media System

## 📍 URLs
| Service | URL |
|---------|-----|
| SDXL/IPAdapter | http://localhost:9188 |
| WAN Video | http://localhost:9189 |
| TTS | http://localhost:9033 |

---

## 🎥 Image to Video (LightX2V 4-Step)
**File**: `wan_i2v_lightx2v_4step.json`

```
Steps: 4 | CFG: 1.0 | Shift: 9.0 | Denoise: 1.0
Frames: 49 | FPS: 24 | Resolution: 832x480
```

**זמן**: ~30-60 שניות

---

## 🖼️ Character Consistency (IPAdapter)
**File**: `ipadapter_sdxl_8step.json`

```
Steps: 8 | CFG: 1.5-2.0 | IPAdapter Weight: 0.7-0.85
Resolution: 1024x1024
```

**זמן**: ~3-5 שניות

---

## 🎨 Text to Image (SDXL Lightning)
**File**: `sdxl_basic_test.json`

```
Steps: 8 | CFG: 1.5-2.0 | Sampler: euler
Resolution: 1024x1024
```

**זמן**: ~2-3 שניות

---

## ⚡ Quick Commands

```powershell
# Start
cd C:\AI-MEDIA-RTX5090\services; .\start-stack.ps1

# Status
.\status-check.ps1

# Stop
.\stop-stack.ps1
```

---

## ⚠️ Remember
- ✅ Natural daylight images work best
- ✅ Detailed motion prompts
- ❌ No candles/fire (causes glowing)
- ❌ Don't use low denoise with LightX2V
