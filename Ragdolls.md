### Zombie ragdoll experiment
Before setup we have to check if the model was exported with extreme transforms.
### Edit Children
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0eb31413-2124-4601-a80d-aa8d6c2b7d23" />

### Inspecting export transforms being extreme
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3adfe34d-56f5-46ad-a2ba-f499efa2216e" />
### Setting extreme transform to 1.0
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4fde57ba-abdd-48fc-a7a8-3b00a0822ab1" />

### Use https://quaternius.itch.io/universal-animation-library as scaling standard.

### Use ragdoll physics as test environment. (Spawn using space this ragdoll)
https://github.com/godotengine/godot-demo-projects/tree/master/3d/ragdoll_physics

### Using resizer script to scale back to normal size.

```
@tool
extends Node

## Drag the character's Model (e.g. Sketchfab_Scene) here.
@export var model_node: Node3D

## Drag the PhysicalBoneSimulator3D here.
@export var bone_simulator: PhysicalBoneSimulator3D

## Current interactive scale. Drag this slider to resize the character.
@export_range(0.01, 10.0, 0.01) var character_scale: float = 1.0:
	set(value):
		if value == character_scale:
			return
		
		# Calculate the delta between the new scale and what we currently have applied
		var delta = value / last_applied_scale
		_apply_delta_resize(delta)
		
		character_scale = value
		last_applied_scale = value

## Storage for the last scale value applied to the scene. 
## Leave this alone unless you are manually re-baselining.
@export var last_applied_scale: float = 1.0

## Click this to reset the slider to 1.0 WITHOUT changing the scene.
## Use this if you have manually reset your model's scale to 1.0.
@export var reset_baseline: bool:
	set(value):
		if value:
			character_scale = 1.0
			last_applied_scale = 1.0
			print("RagdollResizer: Baseline reset to 1.0")
		reset_baseline = false

func _apply_delta_resize(delta: float) -> void:
	if not model_node or not bone_simulator:
		return
	
	if delta == 1.0:
		return

	# 1. Scale the visual model
	model_node.scale *= delta

	# 2. Iterate through all PhysicalBone3D nodes
	for child in bone_simulator.get_children():
		if child is PhysicalBone3D:
			_scale_physical_bone(child, delta)

func _scale_physical_bone(bone: PhysicalBone3D, delta: float) -> void:
	# Scale the relative offsets of the joints and bodies
	bone.joint_offset.origin *= delta
	bone.body_offset.origin *= delta
	
	# Scale child collision shapes
	for sub_child in bone.get_children():
		if sub_child is CollisionShape3D:
			_scale_collision_shape(sub_child, delta)

func _scale_collision_shape(shape_node: CollisionShape3D, delta: float) -> void:
	# Scale the local offset and the node scale
	shape_node.transform.origin *= delta
	shape_node.scale *= delta

```

### Notice of unusual bone attachment thing used for footsteps.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8af47e99-af9c-4611-995a-0edc828ab564" />

### Notice root joint in Physical Skeleton being not important for bones
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6e06e028-f08c-4646-bcb2-6581671b7011" />

### Deleting both physical bones as not important for physical skeleton collisions
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/eb4e3102-fdc1-4a45-970f-8d763478166a" />

### Notice how spine is out of place

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/42519fef-18a3-43de-adcf-13ba4b2f5271" />


### Correct the Physical Bone spine by using Body offset

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6a2e75c8-587b-4308-9ce7-642a70b3f567" />


### Use Animation Library as scaling standard.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6f350b40-618f-4b07-82a2-83f0d19fb52a" />

### Use scaling script for approximate rescale of physical bones along with.

### Setting rootscale to 0.275 resolves physical skeleton issue. (found out by comparing against animation model)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b9a78351-71e5-4dc9-b7a3-b3154a31fba8" />

### Notice that you change size of collision of physicalbone and rotate the physicalbone for rotation.
### Notice that toe was very small physical bone that we will delete. Foot 

### I removed the spine since I spinned it in incorrect way and it started to be better