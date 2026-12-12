# 07_ACCEPTANCE_AND_VISUAL_QA.md — Screenshot & Testing Standards

Before marking any `PART_XX` complete, verify all 5 gates in a live browser window (`1280x720` and `844x390` mobile emulation):

1. **Visual Framing Gate:** Does the camera maintain the behind-and-above third-person angle with the red-and-blue spider and glowing amber egg sac clearly legible against the desaturated grey lab?
2. **Ink & Toon Gate:** Are crisp black outlines visible on the spider, beaker, clamp, and microscope without z-fighting or flickering?
3. **Physics & Swing Gate:** Does holding `Swing` attach a visible white silk line to the targeted diamond anchor, swing smoothly at `60 FPS`, and launch the spider forward when released at the peak?
4. **Burden & Tension Gate:** Does draining silk dim the egg sac glow, and does taking a hit detach the egg sac with a working countdown timer?
5. **Zero-Error Gate:** Console shows `0` runtime errors, `0` `NaN` transform warnings, and memory stays flat across 3 consecutive checkpoint reloads.
