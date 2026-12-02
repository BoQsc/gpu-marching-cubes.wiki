Welcome to the gpu-marching-cubes wiki!


### Performance settings

Enabling occlusion_culling   
`rendering/occlusion_culling/use_occlusion_culling`


and Enabling  Jolt Physics   
`physics/3d/physics_engine`

Will increase overall performance of terrain editing.

### Far away terrain graininess
Poorer performance but resolves the far away terrain graininess.  
`rendering/anti_aliasing/quality/use_taa`

Higher performance  
Enable Mipmap for each terrain texture. The far away terrain becomes smooth  

<img width="372" height="1039" alt="image" src="https://github.com/user-attachments/assets/4fcf9dcb-7c22-4654-aa13-21a2acfdfa80" />

### FPS Capping
`application/run/max_fps`  
FPS capping does not benefit the gameplay performance.   
It's better to keep it disabled, unless you want doing other things on your computer while playing the game.   

<img width="852" height="458" alt="image" src="https://github.com/user-attachments/assets/52e454c5-4481-4978-b3c1-a4ee39e88e7a" />

### Low processor mode  
`application/run/low_processor_mode`   
This option is not about CPU, this is about general game processing.  
It actually might be helpful, it is delaying actions in the game to fit optimal performance.  
(Tested by terrain modification, actions got delayed and FPS was also in general lower)


## Exporting

When exporting remember to enable binary_format/embed_pck to make all assets available.    
<img width="650" height="65" alt="image" src="https://github.com/user-attachments/assets/20592a19-1567-4790-983f-837ff63e474a" />

### High GPU Usage on a 2017 Laptop
To reduce GPU usage from 90% GPU usage to 30% GPU usage enable these settings.  
<img width="981" height="68" alt="image" src="https://github.com/user-attachments/assets/e00ee248-706c-448f-9aeb-dcc6ffc0b4c9" />

### Godot Editor High CPU AND GPU Usage
https://www.reddit.com/r/godot/comments/1ph87ek/comment/nswz7x4/
<img width="920" height="670" alt="image" src="https://github.com/user-attachments/assets/038e94e6-d282-4263-a8cf-da4bf33cf9e6" />

<img width="995" height="791" alt="image" src="https://github.com/user-attachments/assets/d83f0925-b383-4e81-a8c2-1e84e1f69b1f" />

### Godot Assets Library | Allow Godot Project Run without Reimport
To allow immediately running the project without reimport: .godot folder was added as part of the project.  

<img width="370" height="157" alt="image" src="https://github.com/user-attachments/assets/e9c951f3-3367-4236-a073-d3f7194a0891" />

<img width="342" height="145" alt="image" src="https://github.com/user-attachments/assets/ef2f880b-02ae-4456-b49b-6ad0670d4cb9" />

Release with precompiled shaders to allow immediate play without reimport:   
[.github/workflows/release-asset.yml](https://github.com/BoQsc/gpu-marching-cubes/blob/37-shovel-sharp-placement-of-terrain/.github/workflows/release-asset.yml)  
https://github.com/BoQsc/gpu-marching-cubes/releases/tag/latest

### Gameplay 3D camera settings  
https://www.youtube.com/watch?v=sYpSiYOniIk


### Additional reads
 https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/

## Ragdolls
> https://github.com/BoQsc/godot-demo-projects/branches/yours


Requirements: Jolt Physics Engine (`physics/3d/physics_engine`) for more standard stable predictable interactions.  
Requirements: Increment of `physics/common/physics_ticks_per_second` above 60 for more accurate collisions.  
 
https://www.youtube.com/watch?v=zyaNpMaSaqA  
https://quaternius.com/packs/universalanimationlibrary.html  
https://quaternius.com/packs/universalbasecharacters.html  
https://github.com/godotengine/godot-demo-projects/tree/master/3d/ragdoll_physics

Notable mention: https://www.youtube.com/watch?v=dE5uODjap3c

### HitPoint Weapons, PhysicalSkeleton Weapons and World Voxel Brush

### git progression of the project
`git branch --merged HEAD --sort=-committerdate`  
https://github.com/BoQsc/gpu-marching-cubes/network


### New weapons and assets

Torch | https://sketchfab.com/3d-models/torch-simple-305bfb6ea73148a3bcc6e01a046596b8  
Flashlights (CC0) | https://xnbdyz.itch.io/flashlights  


Paper roll (CC0 replacement for bandages)
https://sketchfab.com/3d-models/cc0-toilet-paper-roll-6d5284b842434413a17133f7bf259669#download

Bandages (non cc0) 
https://sketchfab.com/3d-models/bandage-roll-f22cd9d7523c4c85ac81faef9eaa9441  
https://sketchfab.com/3d-models/hand-and-bandage-6af320f66f9548a997e901655ecbeb6f  
https://sketchfab.com/3d-models/bandage-roll-dd33fad87aec468daeb0398ea4a6389f  

CC0 Beds  
https://plaggy.sellfy.store/p/cc0-bed2-3d/


#### Hands

### Part 1: Hands & Survival (6 Animations)

| Animation Name | Description |
| :--- | :--- |
| 1. Idle (Raised Hand) | Simple raised hand in view, acting as a neutral base. |
| 2. Punch | Forward strike directly from the raised hand idle. |
| 3. Place Object | Hand extending forward to place an item from inventory. |
| 4. Eat (Handheld) | Bring single item to mouth, bite, and lower. |
| 5. Eat (Container) | Hold container, tilt or use other hand to scoop. |
| 6. Heal (Bandage) | Wrap bandage around the forearm/wrist. |

Bucket handling

#### Guns
```
Draw, Idle, Aim, Shoot, Reload, Sprint

Pistol_MK
AK-47
M4A1
Shotgun
Sniper rifle
Frag Grenade
Pipe bomb
Molotov cocktail
```

#### Melee

Swing

### Part 2: Melee & Tools (6 Animations)

| Animation Name | Weapons Covered |
| :--- | :--- |
| 1. Hold Light Source | Flashlight, Torch |
| 2. Dig (Thrust) | Shovel, Spade |
| 3. One-Handed Swing | Bat, Pipe, Crowbar, Machete, Katana |
| 4. One-Handed Stab | Combat Knife, Dagger, Kitchen Knife, Kunai |
| 5. Two-Handed Chop/Mine | Pickaxe, Fire Axe, Sledgehammer, Two-Handed Axe, Warhammer |
| 6. Two-Handed Thrust | Spear |


https://www.youtube.com/watch?v=ScBt6aSEv3Y  
https://www.reddit.com/r/gamedev/comments/k1l78k/new_website_for_public_domain_3d_models/

https://3dmodelscc0.itch.io/free-cc0-guns-explosives-pack  
https://github.com/BoQsc/cc0-guns-explosives-pack-glb  

https://3dmodelscc0.itch.io/

### Sounds and Sfx under CC0

https://www.reddit.com/r/gamedev/comments/yd2x6q/fire_weapons_sound_effects_sound_effects_download/  
https://happysoulmusic.com/fire-weapons-sound-effects/  


### Collective 
https://opencollective.com/europe


### Other CC0 assets 
https://loafbrr.itch.io/wood-furnitures

### Dismemberment system tutorial  
https://www.youtube.com/watch?v=FqOPnAvUBdM   

### CC0 Music
https://nihil-existentia.itch.io/free-audio-asset-collection

### Alternative to zig c++ compiler for gdextension
https://github.com/skeeto/w64devkit/releases/tag/v2.6.0


## Downscaling
Doubling the scale (1.0 to 2.0) increases quality and sharpness of the game at a cost of performance.  
Featured video:  https://www.youtube.com/watch?v=YiU-WpXYxoc  
<img width="1242" height="654" alt="image" src="https://github.com/user-attachments/assets/2dd203b0-f00c-43a1-8f41-47ac29d64dd1" />

<img width="999" height="929" alt="image" src="https://github.com/user-attachments/assets/16b6b45d-5e5a-4f1a-8b06-4f668c7a2d38" />


### Possible upgrade to CC0 textures
https://polyhaven.com/a/coast_sand_01
* https://polyhaven.com/a/coast_sand_rocks_02?render=FzqYdyKzmZaG1IpgKngV
* https://polyhaven.com/textures/collection:%20smugglers_cove

Less known CC0 texture provider: https://polyscann.com/textures/wall-textures/  
HDRI provider:  https://openhdri.org/  

### Make steam godot.exe a synonim in windows
```
mklink /H godot.exe godot.windows.opt.tools.64.exe
```



LT

Skip navigation
Search



Create


### The long road to a million trees – Bart Wilmink – GodotCon 2026
https://www.youtube.com/watch?v=DjNHFXtF8rs  
https://www.reddit.com/r/godot/comments/1u5y61t/i_wrote_my_first_devlog_a_diary_of_optimizing_a/   
 
### Focused project structure 
```
gpu-marching-cubes/
├─ project.godot
├─ export_presets.cfg
├─ README.md
├─ LICENSE
├─ .gitattributes
├─ .gitignore
├─ .github/
├─ .godot/
├─ addons/
├─ script_templates/
│
├─ project_credits/
├─ project_notes/
├─ project_readme/
├─ project_license/
├─ project_roadmap/
├─ project_decisions/
├─ project_status/
│
├─ build/
├─ game_start/
├─ gdextension/
├─ models/
├─ modules/
├─ scripts/
│
├─ world_building_system/
├─ world_greedy_meshing/
├─ world_map_data/
├─ world_map_generator/
├─ world_marching_cubes/
├─ world_performance/
├─ world_prefabs/
├─ world_render_prewarm/
├─ world_runtime_reuse/
├─ world_vegetation/
├─ world_vehicles/
├─ world_voxel_brush/
└─ save_manager/
```


### Asset streaming

How Rockstar fit an entire city into PlayStation 2 memory
https://www.youtube.com/watch?v=cIbCxbrBCys

### Voxel Rendering
This Tiny Algorithm Can Render BILLIONS of Voxels in Real Time
https://www.youtube.com/watch?v=ztkh1r1ioZo  

https://github.com/[DeadlockCode/voxel_ray_traversal](https://github.com/DeadlockCode/voxel_ray_traversal?tab=readme-ov-file)?tab=readme-ov-file   


### Box3D Physics Engine
https://forum.godotengine.org/t/box3d-physics-engine/141225/5  
https://www.reddit.com/r/godot/comments/1vh8bqz/box3d_physics_benchmark_vs_godot_jolt_and_rapier/  


### CC0 Audio Sound Pack 

https://nox-sound-design.itch.io/essentials-series-sfx-nox-sound


### Atmospheric ambience soundtracks for no music.
https://freemusicarchive.org/music/John_Bartmann/100-ambient-atmospheric-soundtracks-straylight-drones-collection

### TODO: Built a Custom GPU-Driven Rendering Pipeline (10x Faster)
https://www.youtube.com/watch?v=LzivS_KzffY

https://www.youtube.com/watch?v=obAcK2Xv980

### Multiplayer
https://www.reddit.com/r/C_Programming/comments/1xf3ycm/just_finished_my_multiplayer_system_in_c_and/

### CC0 Impact sounds
https://kaino.dev/library/sfx
https://kaino.dev/library/sfx?q=impact


### Many objects at low cost
https://www.youtube.com/watch?v=qBPuZ-1StZc&t=1015s