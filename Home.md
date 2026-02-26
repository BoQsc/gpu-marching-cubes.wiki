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



```
"C:\Program Files (x86)\Steam\steamapps\common\Blender\blender.exe" --background --python guns_explosives_batch_convert.py
PAUSE
```

```
import bpy
import os

source_dir = r"C:\Users\Windows10_new\Downloads\Guns&Explosives (1)\Guns&Explosives"
target_dir = r"C:\Users\Windows10_new\Downloads\Guns&Explosives (1)_glb"

def get_texture_file(folder, prefix, type_keywords):
    for f in os.listdir(folder):
        f_lower = f.lower()
        if f_lower.endswith(('.png', '.jpg', '.jpeg', '.tga', '.tif')):
            if not prefix or f_lower.startswith(prefix.lower()):
                if any(tk in f_lower for tk in type_keywords):
                    return os.path.join(folder, f)
    return None

for root, dirs, files in os.walk(source_dir):
    for file in files:
        if file.lower().endswith('.fbx'):
            fbx_path = os.path.join(root, file)
            
            rel_path = os.path.relpath(root, source_dir)
            out_folder = os.path.join(target_dir, rel_path)
            os.makedirs(out_folder, exist_ok=True)
            
            glb_filename = os.path.splitext(file)[0] + ".glb"
            glb_path = os.path.join(out_folder, glb_filename)
            
            print(f"\n--- Processing: {file} ---")
            
            bpy.ops.wm.read_factory_settings(use_empty=True)
            bpy.ops.import_scene.fbx(filepath=fbx_path)
            
            png_files = [f for f in files if f.lower().endswith('.png')]
            prefixes = []
            for f in png_files:
                if '_' in f:
                    prefixes.append(f.split('_')[0])
                else:
                    prefixes.append(os.path.splitext(f)[0])
            prefixes = list(set(prefixes))

            # Helper function to build the PBR nodes cleanly
            def build_material_nodes(mat, current_prefix):
                mat.use_nodes = True
                nodes = mat.node_tree.nodes
                links = mat.node_tree.links
                nodes.clear()
                
                bsdf = nodes.new(type='ShaderNodeBsdfPrincipled')
                bsdf.location = (0, 0)
                output = nodes.new(type='ShaderNodeOutputMaterial')
                output.location = (300, 0)
                links.new(bsdf.outputs['BSDF'], output.inputs['Surface'])
                
                def add_texture(filepath, color_space, loc, link_input):
                    if filepath and os.path.exists(filepath):
                        # Load image once to prevent glTF export warnings
                        filename = os.path.basename(filepath)
                        if filename in bpy.data.images:
                            img = bpy.data.images[filename]
                        else:
                            img = bpy.data.images.load(filepath)
                            
                        img.colorspace_settings.name = color_space
                        node = nodes.new('ShaderNodeTexImage')
                        node.image = img
                        node.location = loc
                        if link_input == 'Emission Color' and 'Emission Color' not in bsdf.inputs:
                            link_input = 'Emission'
                        links.new(node.outputs['Color'], bsdf.inputs[link_input])
                        return node
                    return None

                t_base = get_texture_file(root, current_prefix, ['base_color', 'base_colo', 'albedo'])
                t_metal = get_texture_file(root, current_prefix, ['metallic', 'metal'])
                t_rough = get_texture_file(root, current_prefix, ['roughness', 'rough'])
                t_norm = get_texture_file(root, current_prefix, ['normal', 'norm'])
                t_emiss = get_texture_file(root, current_prefix, ['emissive', 'emission'])
                t_opac = get_texture_file(root, current_prefix, ['opacity', 'alpha'])

                add_texture(t_base, 'sRGB', (-300, 200), 'Base Color')
                add_texture(t_metal, 'Non-Color', (-300, -50), 'Metallic')
                add_texture(t_rough, 'Non-Color', (-300, -300), 'Roughness')
                add_texture(t_emiss, 'sRGB', (-300, -750), 'Emission Color')

                if t_opac and os.path.exists(t_opac):
                    add_texture(t_opac, 'Non-Color', (-300, -450), 'Alpha')
                    mat.blend_method = 'BLEND' 

                if t_norm and os.path.exists(t_norm):
                    filename = os.path.basename(t_norm)
                    if filename in bpy.data.images:
                        img = bpy.data.images[filename]
                    else:
                        img = bpy.data.images.load(t_norm)
                    img.colorspace_settings.name = 'Non-Color'
                    tex_node = nodes.new('ShaderNodeTexImage')
                    tex_node.image = img
                    tex_node.location = (-600, -600)
                    
                    norm_node = nodes.new('ShaderNodeNormalMap')
                    norm_node.location = (-300, -600)
                    
                    links.new(tex_node.outputs['Color'], norm_node.inputs['Color'])
                    links.new(norm_node.outputs['Normal'], bsdf.inputs['Normal'])

            # --- THE FIX: BRUTE FORCE VS SMART MODE ---
            if len(prefixes) == 1:
                # BRUTE FORCE: For simple models (Pipe Bomb, AT Mine, Claymore, etc.)
                master_mat = bpy.data.materials.new(name=f"{prefixes[0]}_MasterMat")
                build_material_nodes(master_mat, prefixes[0])
                
                for obj in bpy.context.scene.objects:
                    if obj.type == 'MESH':
                        obj.data.materials.clear() # Delete buggy FBX materials
                        obj.data.materials.append(master_mat) # Force our clean material onto everything
            else:
                # SMART MODE: For complex models (Molotov)
                processed_mats = []
                for obj in bpy.context.scene.objects:
                    if obj.type == 'MESH':
                        if not obj.material_slots:
                            obj.data.materials.append(bpy.data.materials.new(name="Fallback"))
                        
                        for i, slot in enumerate(obj.material_slots):
                            if not slot.material:
                                slot.material = bpy.data.materials.new(name=f"Fallback_{i}")
                                
                            mat = slot.material
                            if mat.name in processed_mats:
                                continue
                                
                            processed_mats.append(mat.name)
                            
                            current_prefix = ""
                            for p in prefixes:
                                if p.lower() in mat.name.lower() or p.lower() in obj.name.lower():
                                    current_prefix = p
                                    break
                            if not current_prefix:
                                current_prefix = prefixes[0]
                                
                            build_material_nodes(mat, current_prefix)

            bpy.ops.export_scene.gltf(filepath=glb_path, export_format='GLB')
            print(f"Successfully exported to: {glb_path}")

print("\nBATCH CONVERSION V4 COMPLETE!")
```

### Collective 
https://opencollective.com/europe