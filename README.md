Local AI-to-STL Pipeline (Apple Silicon)

An open-source, offline workflow for converting text prompts and reference images into watertight, wall-thickness-verified .stl files ready for 3D printing—without paid cloud subscriptions or broken meshes.

Why Local 64GB Hardware Matters

• Zero Monthly API Credits: Cloud text-to-3D tools lock hobbyists into steep recurring fees and frequently output thin, non-manifold meshes that fail print-service checks.
• Non-Upgradeable Unified Memory: Running open-weight 3D generative models (Hunyuan3D-2, Trellis, TripoSR) alongside automated mesh-thickening scripts crashes 16GB–24GB machines. Because Apple Silicon permanently fuses memory onto the chip package at the factory, 64GB must be configured upfront (while storage stays minimal at 512GB and expands cheaply via external USB4 SSDs).

Project Roadmap

• [ ] Configure local Apple Silicon (MPS/MLX) inference for open-weight image/text-to-3D models
• [ ] Automate inward mesh solidification (minimum 1.5–2.0 mm wall thickness) and manifold repair for commercial print-service compliance
• [ ] Publish one-click setup scripts, hardware benchmarks, and free decorative STL templates for hobbyists
