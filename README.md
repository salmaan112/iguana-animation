
## 📁 Project 4: Iguana Animation (3D Creative AI)

**File:** `README.md`

```markdown
# 🦎 Iguana Animation

A complete **3D animation pipeline** in Blender featuring modeling, rigging, texturing, and rendering — with **Python automation** for production efficiency.

[![Blender](https://img.shields.io/badge/Blender-3.6+-orange.svg)](https://blender.org)
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🎬 What Was Created

- **3D Character Model** — Fully modeled iguana with detailed anatomy
- **Rigging System** — Custom bone structure with IK/FK switches
- **Texture Painting** — Hand-painted diffuse, normal, and roughness maps
- **Animation** — Walk cycle, idle pose, and interaction sequences
- **Rendering** — Cycles engine with optimized lighting setup
- **Python Automation** — Scripts to batch-render and automate repetitive tasks

---

## 🤖 Python Automation Scripts

| Script | Purpose | Time Saved |
|--------|---------|------------|
| `batch_render.py` | Render all camera angles overnight | 6+ hours |
| `auto_rig.py` | Apply standard rig to new models | 2 hours/model |
| `texture_baker.py` | Bake high-poly to low-poly maps | 3 hours |
| `render_farm.py` | Distribute renders across machines | 50% faster |

---

## 🎥 Animation Breakdown
Pre-Production          Production              Post-Production
────────────────        ──────────────          ───────────────
Concept Sketches    →   3D Modeling         →   Compositing
│                       │                       │
└─▶ Reference Gathering └─▶ Sculpting           └─▶ Color Grading
│                       │                       │
└─▶ Storyboard      └─▶ Retopology        └─▶ Final Render
│                       │
└─▶ UV Unwrapping       └─▶ Output (MP4/PNG)
│
└─▶ Texturing
│
└─▶ Rigging
│
└─▶ Animation
│
└─▶ Lighting

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/iguana-animation.git
cd iguana-animation

# Install Blender Python API (if running scripts externally)
pip install fake-bpy-module-latest

# Run automation script
blender --background --python scripts/batch_render.py

# Or open .blend file in Blender
# File → Open → iguana_master.blend
iguana-animation/
├── models/
│   ├── iguana_high_poly.blend      # Sculpted detail model
│   ├── iguana_low_poly.blend       # Game-ready optimized model
│   └── iguana_rigged.blend         # Final rigged character
├── textures/
│   ├── diffuse/
│   ├── normal/
│   ├── roughness/
│   └── subsurface/
├── animations/
│   ├── walk_cycle.blend
│   ├── idle_pose.blend
│   └── interaction_set.blend
├── scripts/
│   ├── batch_render.py
│   ├── auto_rig.py
│   ├── texture_baker.py
│   └── render_farm.py
├── renders/
│   ├── stills/                     # High-res promotional images
│   └── sequences/                  # Animation frames
├── reference/
│   └── iguana_reference_photos/
└── README.md
# scripts/batch_render.py
import bpy
import os

def batch_render_cameras():
    """Render from all cameras and save to organized folders."""
    scene = bpy.context.scene
    render_folder = bpy.path.abspath("//renders/")
    os.makedirs(render_folder, exist_ok=True)
    
    for camera in bpy.data.cameras:
        scene.camera = bpy.data.objects[camera.name]
        filepath = os.path.join(render_folder, f"{camera.name}.png")
        scene.render.filepath = filepath
        bpy.ops.render.render(write_file=True)
        print(f"✓ Rendered: {camera.name}")

if __name__ == "__main__":
    batch_render_cameras()
