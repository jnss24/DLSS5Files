# DLSS5Files

## openNR_310.9.16/nvngx_dlssnr.dll
- What: NVIDIA DLSS 5 (DLSS-NR) runtime 310.9.16.0 rebuilt with openNR (https://github.com/clshortfuse/openNR, MIT), profile
  `compat-fp16-310.9.16`, so model B (preset 2) can run on RTX 20 / 30 / 40 cards (SM75 / SM86 / SM89). On RTX 50 it runs NVIDIA's
  original code.
- SHA-256: `CDFA6C1EC784867182164C7836F324F087B5C9F374D0C9FE46F54999FEABF3ED` (openNR's reference hash), 276,162,560 bytes.
- Input: NVIDIA's 310.9.16.0 `nvngx_dlssnr.dll`, SHA-256 `2BC19BC09A7B89DD44F73E2AC0108FCC586E2154BDD0830F242F4F040E28789F`.
- Built on RTX 5080 PC (VS 2022 Build Tools, NVIDIA CUDA 13.4.92 redist tools).


