# 🚀 PyTorch M4 Acceleration Core

This repository contains boilerplate scripts and setup instructions for running hardware-accelerated neural networks on the **Apple Silicon M4** chip. By leveraging the **Metal Performance Shaders (MPS)** backend, we can offload tensor computations from the CPU to the high-performance M4 GPU.

---

## 🛠 Prerequisites

* **Hardware:** MacBook Air M4 (16GB Unified Memory)
* **OS:** macOS 14.0 (Sonoma) or later
* **Python:** 3.10+ (Recommended)

## 📦 Installation

It is highly recommended to use a virtual environment to isolate your projects.

```bash
# Create and activate environment
python3 -m venv m4_pytorch
source m4_pytorch/bin/activate

# Install the latest PyTorch with MPS support
pip install torch torchvision torchaudio pandas matplotlib

# Just check with simple command for checking gpu availablity
torch.backends.mps.is_available()