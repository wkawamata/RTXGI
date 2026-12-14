# RtPbrSurvey comparison

This software contains source code provided by NVIDIA Corporation.

Build the Pathtracer sample and choose **BistroNight** from the **Scene** menu.
The same scene is available with `Pathtracer.exe -scene BistroNight`. It reuses
NVIDIA Bistro geometry, textures, emissive materials and the daytime camera.
Its sky intensity is 0.04 and direct sunlight is disabled. The directly visible sky uses a 0.00625 radiance multiplier. This is an RTXGI
night preset for comparison. The illumination and exposure units are native to RTXGI.

The comparison branch also contains the Bistro ray-count experiments.
Fetch NVIDIA updates through `upstream`. The writable remote is
`https://github.com/wkawamata/RTXGI.git`, and the push destination is
`refs/heads/RtPbrSurvey_comparison`.

Install the checkout-local guard with
`git config --local core.hooksPath .githooks`. Disable pushes through the
upstream remote with
`git remote set-url --push upstream https://push-disabled.invalid/NVIDIA-RTX/RTXGI.git`.
