# WebGL

WebGL is a technology that your browser provides to websites to render graphics using your GPU (or your CPU's integrated GPU).

Scratch, TurboWarp, and NitroBolt use WebGL to render the stage, sprites, and effects such as whirl. The GPU also speeds up rendering pen lines and stamps. Your project's scripts still run on one CPU core.

## WebGL errors

Many issues can trigger a "WebGL is not supported" or "GPU error" screen. NitroBolt cannot see the underlying cause.

Here are some common causes for WebGL issues, and how to fix them.

### Browser settings

As a baseline, check that WebGL is enabled in your browser's settings. This option is typically called "graphics acceleration" or "hardware acceleration". It should be enabled.

In Google Chrome, Microsoft Edge, and similar browsers:

* Click the 3-dots icon in the top right corner of your browser.
* Click "Settings" at the bottom.
* Go to the system section.
* Set "Use graphics acceleration" when available to be on.

In Firefox:

* Click the 3-dots icon in the top right corner of your browser.
* Click "Settings" at the bottom.
* Go to the "Tabs and browsing" section, then set "Use recommended performance settings" to be on.

In Safari: Hardware acceleration is already always on and can not be turned off.

### Large projects

Large Scratch projects can use a lot of graphics memory (VRAM) as they run. If your computer runs out of VRAM or experiences any other kind of graphics fault - such as a frame taking too long to render - your computer resets all graphics contexts in an attempt to recover. This can cause you to experience a GPU error after you had already started the project with WebGL enabled.

The fix for this usually involves modifying the project to have fewer costumes, or to have smaller costumes.

### Repeated errors

If you experience multiple WebGL errors in a row, browsers may refuse to provide further WebGL contexts to impacted websites. This is a defense mechanism against websites that might try to get your computer stuck in a permanent GPU crash loop.

Restart your computer to clear temporary browser restrictions that may prevent NitroBolt from getting a WebGL context.

### Hardware and driver limitations

If you have checked your browser settings and restarted your computer and continue to see WebGL not supported errors, it may mean that something is wrong with your computer's software or hardware. TurboWarp is not able to tell on its own.

* Try another browser. Switching from Chrome to Firefox or the other way may help get around any blocklists or compatibility issues.
* Try updating your browser. Major browsers have blocklists for hardware with known compatibility issues. It's possible that a future update has added support for your hardware. There are debug flags you can provide to override such blocklists, but we do not recommend doing this.
* Try updating your operating system and graphics drivers from the manufacturer's website. Your computer might have an old driver that is missing required features. On Windows in particular, the default drivers shipped from Windows Update are often very old.

## WebGPU

WebGPU is a newer browser graphics API. NitroBolt uses WebGL for its stage renderer.
