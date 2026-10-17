# CUDA Setup and Troubleshooting

CUDA is Pianoscribe's NVIDIA-specific GPU path. Pianoscribe uses a managed CUDA ONNX Runtime pack, but compatible NVIDIA drivers, CUDA runtime libraries, and cuDNN must also be loadable.

## Current requirements

For the current managed CUDA pack:

| Component | Current expectation |
|---|---|
| ONNX Runtime | 1.27.0 CUDA build |
| CUDA | Major version reported for the selected runtime build |
| cuDNN | Major version required by that runtime build |
| Required DLL groups | Matching CUDA runtime, cuBLAS, and cuDNN libraries |

Use the CUDA and cuDNN versions reported by Pianoscribe for the selected runtime. The application reads the pack/build metadata instead of assuming that every ONNX Runtime build uses the same CUDA major. When build metadata does not specify otherwise, ONNX Runtime 1.27.0 defaults to CUDA 13.x and cuDNN 9.x. A pack built for CUDA 12 needs matching CUDA 12 libraries.

These requirements can change with the runtime pack.

## What Pianoscribe validates

Pianoscribe checks the pack metadata, Python ABI, package layout, provider DLLs, and whether ONNX Runtime actually lists `CUDAExecutionProvider`. A helper process then attempts provider/model session validation. A folder full of CUDA DLLs is not by itself proof that inference can run.

The application discovers CUDA paths from environment variables and standard NVIDIA Toolkit directories. It also discovers cuDNN under the standard NVIDIA location and Pianoscribe's per-user dependency directory. Pianoscribe can download the configured cuDNN archive, verify its size and SHA-256, extract it safely, and add its bin directory to the current process path.

## Troubleshooting

| Symptom | Likely cause | Verification / remedy |
|---|---|---|
| CUDA pack is offered repeatedly | Installed pack failed structural or provider validation | Retry only after checking the exact error; a failed staging pack is not activated |
| Required DLL is missing | CUDA Toolkit or cuDNN major does not match the pack | Compare the reported DLL name with the current requirements above |
| Provider is not exposed | Wrong or incomplete ONNX Runtime build | Re-downloading helps only if the published pack itself is correct |
| Provider load failed | Driver/library compatibility or DLL search path | Update the NVIDIA driver; verify CUDA/cuDNN are the required majors |
| Session creation failed | Provider loads but cannot run the model | Reduce variables, restart Pianoscribe, and capture the exact validation reason |
| A conversion fails and Pianoscribe returns to CPU | Recognized GPU failure | The failed file is not necessarily rerun; start it again in CPU mode |
