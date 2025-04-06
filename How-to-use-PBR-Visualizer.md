> #### Table of Contents  
  * [Introduction](#introduction)
  * [Tool PBR Values](#tool-pbr-values)
  * [Base Color Debug](#base-color-debug)
  * [PBR Compliance Debug](#pbr-compliance-debug)
  * [Material Debug Views](#material-debug-views)
  * [Cancel Button](#cancel-button)
  * [Optional - Add the views as Buffer Visualizations & Add Hotkeys](#optional---add-the-views-as-buffer-visualizations---add-hotkeys)

***
  * [New in 1.1 - Customization!](#new-in-11---customization)
  * [New in 1.1 - Color Blindness Visualizations!](#new-in-11---color-blindness-visualizations)

### Introduction
The purpose of this plugin is to simplify debugging materials in your Unreal Engine viewport.
These are accessible through an Editor Utility Widget, containing a button for each viewport. They can also be added to your engine's buffer visualizations if desired, and hot-keyed through there!

Product Link: [FAB](https://www.fab.com/listings/2f1fdba3-3c45-4cad-9008-fb1ee9f65e99)

Video Documentation: [Youtube Video](https://youtu.be/7k1i12C3d5c)


Once installed, make sure to enable it in your plugins window in Unreal Engine:

<img width="386" alt="{225E353D-856C-4302-B58F-781D4E2F82AE}" src="https://github.com/user-attachments/assets/a34ae715-1db7-4e4c-83ce-0ae4e0d1e6e0" />

Find the plugin in your content browser, right click EUW_PBRVisualizer, and click "Run Editor Utility Widget", and scale/position the widget wherever you like:

<img width="689" alt="image" src="https://github.com/user-attachments/assets/530c966b-dd8a-4792-a850-402f6b506d55" />


***

### Tool PBR Values
For PBR Base Color Values, here's the range the tool is currently adhering to.

| Dielectric Materials (Non-Metallic) | sRGB Value (0-255) | Linear Value (0-1) |
| ------------- | ------------- | ------------- |
| Minimum | 31 | 0.012 |
| Ideal Minimum | 50  | 0.032 |
| Maximum | 242  | 0.95 |

| Conductor Materials (Metallic)  | sRGB Value (0-255) | Linear Value (0-1) |
| ------------- | ------------- | ------------- |
| Minimum | 156 | 0.61 |
| Ideal Minimum | 180  | 0.70 |
| Maximum | 255  | 1.0 |

***

### Base Color Debug
This Debug view will read out the **color value** of the pixel in the center of your screen (in the middle of the crosshair) in both **sRGB** and **linear** space to make it easy to understand. 
This is useful to get a quick sense of whether or not your materials color values are within a reasonable range, and whether it's the actual color you'd expect it to be. 
<img width="1720" alt="{33F3A545-508E-47B2-A432-317D0F6925FA}" src="https://github.com/user-attachments/assets/2ac29e51-c191-4321-9165-cfd3ecb7dbb9" />
_NOTE: Due to AA/TSR methods, this view may be jittery and results in numbers fluctuating a lot on the bottom left readout. To Prevent this, you can disable realtime by either clicking CTRL + R, or clicking in the top left of your viewport > Viewport Options > Realtime._

The debug view can be accessed through this button:

![BaseColorDebugButton](https://github.com/user-attachments/assets/c87517f0-8442-41b5-934e-84e9e8d8b5d9)

***

### PBR Compliance Debug
This Debug view uses a Red-Blue-Green color gradient and patterns to show whether pixels in your screen are PBR compliant (Red for broken values, Green for good bright values, and blue in-between). 
<img width="1720" alt="{4574F348-F551-437B-A847-5CA9849E422D}" src="https://github.com/user-attachments/assets/4d022160-946d-40e1-9bd8-c72206efa1f4" />
_NOTE: Due to AA/TSR methods, this view may be jittery and results in numbers fluctuating a lot on the bottom left readout. To Prevent this, you can disable realtime by either clicking CTRL + R, or clicking in the top left of your viewport > Viewport Options > Realtime._

This Debug view will also read out the color value of whichever pixels your crosshair in the center of your screen is looking at. 

It also reads out the Metallic value to make it easier to understand why a color value might be outside of the PBR range (and, when pointing at a metallic surface, you'll find that the bar at the bottom also changes to reflect the Conductor PBR values rather than Dielectric).

The debug view can be accessed through this button:

![PBRDebugButton](https://github.com/user-attachments/assets/7eb11723-81cc-4297-b055-c6f998c035a1)
***

### Material Debug Views
This debug view includes a set of scaled down viewport panels displaying Base Color Roughness, Metallic, Specular, Normal, AO and PBR Visualization Debug all at the same time values, with sliders reflecting values of your center pixel (where your crosshair is pointing). This can be useful to quickly spot any potential issues in materials in a scene.
<img width="1720" alt="{9363F1A0-0A22-4182-BA13-41A8B3339EBD}" src="https://github.com/user-attachments/assets/583b7d6c-7926-4841-ad59-823c6e720281" />
_NOTE: Due to AA/TSR methods, this view may be jittery and results in numbers fluctuating a lot on the bottom left readout. To Prevent this, you can disable realtime by either clicking CTRL + R, or clicking in the top left of your viewport > Viewport Options > Realtime._

The debug view can be accessed through this button:

![MaterialDebugButton](https://github.com/user-attachments/assets/268eacb9-e30c-4d73-aabd-92cb0872dadf)

***

### Cancel Button
To get out of the buffer visualizations through the widget, simply click the big "Cancel" button.

![CancelButton](https://github.com/user-attachments/assets/63fd5cb7-72c8-4f01-a37a-9773ce778182)

***

## Optional - Add the views as Buffer Visualizations & Add Hotkeys
To make these show up in your engines Buffer Visualizations, you'll have to add them to your project's DefaultEngine.ini or your BaseEngine.ini. The path for your project would look like this: ProjectName/Config/DefaultEngine.ini. Or for your BaseEngine.ini it'd be your Unreal Engine installation path: UE_Version/Engine/Config/BaseEngine.ini. Simply open this in your text editor of choice (something like Notepad++ works perfectly for this).

Under Engine.BufferVisualizationMaterials, paste the following paths:

| Engine.BufferVisualizationMaterials to paste |
| ------------- |
| BaseColorDebug=(Material="/PBRVisualizer/MaterialLibrary/Materials/PPM_BaseColorDebug_01a.PPM_BaseColorDebug_01a", Name=LOCTEXT("BaseColorDebug", "Base Color Debug")
PBRComplianceDebug=(Material="/PBRVisualizer/MaterialLibrary/Materials/PPM_PBRValidation_01a.PPM_PBRValidation_01a", Name=LOCTEXT("PBRComplianceDebug", "PBR Compliance Debug")
PBRMaterialDebug=(Material="/PBRVisualizer/MaterialLibrary/Materials/PPM_MaterialDebugViews_01a.PPM_MaterialDebugViews_01a", Name=LOCTEXT("PBRMaterialDebug", "PBR Material Debug") |

This would be the result:

<img width="850" alt="{488169AA-1282-435C-8574-15C2CB086532}" src="https://github.com/user-attachments/assets/0dbeaae3-13bb-4534-bfc7-c48fb37dfa73" />

And, this makes them available in Unreal Engine, and makes it possible to assign hotkeys!
<img width="669" alt="image" src="https://github.com/user-attachments/assets/9ac2101d-128b-419f-bb02-54da0e4b2da6" />

To assign hotkeys:
1. Go to Editor Preferences > General > Keyboard Shortcuts
2. Find the debug view you want to add (search functionality)
3. Assign the hotkey you'd like.
4. Make sure nothing else is using the same hotkey.
<img width="1057" alt="image" src="https://github.com/user-attachments/assets/7944591c-d869-45fa-a890-4ab46bc2b40a" />

***

### New in 1.1 - Customization!

 
To customize the values of your PBR debug visualization, simply open MPC_PBRVisualizer_01a, and tweak the values to your liking.
_PBRVisualizer/MaterialLibrary/ParameterCollection/MPC_PBRVisualizer_01a_

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a61f55b6-4547-40c8-a131-fe0253c4bd7a" />


### New in 1.1 - Color Blindness Visualizations!

To help give an idea of what your game/art may look like for others, you can now use a new dropdown menu added as a separate Editor Utility Widget to the tool (right-click, Run Editor Utility Widget):

_PBRVisualizer/EUW_ColorBlindness_

<img width="800" alt="image" src="https://github.com/user-attachments/assets/41b30cff-6219-45e3-b309-da5fa57b4beb" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/ad1d2f23-f5c4-4a8e-97a6-ddd06ddf03f2" />



