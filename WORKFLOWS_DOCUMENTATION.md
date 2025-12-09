# 🎬 AI Media System - Workflows Documentation

## תאריך עדכון: December 9, 2025

---

# 🏆 סיכום המסע - מה עובד מצוין!

לאחר שעות של ניסוי וטעייה, הגענו לתצורה אופטימלית עם 3 workflows מרכזיים.

---

## 📁 מיקום ה-Workflows

כל ה-workflows הפועלים נמצאים בתיקייה:
```
C:\AI-MEDIA-RTX5090\
```

---

# 🎥 Workflow 1: Image to Video (I2V)
## `wan_i2v_lightx2v_4step.json`

### 📋 תיאור
המרת תמונה סטטית לסרטון וידאו באמצעות WAN 2.2 עם LightX2V LoRA.
**מהירות: 5-10x יותר מהיר מ-WAN רגיל!**

### ⚙️ הגדרות אופטימליות

| פרמטר | ערך | הסבר |
|--------|------|-------|
| **Model** | `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors` | מודל 14B באיכות FP8 |
| **LoRA** | `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors` | LoRA ייעודי ל-4 steps |
| **Steps** | `4` | רק 4 צעדים! (במקום 30) |
| **CFG** | `1.0` | נמוך מאוד - ייחודי ל-LightX2V |
| **Shift** | `9.0` | אופטימלי ל-LightX2V |
| **Denoise** | `1.00` | חופש מלא לתנועה |
| **Sampler** | `euler` | הכי יציב |
| **Scheduler** | `simple` | מומלץ ל-LightX2V |
| **Length** | `49 frames` | 2 שניות @ 24fps |
| **Resolution** | `832x480` או `480x832` | יחס 16:9 |
| **FPS** | `24` | סטנדרטי לסרטים |

### 🎯 טיפים לתוצאות מיטביות

#### ✅ מה כן לעשות:
- **תמונת קלט איכותית** - תאורת יום טבעית
- **פרומפטים מורחבים** - תיאור תנועה ספציפי
- **רקע פשוט** - עוזר לשמור על עקביות

#### ❌ מה לא לעשות:
- תמונות עם נר בוער - יוצר glowing קיצוני
- Denoise נמוך (0.5-0.6) - תנועה מינימלית או עיוותים
- Shift גבוה מדי (8.0+) עם denoise גבוה - שינויים דרמטיים מדי

### 📝 דוגמה לפרומפט טוב
```
A woman with long brown hair gently turns her head to the right, 
soft natural lighting, subtle smile appearing on her face, 
hair flowing naturally with the movement, cinematic quality
```

### 🕐 זמן ריצה משוער
- **RTX 5090 32GB**: ~30-60 שניות
- **RTX 4090 24GB**: ~60-90 שניות

### 🔗 Container & Port
- **Container**: `rtx5090-wan`
- **Port**: `9189`
- **URL**: `http://localhost:9189`

---

# 🖼️ Workflow 2: Character Consistency (IPAdapter)
## `ipadapter_sdxl_8step.json`

### 📋 תיאור
שמירה על עקביות דמות בין תמונות - Image to Image עם IPAdapter.
יוצר תמונות חדשות תוך שמירה על מאפייני הדמות המקורית.

### ⚙️ הגדרות אופטימליות

| פרמטר | ערך | הסבר |
|--------|------|-------|
| **Base Model** | `RealVisXL_V5.0_Lightning.safetensors` | SDXL Lightning 8-step |
| **IPAdapter Model** | `ip-adapter-plus_sdxl_vit-h.safetensors` | IPAdapter Plus |
| **CLIP Vision** | `CLIP-ViT-H-14-laion2B-s32B-b79K.safetensors` | CLIP Vision Encoder |
| **Steps** | `8` | Lightning model steps |
| **CFG** | `1.5-2.0` | נמוך ל-Lightning |
| **IPAdapter Weight** | `0.7-0.85` | משקל השפעת התמונה המקורית |
| **Denoise** | `0.6-0.8` | איזון בין נאמנות לשינוי |

### 🎯 שימושים מומלצים
- יצירת תמונות מרובות של אותה דמות
- שינוי פוזה/רקע תוך שמירה על הדמות
- סגנונות שונים לאותו אדם

### 🔗 Container & Port
- **Container**: `rtx5090-sdxl`
- **Port**: `9188`
- **URL**: `http://localhost:9188`

---

# 🎨 Workflow 3: Text to Image
## `sdxl_basic_test.json`

### 📋 תיאור
יצירת תמונות מטקסט באמצעות SDXL Lightning.
מהיר ואיכותי ליצירת תמונות חדשות.

### ⚙️ הגדרות אופטימליות

| פרמטר | ערך | הסבר |
|--------|------|-------|
| **Model** | `RealVisXL_V5.0_Lightning.safetensors` | SDXL Lightning |
| **Steps** | `8` | Lightning optimized |
| **CFG** | `1.5-2.0` | נמוך ל-Lightning |
| **Sampler** | `euler` | מומלץ |
| **Scheduler** | `sgm_uniform` | Lightning scheduler |
| **Resolution** | `1024x1024` | SDXL native |

### 🔗 Container & Port
- **Container**: `rtx5090-sdxl`
- **Port**: `9188`
- **URL**: `http://localhost:9188`

---

# 🔄 Frame Interpolation (Bonus)

### 📋 תיאור
להפיכת 24fps ל-48fps או 60fps לתנועה חלקה יותר.

### כלים מומלצים
- **RIFE** - Real-Time Intermediate Flow Estimation
- **FILM** - Frame Interpolation for Large Motion

### שימוש ב-ComfyUI
Node: `RIFE VFI` או `FILM VFI`
- Input: וידאו 24fps
- Output: וידאו 48/60fps
- Multiplier: 2x או 2.5x

---

# 🏗️ ארכיטקטורת המערכת

```
┌─────────────────────────────────────────────────────────────┐
│                    AI-MEDIA-RTX5090                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   rtx5090-sdxl  │  │   rtx5090-wan   │  │ rtx5090-tts │ │
│  │     :9188       │  │     :9189       │  │    :9033    │ │
│  │                 │  │                 │  │             │ │
│  │  • SDXL Images  │  │  • WAN Video    │  │  • Hebrew   │ │
│  │  • IPAdapter    │  │  • I2V/T2V      │  │    TTS      │ │
│  │  • Lightning    │  │  • LightX2V    │  │             │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                      Models Storage                         │
│  C:\AI-MEDIA-RTX5090\models\                               │
│  ├── wan\          (WAN 2.2 models, VAE, LoRAs)           │
│  ├── flux\         (Future use)                            │
│  └── hf-cache\     (HuggingFace cache)                     │
└─────────────────────────────────────────────────────────────┘
```

---

# 📊 מודלים מותקנים

## WAN Container (`rtx5090-wan`)

### Diffusion Models (`/opt/ComfyUI/models/unet/`)
| Model | Size | Usage |
|-------|------|-------|
| `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors` | ~14GB | I2V High Noise |
| `wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors` | ~14GB | I2V Low Noise |
| `wan2.2_t2v_high_noise_14B_fp8_scaled.safetensors` | ~14GB | T2V High Noise |
| `wan2.2_t2v_low_noise_14B_fp8_scaled.safetensors` | ~14GB | T2V Low Noise |

### LoRAs (`/opt/ComfyUI/models/loras/`)
| Model | Size | Usage |
|-------|------|-------|
| `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors` | ~1.2GB | 4-Step Fast I2V |
| `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors` | ~1.2GB | 4-Step Fast I2V |

### Text Encoder
| Model | Size |
|-------|------|
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | ~6.4GB |

### VAE
| Model | Size |
|-------|------|
| `wan_2.1_vae.safetensors` | ~242MB |

## SDXL Container (`rtx5090-sdxl`)

### Checkpoints
| Model | Usage |
|-------|-------|
| `RealVisXL_V5.0_Lightning.safetensors` | 8-Step Lightning |

### IPAdapter Models
| Model | Usage |
|-------|-------|
| `ip-adapter-plus_sdxl_vit-h.safetensors` | Character Consistency |
| `ip-adapter-faceid_sdxl_lora.safetensors` | Face ID LoRA |

### CLIP Vision
| Model |
|-------|
| `CLIP-ViT-H-14-laion2B-s32B-b79K.safetensors` |

---

# ❌ מה שלא עבד (לימוד מטעויות)

## WAN 2.2 רגיל (30 steps) - ללא LightX2V
- **בעיה**: תוצאות לא עקביות, זמן ארוך
- **פתרון**: LightX2V 4-step

## תמונות עם נר בוער
- **בעיה**: Glowing קיצוני, הצפה של אור
- **פתרון**: תאורת יום טבעית

## Denoise נמוך (0.5-0.6)
- **בעיה**: תנועה מינימלית או עיוותים
- **פתרון**: Denoise 1.0 עם LightX2V

## Shift גבוה מדי עם Denoise גבוה
- **בעיה**: שינויים דרמטיים מדי
- **פתרון**: Shift 9.0 + Denoise 1.0 (איזון)

---

# 🚀 Quick Start Commands

## הפעלת כל ה-Stack
```powershell
cd C:\AI-MEDIA-RTX5090\services
.\start-stack.ps1
```

## בדיקת סטטוס
```powershell
.\status-check.ps1
```

## עצירת ה-Stack
```powershell
.\stop-stack.ps1
```

## גישה ל-UI
- **SDXL/IPAdapter**: http://localhost:9188
- **WAN Video**: http://localhost:9189
- **TTS**: http://localhost:9033

---

# 📈 Performance Benchmarks (RTX 5090 32GB)

| Workflow | Resolution | Frames | Time |
|----------|------------|--------|------|
| LightX2V I2V | 832x480 | 49 | ~30-60s |
| IPAdapter | 1024x1024 | 1 | ~3-5s |
| SDXL Lightning | 1024x1024 | 1 | ~2-3s |

---

# 🎉 Success Story

המערכת מוכנה לשימוש עם:
- ✅ Image to Video באיכות גבוהה ובמהירות
- ✅ Character Consistency עם IPAdapter
- ✅ Text to Image עם SDXL Lightning
- ✅ Frame Interpolation לחלקות נוספת
- ✅ Hebrew TTS (Text to Speech)

**Happy Creating! 🎬🖼️🎨**
