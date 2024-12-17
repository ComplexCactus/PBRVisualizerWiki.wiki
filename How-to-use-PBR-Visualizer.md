### Introduction
The purpose of this plugin is to simplify debugging materials in your Unreal Engine viewport.
These are accessible through an Editor Utility Widget, containing a button for each viewport. They can also be added to your engine's buffer visualizations fairly easily, and hot-keyed from there!

For PBR Base Color Values, here's the range the tool is currently adhering to.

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
This Debug view will read out the **color value** of the pixel in the center of your screen (in the middle of the crosshair) in both **sRGB** and **linear** space to make it easy to understand. 
This is useful to get a quick sense of whether or not your materials color values are within a reasonable range, and whether it's the actual color you'd expect it to be. 
<img width="1720" alt="{33F3A545-508E-47B2-A432-317D0F6925FA}" src="https://github.com/user-attachments/assets/2ac29e51-c191-4321-9165-cfd3ecb7dbb9" />
The debug view can be accessed through this button:

![BaseColorDebugButton](https://github.com/user-attachments/assets/c87517f0-8442-41b5-934e-84e9e8d8b5d9)

### PBR Compliance Debug
This Debug view uses a Red-Blue-Green color gradient and patterns to show whether pixels in your screen are PBR compliant (Red for broken values, Green for good bright values, and blue in-between). 
<img width="1720" alt="{4574F348-F551-437B-A847-5CA9849E422D}" src="https://github.com/user-attachments/assets/4d022160-946d-40e1-9bd8-c72206efa1f4" />

This Debug view will also read out the color value of whichever pixels your crosshair in the center of your screen is looking at. 

It also reads out the Metallic value to make it easier to understand why a color value might be outside of the PBR range (and, when pointing at a metallic surface, you'll find that the bar at the bottom also changes to reflect the Conductor PBR values rather than Dielectric).

The debug view can be accessed through this button:

![PBRDebugButton](https://github.com/user-attachments/assets/7eb11723-81cc-4297-b055-c6f998c035a1)

### Material Debug Views
This debug view includes a set of scaled down viewport panels displaying Base Color Roughness, Metallic, Specular, Normal, AO and PBR Visualization Debug all at the same time values, with sliders reflecting values of your center pixel (where your crosshair is pointing). This can be useful to quickly spot any potential issues in materials in a scene.
<img width="1720" alt="{9363F1A0-0A22-4182-BA13-41A8B3339EBD}" src="https://github.com/user-attachments/assets/583b7d6c-7926-4841-ad59-823c6e720281" />

The debug view can be accessed through this button:

![MaterialDebugButton](https://github.com/user-attachments/assets/268eacb9-e30c-4d73-aabd-92cb0872dadf)

### Cancel Button
To get out of the buffer visualizations through the widget, simply click the big "Cancel" button.

![CancelButton](https://github.com/user-attachments/assets/63fd5cb7-72c8-4f01-a37a-9773ce778182)



