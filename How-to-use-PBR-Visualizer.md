### Introduction
The purpose of this plugin is to simplify debugging materials in your Unreal Engine viewport.
These are accessible through an Editor Utility Widget, containing a button for each viewport. They can also be added to your engine's buffer visualizations fairly easily, and hot-keyed from there!
For PBR Base Color Values, here's the range the tool is currently adhering to.

To simplify debugging materials 
| Dielectric Materials (Non-Metallic) | sRGB Value (0-255) | Linear Value (0-1) |
| ------------- | ------------- | ------------- |
| Minimum | 31 | 0.12 |
| Ideal Minimum | 50  | 0.19 |
| Maximum | 242  | 0.95 |

| Conductor Materials (Metallic)  | sRGB Value (0-255) | Linear Value (0-1) |
| ------------- | ------------- | ------------- |
| Minimum | 156 | 0.61 |
| Ideal Minimum | 180  | 0.70 |
| Maximum | 255  | 1.0 |

### Base Color Debug
This Debug view will read out the **color value** of the pixel in the center of your screen (in the middle of the crosshair) in both **sRGB** and **linear **space to make it easy to understand. 
This is useful to get a quick sense of whether or not your materials color values are within a reasonable range, and whether it's the actual color you'd expect it to be. 

The debug view can be accessed through this button:

### PBR Visualization Debug
This Debug view uses a color gradient from Red-Blue-Green and patterns to show whether pixels in your screen are PBR compliant (Red for broken values, Green for good bright values, and blue in-between). 

This Debug view will also read out the color value of whichever pixels your crosshair in the center of your screen is looking at. 

It also reads out the Metallic value to make it easier to understand why a color value might be outside of the PBR range (and, when pointing at a metallic surface, you'll find that the bar at the bottom also changes to reflect the Conductor PBR values rather than Dielectric).

The debug view can be accessed through this button:
