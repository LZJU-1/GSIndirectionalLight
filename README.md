# GSIndirectionalLight

This repository is based on the official implementation of **3D Gaussian Splatting for Real-Time Radiance Field Rendering** by GraphDECO/Inria. It keeps the original Gaussian Splatting training, rendering, and evaluation pipeline, with local setup notes for training scenes in this workspace.

Original project:

- Paper: https://repo-sam.inria.fr/fungraph/3d_gaussian_splatting/
- Upstream repository: https://github.com/graphdeco-inria/gaussian-splatting

## Repository Layout

```text
.
├── train.py                         # Train a Gaussian Splatting scene
├── render.py                        # Render images from a trained model
├── metrics.py                       # Compute evaluation metrics
├── convert.py                       # Convert custom image sets with COLMAP
├── arguments/                       # CLI argument definitions
├── gaussian_renderer/               # Differentiable Gaussian renderer wrapper
├── scene/                           # Scene loading and Gaussian model logic
├── submodules/                      # CUDA/C++ extension submodules
├── data/                            # Local datasets, ignored by git
└── output/                          # Training outputs, ignored by git
```

The local dataset currently follows the standard COLMAP layout:

```text
data/tandt/truck/
├── images/
└── sparse/0/
    ├── cameras.bin
    ├── images.bin
    └── points3D.bin
```

## Environment

The expected conda environment is:

```bash
conda activate gaussian_splatting
```

Quick CUDA check:

```bash
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.device_count())"
```

Expected output should include:

```text
True 1
```

In this LXC/container setup, `nvidia-smi` may report an NVML driver/library mismatch while PyTorch still sees CUDA. Training only requires PyTorch CUDA access, so first verify with the Python command above.

## Training

Run a short smoke test before starting a full training job:

```bash
conda activate gaussian_splatting
cd /ssd4/lzj/gaussian-splatting

python train.py -s data/tandt/truck -m output/truck_smoke \
  --iterations 10 \
  --test_iterations -1 \
  --save_iterations 10 \
  --disable_viewer
```

Full Truck training, using the default 30,000 iterations:

```bash
python train.py -s data/tandt/truck -m output/truck --disable_viewer
```

Recommended long-running workflow with `tmux`:

```bash
tmux new -s gs_truck
conda activate gaussian_splatting
cd /ssd4/lzj/gaussian-splatting
python train.py -s data/tandt/truck -m output/truck --disable_viewer
```

Detach from tmux:

```text
Ctrl-b d
```

Reattach:

```bash
tmux attach -t gs_truck
```

## Rendering

After training, render the trained model:

```bash
python render.py -m output/truck
```

If the model was trained with an evaluation split:

```bash
python train.py -s data/tandt/truck -m output/truck_eval --eval --disable_viewer
python render.py -m output/truck_eval
python metrics.py -m output/truck_eval
```

## Common Options

- `-s`, `--source_path`: dataset path, for example `data/tandt/truck`
- `-m`, `--model_path`: output model directory, for example `output/truck`
- `--iterations`: total training iterations, default `30000`
- `--test_iterations`: iterations for validation; use `-1` to skip validation in quick tests
- `--save_iterations`: iterations for saving Gaussians
- `--checkpoint_iterations`: iterations for saving resumable checkpoints
- `--start_checkpoint`: resume from a checkpoint
- `--disable_viewer`: disable the network GUI viewer socket

## Git And Remote Setup

This repository should push to:

```text
git@github.com:LZJU-1/GSIndirectionalLight.git
```

Check current remote:

```bash
git remote -v
```

Set the remote to the target repository:

```bash
git remote set-url origin git@github.com:LZJU-1/GSIndirectionalLight.git
```

If `origin` does not exist:

```bash
git remote add origin git@github.com:LZJU-1/GSIndirectionalLight.git
```

Push the current `main` branch:

```bash
git push -u origin main
```

Large local data and model outputs should not be committed. `data/` and `output/` are ignored by git.

## Troubleshooting

### PyTorch sees no GPU

Check device nodes and PyTorch CUDA:

```bash
ls -l /dev/nvidia*
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.device_count())"
```

If `/dev/nvidia*` is missing in an LXC container, the GPU must be passed through from the host/container configuration.

### `nvidia-smi` reports NVML mismatch

Example:

```text
Failed to initialize NVML: Driver/library version mismatch
```

This means the loaded kernel driver and the container's NVIDIA user-space libraries do not match. In the current machine, PyTorch CUDA may still work. A host reboot or aligning the container's NVIDIA packages with the loaded kernel driver usually fixes `nvidia-smi`.

### Training runs out of memory

Try reducing validation spikes and densification pressure:

```bash
python train.py -s data/tandt/truck -m output/truck \
  --test_iterations -1 \
  --densify_grad_threshold 0.0005 \
  --disable_viewer
```

## Citation

If this project is used for research, cite the original 3D Gaussian Splatting paper:

```bibtex
@Article{kerbl3Dgaussians,
  author  = {Kerbl, Bernhard and Kopanas, Georgios and Leimk{\"u}hler, Thomas and Drettakis, George},
  title   = {3D Gaussian Splatting for Real-Time Radiance Field Rendering},
  journal = {ACM Transactions on Graphics},
  number  = {4},
  volume  = {42},
  month   = {July},
  year    = {2023},
  url     = {https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/}
}
```

## License

This repository inherits the original non-commercial research license from GraphDECO/Inria. See [LICENSE.md](LICENSE.md).
