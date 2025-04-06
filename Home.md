
![PBRVisualizerThumbnail](https://github.com/user-attachments/assets/86d84735-6a69-4277-8d54-b862f14ba8a8)

# "PBR Visualizer - a Material Debugging & Visualization Toolset"

Version 1.1.0
 * New in 1.1.0 - Customization!
 * New in 1.1.0 - Color Blindness Visualizations!

**Empower your Unreal Art workflows with real-time PBR compliance checks and intuitive visual material diagnostics.**

Product Link: [FAB](https://www.fab.com/listings/2f1fdba3-3c45-4cad-9008-fb1ee9f65e99)

Video Documentation: [Youtube Video](https://youtu.be/7k1i12C3d5c)

With just a click, you can access custom debug views and overlays directly in your Unreal Engine viewport. PBR Visualizer makes it straightforward to pinpoint the root cause of material discrepancies, highlight out-of-range values, and confirm that your surfaces are conforming to expected material values. These features come packaged in an intuitive Editor Utility Widget. 
You could also add the tool’s visualizations to your existing Buffer Visualization options for seamless toggling during lookdev and production,  unlocking the ability to assign hotkeys. (a few extra steps are needed for this, as the project's DefaultEngine.ini or your engine's BaseEngine.ini would need to be updated to include these, covered in the documentation)

Whether you’re a professional environment artist, lighting artist, technical artist, or a solo developer striving for polished visuals, PBR Visualizer is your one-stop solution for PBR material compliance checking and quick visual diagnostics.

## Key Features
1. Real-Time PBR Compliance Check:
   * Instantly visualize whether Base Color values fall within correct PBR ranges for both dielectric and metallic materials.
   * Color-coded overlays (Red with X patterns for out-of-range, Green with Circles pattern for well within range, Blue for acceptable & the transition) provide immediate visual feedback.

2. Detailed Pixel-Level Readouts:
   * Crosshair-based pixel sampling allows you to inspect exact sRGB and Linear values at the center of your screen.
   * Quickly determine if a pixel’s color is precisely what you expect, and confirm whether it adheres to PBR guidelines.

3. Material Property Debug Views:
   * Access an in-editor grid of viewport panels displaying Base Color Roughness, Metallic, Specular, Normal, AO and PBR Visualization Debug views with sliders displaying center-pixel values.
   * Compare and contrast material attributes side-by-side to diagnose potential issues or imperfections.

4. Editor Utility Widget Integration:
   * Control all debug modes from a dedicated Editor Utility Widget.

5. Rapid Troubleshooting & Diagnosis:
   * Ideal for debugging unexpected shading, ensuring materials appear consistent across different lighting conditions and scenes.
   * Identify subtle mistakes in textures, Base Color settings, or metallic workflows, reducing iteration times and guesswork.

## Documentation

* [How to use PBR Visualizer](https://github.com/ComplexCactus/PBRVisualizerWiki/wiki/How-to-use-PBR-Visualizer)
