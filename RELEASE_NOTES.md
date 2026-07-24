# NATTEN 0.21.6 · Windows x64 · Python 3.13 · PyTorch 2.10 · CUDA 13.0 · Blackwell sm_120

## English

Unofficial community wheel containing CUDA `libnatten`, built from upstream
NATTEN `v0.21.6`.

Exact target:

- Windows x86-64
- CPython 3.13 (`cp313`)
- PyTorch 2.10.0+cu130
- CUDA 13.0
- NVIDIA Blackwell `sm_120`

Validated on an NVIDIA GeForce RTX 5090 Laptop GPU with FP32, FP16, and BF16
forward/backward tests.

This wheel can enable strict NATTEN-backed NAF in
[Pixal3D-ComfyUI](https://github.com/Saganaki22/Pixal3D-ComfyUI).
It does not include the other Pixal3D CUDA dependencies.

Install with the Python used by ComfyUI:

```powershell
python -m pip install --no-deps "NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl"
```

SHA256:

```text
0987547DE60F1B1E7D8C2C7C15FBEAE1FE26B128F5FECCB240CE228148A871F7
```

## 中文

这是基于 NATTEN 上游 `v0.21.6` 构建的非官方 Windows 社区轮子，包含
CUDA `libnatten`。

精确适用环境：

- Windows x86-64
- CPython 3.13（`cp313`）
- PyTorch 2.10.0+cu130
- CUDA 13.0
- NVIDIA Blackwell `sm_120`

已在 NVIDIA GeForce RTX 5090 Laptop GPU 上完成 FP32、FP16、BF16
前向和反向测试。

本轮子可用于
[Pixal3D-ComfyUI](https://github.com/Saganaki22/Pixal3D-ComfyUI)
的严格 NATTEN/NAF 模式，但不包含 Pixal3D 的其他 CUDA 依赖。

请使用 ComfyUI 实际使用的 Python 安装：

```powershell
python -m pip install --no-deps "NATTEN-0.21.6+torch2100cu130-cp313-cp313-win_amd64.whl"
```
