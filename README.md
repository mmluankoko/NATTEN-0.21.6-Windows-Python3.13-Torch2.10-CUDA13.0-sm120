# NATTEN 0.21.6 Windows Wheel — Python 3.13 / PyTorch 2.10 / CUDA 13.0 / sm_120

[English](#english) · [中文](#中文)

> Unofficial community build of NATTEN with CUDA `libnatten` for Windows and
> NVIDIA Blackwell consumer GPUs (`sm_120`).
>
> 面向 Windows 和 NVIDIA Blackwell 消费级显卡（`sm_120`）的非官方社区版
> NATTEN CUDA `libnatten` 轮子。

## English

### What is this?

This repository distributes a prebuilt binary wheel for
[NATTEN 0.21.6](https://github.com/SHI-Labs/NATTEN/tree/v0.21.6). It targets
the exact Windows stack below and includes the compiled CUDA `libnatten`
extension.

This wheel can be used by
[Saganaki22/Pixal3D-ComfyUI](https://github.com/Saganaki22/Pixal3D-ComfyUI)
to enable NATTEN-backed NAF refinement. It is also suitable for other projects
that require the same NATTEN/Python/PyTorch/CUDA/GPU combination.

### Compatibility

| Component | Required value |
|---|---|
| Operating system | Windows x86-64 |
| Python | CPython 3.13 (`cp313`) |
| NATTEN | 0.21.6 |
| PyTorch | 2.10.0 |
| PyTorch CUDA build | CUDA 13.0 (`cu130`) |
| GPU architecture | NVIDIA Blackwell `sm_120` / compute capability 12.0 |
| Binary extension | CUDA `libnatten` included |

The wheel was validated on:

- NVIDIA GeForce RTX 5090 Laptop GPU
- Windows x86-64
- Python 3.13.12
- PyTorch 2.10.0+cu130
- CUDA 13.0
- FP32, FP16, and BF16 NATTEN forward and backward passes

Other `sm_120` GPUs are expected to work, but the RTX 5090 Laptop GPU is the
hardware on which this release was directly tested.

### Download and install

Download the wheel from the
[latest GitHub Release](https://github.com/mmluankoko/NATTEN-0.21.6-Windows-Python3.13-Torch2.10-CUDA13.0-sm120/releases/latest),
then install it into the Python environment used by ComfyUI:

```powershell
python -m pip install --no-deps "NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl"
```

Direct installation:

```powershell
python -m pip install --no-deps "https://github.com/mmluankoko/NATTEN-0.21.6-Windows-Python3.13-Torch2.10-CUDA13.0-sm120/releases/download/natten-v0.21.6-py313-torch2.10-cu130-sm120/NATTEN-0.21.6%2Btorch2100cu130-cp313-cp313-win_amd64.whl"
```

Use the exact Python executable that launches ComfyUI. For a ComfyUI virtual
environment, for example:

```powershell
.\ComfyUI\.venv\Scripts\python.exe -m pip install --no-deps "NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl"
```

`--no-deps` is intentional: it prevents pip from replacing the PyTorch build
already used by ComfyUI.

### Verify CUDA NATTEN

```python
import torch
import natten
from natten import functional as F

print("PyTorch:", torch.__version__)
print("PyTorch CUDA:", torch.version.cuda)
print("NATTEN:", natten.__version__)
print("HAS_LIBNATTEN:", natten.HAS_LIBNATTEN)
print("GPU:", torch.cuda.get_device_name(0))
print("Capability:", torch.cuda.get_device_capability(0))

assert natten.HAS_LIBNATTEN
assert torch.cuda.get_device_capability(0) == (12, 0)

q = torch.randn(1, 16, 16, 4, 32, device="cuda", requires_grad=True)
k = torch.randn_like(q, requires_grad=True)
v = torch.randn_like(q, requires_grad=True)
out = F.na2d(q, k, v, kernel_size=3)
out.square().mean().backward()
torch.cuda.synchronize()
print("NATTEN CUDA forward/backward: OK", tuple(out.shape))
```

For Pixal3D-ComfyUI, after this test succeeds, strict NAF can be enabled with:

- `naf_mode=strict`
- `preload_naf=true`

NATTEN is only one Pixal3D dependency. This wheel does **not** include
`flex_gemm`, `cumesh`, `o_voxel`, `drtk`, FlashAttention, or the Pixal3D model.
See the
[Pixal3D-ComfyUI installation guide](https://github.com/Saganaki22/Pixal3D-ComfyUI)
for the complete dependency list.

### Integrity

Wheel:

```text
NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl
```

SHA256:

```text
0987547DE60F1B1E7D8C2C7C15FBEAE1FE26B128F5FECCB240CE228148A871F7
```

### Important limitations

- This is an exact binary build, not a universal Windows wheel.
- It is not intended for Python 3.12, PyTorch 2.8/2.9, CUDA 12.8, Linux, or
  GPUs with another compute capability.
- A `no kernel image is available for execution on the device` error normally
  means the wheel and GPU architecture do not match.
- This is an unofficial community binary. It is not an official release from
  SHI-Labs, TencentARC, Pixal3D, or the Pixal3D-ComfyUI maintainers.

### Build information

- Source: upstream NATTEN tag `v0.21.6`
- CUDA code generation: `compute_120,sm_120`
- Build Python: 3.13.12
- Build PyTorch: 2.10.0+cu130
- CUDA compiler: NVIDIA CUDA 13.0
- Host compiler: MSVC 19.44
- Upstream license and notice files are included inside the wheel.

---

## 中文

### 这是什么？

本仓库发布
[NATTEN 0.21.6](https://github.com/SHI-Labs/NATTEN/tree/v0.21.6)
的 Windows 预编译二进制轮子。它针对下表中的精确环境构建，并包含已经编译好的
CUDA `libnatten` 扩展。

这个轮子可用于
[Saganaki22/Pixal3D-ComfyUI](https://github.com/Saganaki22/Pixal3D-ComfyUI)，
为 Pixal3D 的 NAF refinement 提供 NATTEN CUDA 支持。其他使用相同
NATTEN、Python、PyTorch、CUDA 和 GPU 架构的项目也可以使用。

### 兼容范围

| 组件 | 必须匹配的版本 |
|---|---|
| 操作系统 | Windows x86-64 |
| Python | CPython 3.13（`cp313`） |
| NATTEN | 0.21.6 |
| PyTorch | 2.10.0 |
| PyTorch CUDA 版本 | CUDA 13.0（`cu130`） |
| GPU 架构 | NVIDIA Blackwell `sm_120` / 计算能力 12.0 |
| 二进制扩展 | 已包含 CUDA `libnatten` |

本轮子已在以下环境完成实机验证：

- NVIDIA GeForce RTX 5090 Laptop GPU
- Windows x86-64
- Python 3.13.12
- PyTorch 2.10.0+cu130
- CUDA 13.0
- FP32、FP16、BF16 的 NATTEN 前向与反向传播

其他 `sm_120` 显卡预计可以使用，但本 Release 的直接测试硬件是
RTX 5090 Laptop GPU。

### 下载和安装

从
[最新 GitHub Release](https://github.com/mmluankoko/NATTEN-0.21.6-Windows-Python3.13-Torch2.10-CUDA13.0-sm120/releases/latest)
下载轮子，然后安装到 ComfyUI 实际使用的 Python 环境：

```powershell
python -m pip install --no-deps "NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl"
```

也可以直接联网安装：

```powershell
python -m pip install --no-deps "https://github.com/mmluankoko/NATTEN-0.21.6-Windows-Python3.13-Torch2.10-CUDA13.0-sm120/releases/download/natten-v0.21.6-py313-torch2.10-cu130-sm120/NATTEN-0.21.6%2Btorch2100cu130-cp313-cp313-win_amd64.whl"
```

请使用启动 ComfyUI 的那个 Python。以虚拟环境安装为例：

```powershell
.\ComfyUI\.venv\Scripts\python.exe -m pip install --no-deps "NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl"
```

这里故意使用 `--no-deps`，避免 pip 替换 ComfyUI 当前正在使用的 PyTorch。

### 验证 CUDA NATTEN

请运行英文部分提供的 Python 验证代码。正确结果应满足：

- `natten.HAS_LIBNATTEN` 为 `True`
- GPU 计算能力为 `(12, 0)`
- `F.na2d` 前向与反向运行成功

验证通过后，可在 Pixal3D-ComfyUI 中启用严格 NAF：

- `naf_mode=strict`
- `preload_naf=true`

NATTEN 只是 Pixal3D 的一个依赖。本轮子**不包含** `flex_gemm`、`cumesh`、
`o_voxel`、`drtk`、FlashAttention 或 Pixal3D 模型。完整依赖请查看
[Pixal3D-ComfyUI 安装说明](https://github.com/Saganaki22/Pixal3D-ComfyUI)。

### 文件完整性

文件名：

```text
NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl
```

SHA256：

```text
0987547DE60F1B1E7D8C2C7C15FBEAE1FE26B128F5FECCB240CE228148A871F7
```

### 重要限制

- 这是精确环境二进制，不是通用 Windows 轮子。
- 不适用于 Python 3.12、PyTorch 2.8/2.9、CUDA 12.8、Linux 或其他计算能力。
- 如果出现 `no kernel image is available for execution on the device`，通常表示
  轮子包含的 GPU 架构与当前显卡不匹配。
- 这是非官方社区构建，并非 SHI-Labs、TencentARC、Pixal3D 或
  Pixal3D-ComfyUI 维护者发布的官方二进制。

### 构建信息

- 源码：NATTEN 上游标签 `v0.21.6`
- CUDA 架构：`compute_120,sm_120`
- 构建 Python：3.13.12
- 构建 PyTorch：2.10.0+cu130
- CUDA 编译器：NVIDIA CUDA 13.0
- 主机编译器：MSVC 19.44
- 上游 License 和 Notice 文件已经包含在轮子内部。

## Search keywords / 搜索关键词

NATTEN Windows wheel, NATTEN 0.21.6, Python 3.13 wheel, PyTorch 2.10,
CUDA 13.0, cu130, Blackwell, sm120, sm_120, RTX 5090, ComfyUI,
Pixal3D, Pixal3D-ComfyUI, libnatten Windows.
