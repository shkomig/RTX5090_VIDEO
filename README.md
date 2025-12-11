# AI-MEDIA-RTX5090

Professional AI Media Generation System powered by NVIDIA RTX 5090

## Overview

AI-MEDIA-RTX5090 is a comprehensive AI media generation system featuring multiple specialized services for text-to-speech, image generation, and video creation. Built on Docker for easy deployment and optimized for NVIDIA RTX 5090 GPU.

## System Architecture

### Hardware Requirements
- **GPU**: NVIDIA RTX 5090 (32GB VRAM)
- **RAM**: 32GB+ recommended
- **CUDA**: 12.8+
- **OS**: Windows with WSL2 or Linux

### Core Services

| Service | Port | Description | Status |
|---------|------|-------------|--------|
| **ComfyUI (Wan Video)** | 9189 | Video generation with Wan 2.2 T2V models | ✅ Active |
| **ComfyUI (SDXL)** | 9188 | Image generation with SDXL | ✅ Active |
| **TTS Hebrew** | 9033 | Hebrew text-to-speech with Fairseq | ✅ Active |

## Features

### Video Generation (Wan 2.2)
- Text-to-Video (T2V) generation
- Image-to-Video (I2V) generation
- High quality 1280x704 resolution
- Up to 57 frames (3.5 seconds @ 16fps)
- FP8 scaled models for memory efficiency

### Image Generation (SDXL)
- High-resolution image synthesis
- Multiple checkpoint support
- LoRA integration
- ControlNet capabilities

### Text-to-Speech
- Hebrew language support via Fairseq MMS
- FastAPI REST interface
- RTL (Right-to-Left) text handling
- Multiple voice styles

### Custom Nodes
- **SeedVR2 VideoUpscaler**: Video upscaling with RTX 5090 optimization
- **AnimateDiff Evolved**: Animation generation
- **GGUF Support**: Quantized model loading
- **VideoHelperSuite**: Video processing utilities

## Quick Start

### Prerequisites
```bash
# Windows with WSL2
wsl --install

# Docker Desktop
# Install from: https://www.docker.com/products/docker-desktop
```

### Launch Services
```bash
# Start all services
cd services
powershell -ExecutionPolicy Bypass -Command ".\start-stack.ps1"

# Check status
docker ps
```

### Access Points
- **Wan ComfyUI**: http://localhost:9189
- **SDXL ComfyUI**: http://localhost:9188
- **TTS API**: http://localhost:9033

## Technical Stack

### Core Framework
- **ComfyUI**: v0.4.0
- **PyTorch**: 2.9.1+cu128
- **Python**: 3.10.12
- **CUDA**: 12.8

### Models
- **Wan 2.2 T2V**: 14B parameters, fp8_scaled
- **SDXL**: Various checkpoints
- **Fairseq Hebrew TTS**: VITS architecture
- **AnimateDiff**: Motion modules

### Key Dependencies
- PyTorch 2.9.1 (RTX 5090 sm_120 support)
- Coqui TTS 0.27.2 (Fairseq bug fixes)
- Transformers 4.52.1+
- Diffusers 0.35.2+

## Workflows

Pre-configured workflows available in [workflows/](./workflows/):
- `wan_basic_workflow.json` - Basic Wan 2.2 T2V generation
- `WAN-T2V-720p-FIXED.json` - Optimized 720p workflow
- Additional workflows in subdirectories

## Documentation

Comprehensive documentation available in:
- [MCP.MD](./MCP.MD) - Master system documentation
- [AI_MEDIA_SYSTEM.mcp.json](./AI_MEDIA_SYSTEM.mcp.json) - Structured system info
- [TTS_HEBREW_RECOMMENDATIONS.md](./TTS_HEBREW_RECOMMENDATIONS.md) - TTS setup guide

## Version History

### v2.1.0 (2025-12-11)
- ✅ Updated ComfyUI to v0.4.0
- ✅ Added SeedVR2 VideoUpscaler custom node
- ✅ Fixed RealESRGAN torchvision compatibility
- ✅ System fully operational with all nodes

### v2.0.0 (2025-12-10)
- ✅ Hebrew TTS Service operational
- ✅ Upgraded PyTorch 2.4.1 → 2.7.0+cu128 for RTX 5090
- ✅ Fixed Fairseq model loading
- ✅ Switched to maintained coqui-tts fork (0.27.2)

### v1.0.0 (Initial Release)
- ✅ Basic ComfyUI setup
- ✅ Wan video generation
- ✅ SDXL image generation

## Repository Structure

```
AI-MEDIA-RTX5090/
├── services/               # Docker services
│   ├── wan-video/         # Wan ComfyUI service
│   ├── sdxl/              # SDXL ComfyUI service
│   └── tts-hebrew/        # Hebrew TTS service
├── workflows/             # ComfyUI workflow files
├── models/                # Model storage (gitignored)
├── outputs/               # Generated outputs (gitignored)
├── docs/                  # Documentation
└── README.md             # This file
```

## Performance Optimization

### RTX 5090 Specific
- PyTorch 2.9.1+ required for sm_120 compute capability
- CUDA 12.8 for optimal performance
- FP8 scaled models for memory efficiency
- Async weight offloading with 2 streams

### Memory Management
- **VRAM**: ~30GB available for models
- **RAM**: Pinned memory optimization enabled
- **Offloading**: Automatic weight management

## Troubleshooting

### Common Issues

**GPU Not Detected:**
```bash
# Check NVIDIA drivers
nvidia-smi

# Verify CUDA
nvcc --version
```

**Container Health Issues:**
```bash
# Check logs
docker logs rtx5090-wan --tail 50

# Restart service
docker restart rtx5090-wan
```

**ComfyUI Not Loading:**
- Wait for ComfyUI Manager to fetch registry (can take 2-3 minutes)
- Check logs for model download progress
- Verify port availability (9189, 9188, 9033)

## Contributing

This is a personal AI media generation system. Documentation and workflow improvements are welcome.

## License

See individual service directories for specific licenses.

## Acknowledgments

- ComfyUI community
- Wan video model developers
- Coqui TTS team
- NVIDIA for RTX 5090 support

---

**Last Updated**: 2025-12-11
**System Status**: ✅ All Services Operational
**GPU**: NVIDIA GeForce RTX 5090 (32GB)
