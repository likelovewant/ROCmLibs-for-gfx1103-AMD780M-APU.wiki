Due to the limitations of officially supported graphics cards for ROCm, many AMD graphics cards are also constrained and can only utilize the OpenCL version. We can leverage some methods to support adding graphics cards to LM Studio by compiling Rocm ourselves. This guide is specifically for Windows users, while Linux users should not encounter such issues.

## First, download and install

 the ROCm version of [LM Studio](http://lmstudio.ai/rocm).

For version later than v0.2.24 , Download the common version first https://lmstudio.ai/

then install the ROCms extension pack as guide [here](https://github.com/lmstudio-ai/configs/blob/main/Extension-Pack-Instructions.md)

## Edit 
`C:\Users\Username\AppData\Local\LM-Studio\app-0.2.24\resources\app\.webpack\main\build\Release\llama_rocm\backend-manifest.json`
Add your graphics card model, such as `gfx1103`.

For version later than v0.2.25

The location would be in `C:\Users\Username\.cache\lm-studio\extensions\backends\win-llama-rocm-lm\backend-manifest.json`

## Replace 
the `llama.dll` in the same folder (you can get it from` C:\Users\Username\AppData\Local\Programs\Ollama\ollama_runners\rocm_v5.7` ( if you have supported ollama files0, otherwise download it from [here](https://github.com/likelovewant/ollama-for-amd/releases) as `ollama-windows-amd64.zip`, try get earlier released version , test on v0.1.40 or ealier, For `LM stuidio  v0.2.25` and later , use `llama.dll` in ollama version later than v0.1.46, note the ollama version later than v0.2 may not fully support due to the overupdate in llama.cpp. while the LM stuido update very slowly, had to move both llama.dll and ggml.dll in to LM Studio extensions, based on test , are able to load model but oup geberish like GGGGGGGG if ask anything like hello ,ie v).

## Then
 replace your graphics card's `rocblas.dll` and `rocblas/library in C:\Users\Username\AppData\LM-Studio\app-0.2.24\resources\app\.webpack\main\build\Release\llama_rocm\bin` (if not available, you can obtain them from this repo or build your rocblas.dll by the method on this wiki).

For version later than v0.2.25

The location would be in `C:\Users\Username\.cache\lm-studio\extensions\backends\vendor\win-llama-rocm-vendor`

## (Optional)`
 For `C:\Users\Username\AppData\LM-Studio\app-0.2.24\resources\app\.webpack\main\build\Release\llama_cpu`, you can replace the `llama.dll` (you can get it from `C:\Users\Username\AppData\Local\Programs\Ollama\ollama_runners\cpu_avx2` or download it) or use `C:\Users\Username\AppData\Local\Programs\Ollama\ollama_runners\cpu_avx` (some CPUs belong to the AVX series, please search accordingly).
Since LM Studio does not support AVX CPUs, you can test by replacing the files yourself.

## To test 
if ROCm can be used, right-click to switch to ROCm and load the model. If the model loads successfully, it indicates that the setup is working (remember to close the program completely and restart the app).

Note:(edit this only for version before v0.2.24, later version is not necessary)
If it doesn't work, please edit the file located at `C:\Users\Username\AppData\Local\LM-Studio\packages.`

Open the `LM-Studio-0.2.24-full.nupkg` file with` VS Code`( or unzip it ,and zip it back when done ), search for `gfx1100`, and replace it with your graphics card model, such as `gfx1103`.


Currently available models include: `gfx803; gfx900; gfx902; gfx940; gfx941; gfx942; gfx90c; gfx906; gfx1010; gfx1011; gfx1012; gfx1030; gfx1031; gfx1032; gfx1033; gfx1034; gfx1035; gfx1036; gfx1100; gfx1101; gfx1102; gfx1103` (Note: `gfx803` is known to be unusable, but you can try it yourself).

Based on current testing, the response speed is much slower than Ollama, but it can load smoothly from the graphics card without excessive CPU consumption. This is for entertainment and experience purposes only.

