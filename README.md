# MAIA

**Motion Animation & Identity Acquisition**

Volumetric video to 3D human reconstruction pipeline. Capture video of humans and play it back as animated 3D meshes in VR/AR - "Matrix replay" style.

## Architecture

```
┌─────────────────┐     ┌─────────────────┐
│   maia-backend  │────▶│  maia-frontend  │
│   (RunPod GPU)  │     │   (Vercel/Web)  │
└─────────────────┘     └─────────────────┘
        │                       │
        ▼                       ▼
   Video → SMPL           3D Mesh Viewer
   SAM3 Tracking          Timeline Controls
   World Grounding        VR/AR Playback
```

## Repositories

| Repo | Description | Deploy |
|------|-------------|--------|
| [maia-backend](https://github.com/Dexin-Huang/maia-backend) | FastAPI + SAM3D Body | RunPod |
| [maia-frontend](https://github.com/Dexin-Huang/maia-frontend) | React Three Fiber | Vercel |

## Quick Start

### Backend (RunPod)

```bash
git clone https://github.com/Dexin-Huang/maia-backend.git
cd maia-backend
export HUGGINGFACE_HUB_TOKEN=hf_your_token
./setup_runpod.sh
uvicorn app.sam3d_api:app --host 0.0.0.0 --port 8000
```

### Frontend (Local/Vercel)

```bash
git clone https://github.com/Dexin-Huang/maia-frontend.git
cd maia-frontend
npm install
echo "NEXT_PUBLIC_API_URL=https://your-runpod-url" > .env.local
npm run dev
```

## Pipeline

1. **Video Input** → Upload MP4/MOV
2. **SAM3 Tracking** → Identity-consistent person segmentation
3. **SAM3D Body** → SMPL mesh recovery per frame
4. **Temporal Smoothing** → One-Euro filter + foot contact
5. **World Grounding** → Floor at Y=0, pelvis stabilization
6. **3D Output** → Animated SMPL meshes for VR/AR

## Tech Stack

- **ML**: SAM3D Body, SAM3, PyTorch, CUDA
- **Backend**: FastAPI, SSE streaming
- **Frontend**: Next.js, React Three Fiber, Three.js
- **Deploy**: RunPod (GPU), Vercel (Web)

## Related Work

- [SAM-Body4D](https://github.com/gaomingqi/sam-body4d) - Training-free 4D human mesh recovery
- [SAM 3D Body](https://huggingface.co/facebook/sam-3d-body-dinov3) - Meta's human mesh recovery
