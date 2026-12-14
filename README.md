# onnxruntime-s100p

ONNX Runtime 1.22.0（C/C++ API 22）预编译库，aarch64，CPU 执行，用于地瓜 RDK S100P 上的 kb_ai 视觉调度服务（仪表 OCR 等走 CPU ONNX Runtime 的任务）。

```text
include/   ONNX Runtime C/C++ 头文件
lib/       libonnxruntime.so、libonnxruntime.so.1（同一文件）
```

SHA256（`lib/libonnxruntime.so.1`）：`0afd69a0ae38c5099fd0e8604dda398ac43dee67cd9c6394b5142b19e82528de`

## 使用

kb_ai 在 S100P 上编译时强制要求该库（`-DCV_SCHEDULER_REQUIRE_ONNXRUNTIME=ON`，`ONNXRUNTIME_ROOT=kb_ai/third_party/onnxruntime-s100p`）。克隆到 kb_ws 工作区对应位置即可：

```bash
cd ~/kb_ws/kb_ai
git clone https://github.com/Guosheng-Ye/onnxruntime-s100p.git third_party/onnxruntime-s100p
```

- 开发机上放好后，`kb sync` / `kb deploy -t <s100p板>` 会把它同步到板上；release 包会带上 `libonnxruntime.so`，装到 `/opt/kb_robotics/install/kb_ai/lib/`。
- 直接在板上编译时，在板上的 `~/kb_ws/kb_ai/third_party/` 下执行同样的克隆。
- 该目录已在 kb_ws 的 `.gitignore` 中，不会被 kb_ws 仓库跟踪。

## 许可证

ONNX Runtime 由 Microsoft 以 MIT 许可证发布，见 [LICENSE](LICENSE)。
