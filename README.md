<img style="width: 50%; height: auto;" alt="Example" src="https://github.com/user-attachments/assets/c0e5c3f1-8ebe-4869-8a35-af9c9face820" />

# PoE Motion Sickness Reshade preset

### Why does it look like that?
A big driver of Visually Induced Motion Sickness (VIMS) is the intersection of camera distance/camera pitch and how it affects the grounding of the player character. Visual environments that make it harder to maintain a stable sense of spatial balance or orientation are strongly associated with motion sickness `(Stoffregen & Smart, 1998)`. This gets amplified by games where the ground plane is angled and the horizon isn't visible. I try to explain it as toys placed on a table that's leaning against a wall. If the toys are tilted to the extent they should be falling off the surface it creates a visual inconsistency. This is a common problem in the genre currently (PoE, Last Epoch, Diablo 4) which is fully sidestepped by games with a more relaxed camera pitch (Titan Quest 2, Diablo III) and more distant camera.

I've included a BFA-worthy piece to better explain what this means.
<img width="1481" height="362" alt="image" src="https://github.com/user-attachments/assets/c62583d3-e5a4-4912-89c5-2151248d81e3" />

## Shaders included:
```(Monocular_Cues (Depth_Cues.fx) - BlueSkyKnight  
Flashlight (Flashlight.fx)- luluco250  
Virtual Reality (VR.fx) - Fu-Bama  
UIMask_Bottom/Top (UIMask.fx)  
Overlay (Overlay.fx)  
UIMask_Top (UImask.fx)
```

## How to install:
Install Reshade first then dump the contents of the zip in your PoE game folder. The default overlay hotkey for Reshade is the 'home' key. Once the menu is open click the right arrow next to the preset selector or path to this preset.

Recommended shader order: [*] Required placement

>UIMask_Top *  
Monocular_Cues  
Flashlight  
DELC_Sharpen  
Bulge/Pinch  
Virtual Reality  
UIMask_Bottom *  
Overlay  

## Things to know / troubleshooting: 

- Why is my border not aligned?   
In the option for the overlay you can mess with the scale settings. My monitor is 1080p and lines up perfectly with scale set to 1.5

- Can I turn off or change the border?  
You can but there's going to be a lot of empty black space. If you want to help even up the space you can set the game to windowed mode, make your desktop background pure black, then use Windowed Borderless Gaming to move the window up by -30 or so on the Y axis. If you want to make a new border, 'overlay.fx' shader looks for "Layer.png" in reshade's textures folder. You can edit that or specify a different file.

- Why is my mouse cursor misaligned at the edges of the screen?  
The lens distortion messes with the whole screen. (e.g that's why the border exists) I recommend you make a macro which hits the key you set to disable reshade (home by default), waits 50ms or so, then hits your keys to open inventory as well as the character sheet. Having everything open at once like the Torchlight games gets rid of this issue entirely.

- Can I get rid of that weird shimmering by the health and mana globes?  
Clicking off the 'UIMask' shaders will remove the edge shimmer and show the ui how it would otherwise. 

- Why the sharpening and flashlight shaders?  
The spotlight and sharpening are for visual clarity. PoE has a soft image quality with high-detail textures which can be a big driver of eye strain and by extension migraines.

>References
Stoffregen, T. A., & Smart, L. J., Jr. (1998). Postural instability precedes motion sickness. Brain Research Bulletin, 47(5), 437–448. https://doi.org/10.1016/s0361-9230(98)00102-6
Cited by: 575
