# Pilot Clothing and Characters

With `Pilot Clothing` packs, you can add the following to the pilot customization menu:
* **Clothing** – suits, helmets, gloves, boots, and neck guards. It is worn by the default pilot.
* **Characters** – completely replace the pilot with your own model and its own skeleton.

![parts_pilot_categories](../Images/CarParts/parts_pilot_categories.png)

## Preparing and Creating a Pack

If you already created a pack and want to add clothing or characters to it, you can skip this step.

To create a pack, use [this guide](CustomParts_EN.md). In the **Type** field, select `Pilot Clothing`. You don't need to specify a car ID for this type of pack.

Clothing and characters can be in the same pack. Car parts can't be added to it.

> [!TIP]
> ContentSDK includes ready-made examples: a helmet in the `CarParts\Examples\PilotClothing` folder and a character in the `CarParts\Examples\PilotCharacter` folder. We recommend reviewing them.

## Importing Models into Unity

To import models into Unity, you can drag the required files into the `Project` window or place them manually via the file explorer.

After importing, select the model and in the `Inspector` window go to the `Materials` tab.

If the `Extract Textures` and `Extract Materials` buttons are grayed out, you don’t need to do anything.

If they are active, extract the textures first, then the materials.

![parts_unity_import_model](../Images/CarParts/parts_unity_import_model.png)

You can also set up [Blender integration](../Tools/BlenderIntegration_EN.md) for more convenient importing.

Use the `HDRP/Lit` shader for materials.

The next steps depend on what you are making: [clothing](#creating-clothing) or a [character](#creating-a-character).

# Creating Clothing

Clothing must be a **skinned** model: the game attaches it to the bones of the default pilot **by name**. This means that bone names, positions, and rotations must match the [pilot skeleton](#pilot-skeleton).

The model doesn't need every bone of the skeleton, only the ones its vertices are weighted to. For example, the helmet from the example uses a single `Head` bone.

| Slot | What it is | Bones it is usually weighted to |
| --- | --- | --- |
| `Body` | Suit | Pelvis, spine, arms, and legs |
| `Helmet` | Helmet, hat | `Head` |
| `Gloves` | Gloves | `*_Forearm`, `*_Palm`, and fingers |
| `Boots` | Boots | `*_Calf`, `*_Foot`, `*_Toe` |
| `NeckGuard` | Neck guard | `Ribcage`, `*_Collarbone`, `*_NeckGuardTarget` |

## Preparing a Clothing Prefab

1. Select the model, set `Animation Type` to `Generic` in the `Rig` tab, and disable `Optimize Game Objects`.
2. Create a prefab from the model. Each item is a separate prefab.
3. Compare the bone positions and rotations in the prefab with the [table](#pilot-skeleton). The `Scale` of the model and its bones must be `1`.

Prefab requirements:
* Exactly one `Skinned Mesh Renderer`. The only exception is a suit with [variants](#suit-variants).
* Every part of the model (submesh) has a material assigned.
* There are no empty elements in the list of bones.

> [!IMPORTANT]
> Only the model and materials from the `Skinned Mesh Renderer` are used in the game. Regular `Mesh Renderer` objects, light sources, animations, and other components of a clothing item are ignored.

> [!NOTE]
> The prefab name is the item name that players will see in the menu.

## Suit Variants

This step is optional. You need it if the suit clips through boots, gloves, or a helmet.

A suit prefab can contain several `Skinned Mesh Renderer` objects, and the game will show only one of them. The variant is selected by the object name:
* `Default` – the main variant, required if there are several variants.
* `Helmet`, `Gloves`, `Boots` – a variant for an item that requests it.
* `Boots_Gloves`, `Gloves_Helmet`, `Boots_Gloves_Helmet`, etc. – a variant for several items at once.

For example, in the `Boots` variant you can remove the lower part of the pants that is inside the boots.

To make an item request a suit variant, specify it in the `Body Variant` field. If the equipped suit doesn't have this variant, nothing will change.

> [!TIP]
> Leave `Body Variant` set to `None` if the suit doesn't clip through your item.

## Neck Guard Mounts on a Helmet

This step is optional. The default neck guard is attached to the helmet at two points. If the mounts on your helmet are in a different place, add two empty objects to the `Head` bone of the helmet prefab and position them as needed:
* `L_NeckGuardTarget` – left mount.
* `R_NeckGuardTarget` – right mount.

# Creating a Character

A character can have **any** skeleton with any bone names, as long as it fits the `Humanoid` type: pelvis, spine, head, two arms, and two legs. The game will apply its animations and the position of the hands on the steering wheel to it automatically.

## Setting Up the Skeleton

1. Select the model and go to the `Rig` tab in the `Inspector` window.
2. Set `Animation Type` to `Humanoid` and `Avatar Definition` to `Create From This Model`.
3. Disable `Optimize Game Objects` and click `Apply`.
4. Click `Configure` and check that all bones are assigned correctly and the character is in a T-pose.

> [!TIP]
> Assign the finger bones if the model has them. Without them, the hands won't grip the steering wheel and levers.

## Preparing a Character Prefab

Create a prefab from the model and check that it meets the requirements:
* The root object has an `Animator` component with the avatar of the model. Leave the `Controller` field empty.
* The `Scale` of the root object is `1`. If the size is wrong, change `Scale Factor` in the model import settings.
* There is no `Renderer` on the root object, all models are in child objects.
* There is at least one `Skinned Mesh Renderer` with bones, and every part of the model (submesh) has a material assigned.

The character must stand at the origin and face along the `Z` axis.

> [!NOTE]
> A tail, ears, and other additional bones are allowed. The game doesn't animate them, and Kino doesn't add physics to them.

> [!TIP]
> The game hides the pilot's head in the cockpit view. Attach hair, horns, and ears to the head bone or its child bones so that they don't block the view.

## Setting Up Slots and Seating

Two additional fields are available for a character:

* `Blocked Slots` – clothing slots that can't be used with this character. All of them are blocked by default. The suit is always replaced by the character.
* `Seat Offset` – offset of the character in the car seat, in meters: `X` – right, `Y` – up, `Z` – forward. Kino adjusts the seating height to the height of the character, so check it in the game with a value of `0` first.

Clothing from the available slots stays on the character and follows its pose, but its size doesn't change. Leave a slot available only if the proportions of the character are close to those of the default pilot.

Blocked slots are dimmed in the menu:

![parts_pilot_slots_blocked](../Images/CarParts/parts_pilot_slots_blocked.png)

# Adding to a Pack

Select the pack metadata file, add a new element to the `Parts` list, and fill in the fields:

* `Type` – `Pilot Clothing`.
* `Prefab` – prefab of the item or character.
* `Icon` – _optional_ icon that will be displayed in the menu.
* `Pilot Slot` – clothing slot, or `Character` for a character.
* `Body Variant` – [suit variant](#suit-variants), available for all items except the suit.
* `Blocked Slots` and `Seat Offset` – [character settings](#setting-up-slots-and-seating).

After that, [build the pack](CustomParts_EN.md#building-packs).

## Checking in the Game

Open the pilot customization, select a category, and then your pack. Characters are in a separate `Character` category, which appears if at least one pack with a character is installed.

![parts_pilot_pack](../Images/CarParts/parts_pilot_pack.png)

To return the default pilot, open the `Character` category, select `Stock`, and then `No character`. The suit that was equipped before will be restored.

> [!NOTE]
> Players who don't have your pack installed will see the default clothing instead.

## Build Errors

If the pack doesn't pass validation, check the message in the `Console` window:

| Message | What to do |
| --- | --- |
| `requires one skinned renderer` | Leave one `Skinned Mesh Renderer` in the prefab. If there is none, check that the model was exported together with its skeleton. |
| `requires a skinned mesh with bones and materials for all submeshes` | Assign all materials and check that no bones were removed from the prefab. |
| `requires an Animator with a valid Humanoid avatar` | Check the [skeleton setup](#setting-up-the-skeleton) and the avatar in the `Animator` component. |
| `has no bones in the hierarchy` | Disable `Optimize Game Objects` in the `Rig` tab. |
| `root scale must be 1` | Change the size in the model import settings, not in the prefab. |
| `has a renderer on the prefab root` | Move the model to a child object. |
| `body variant '...' will never be used` | Fix the name of the [suit variant](#suit-variants). |
| `one of them must be named 'Default'` | Name the main suit variant `Default`. |
| `is incompatible with pack` | Both the element type and the pack type must be `Pilot Clothing`. |

# Pilot Skeleton

You only need this section for clothing, characters have their own skeleton.

Bones with the `L_` prefix are on the pilot's left side, and bones with the `R_` prefix are on the right. The pilot stands at the origin and faces along the `Z` axis.

The table contains **local** values relative to the parent bone, as shown in the `Inspector` window. The `Scale` of all bones is `1`.

<details>
<summary>Show the bone table</summary>

| Bone | Parent | Position (X, Y, Z) | Rotation (X, Y, Z) |
| --- | --- | --- | --- |
| `Reference` | - | 0.0000, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `Pelvis` | `Reference` | 0.0000, 0.8924, -0.0044 | 0.00, 0.00, 0.00 |
| `L_Thigh` | `Pelvis` | -0.0873, -0.0401, 0.0225 | 2.70, 90.00, 87.62 |
| `L_Calf` | `L_Thigh` | -0.3979, 0.0000, 0.0000 | -0.01, 0.34, 10.95 |
| `L_Foot` | `L_Calf` | -0.3793, 0.0000, 0.0000 | -3.22, 2.87, -73.60 |
| `L_Toe` | `L_Foot` | -0.1141, 0.0000, 0.0000 | -24.92, -86.01, -1.68 |
| `R_Thigh` | `Pelvis` | 0.0873, -0.0401, 0.0225 | -2.70, 90.00, 87.62 |
| `R_Calf` | `R_Thigh` | -0.3979, 0.0000, 0.0000 | 0.01, -0.34, 10.95 |
| `R_Foot` | `R_Calf` | -0.3793, 0.0000, 0.0000 | 3.22, -2.87, -73.61 |
| `R_Toe` | `R_Foot` | -0.1141, 0.0000, 0.0000 | -24.92, -93.99, 1.68 |
| `Spine1` | `Pelvis` | 0.0000, 0.1020, -0.0140 | 0.00, -90.00, -85.56 |
| `Spine2` | `Spine1` | -0.1206, 0.0000, 0.0000 | 0.00, 0.00, -0.50 |
| `Ribcage` | `Spine2` | -0.1379, 0.0000, 0.0000 | 0.00, 0.00, 171.96 |
| `L_Collarbone` | `Ribcage` | 0.1527, 0.0002, 0.0614 | 85.28, 119.65, -139.89 |
| `L_Upperarm` | `L_Collarbone` | 0.1279, 0.0000, 0.0000 | 0.28, 1.51, 34.73 |
| `L_Forearm` | `L_Upperarm` | 0.2407, 0.0000, 0.0000 | -87.86, 75.24, -98.77 |
| `L_Palm` | `L_Forearm` | 0.2607, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `L_Index1` | `L_Palm` | 0.0871, -0.0338, -0.0107 | -0.79, 1.77, -2.31 |
| `L_Index2` | `L_Index1` | 0.0330, 0.0000, 0.0000 | 2.13, -4.30, 1.96 |
| `L_Index3` | `L_Index2` | 0.0252, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `L_Middle1` | `L_Palm` | 0.0868, 0.0130, -0.0073 | 0.50, -1.12, 1.57 |
| `L_Middle2` | `L_Middle1` | 0.0331, 0.0000, 0.0000 | 5.06, -12.33, 0.28 |
| `L_Middle3` | `L_Middle2` | 0.0285, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `L_Pinky1` | `L_Palm` | 0.0840, 0.0343, -0.0007 | 1.75, -3.91, 5.22 |
| `L_Pinky2` | `L_Pinky1` | 0.0242, 0.0000, 0.0000 | 2.51, -7.40, -0.10 |
| `L_Pinky3` | `L_Pinky2` | 0.0209, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `L_Ring1` | `L_Palm` | 0.0888, -0.0095, -0.0107 | 0.59, -1.33, 0.96 |
| `L_Ring2` | `L_Ring1` | 0.0338, 0.0000, 0.0000 | 3.38, -7.95, 1.25 |
| `L_Ring3` | `L_Ring2` | 0.0304, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `L_Thumb1` | `L_Palm` | 0.0090, -0.0295, 0.0140 | 18.42, -48.13, -36.40 |
| `L_Thumb2` | `L_Thumb1` | 0.0300, 0.0000, 0.0000 | -2.37, 3.35, -1.43 |
| `L_Thumb3` | `L_Thumb2` | 0.0327, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `Neck` | `Ribcage` | 0.1615, 0.0000, 0.0000 | 0.00, -180.00, 16.74 |
| `Head` | `Neck` | -0.1104, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `Jaw` | `Head` | -0.0443, -0.0311, 0.0000 | 69.16, -90.00, 0.00 |
| `L_Eye` | `Head` | -0.1083, -0.0500, -0.0326 | 69.16, -90.00, 0.00 |
| `L_NeckGuardTarget` | `Head` | -0.0406, 0.0046, -0.1039 | 69.16, -90.00, 0.00 |
| `LB_Eyelid` | `Head` | -0.1083, -0.0500, -0.0326 | 69.16, -90.00, 0.00 |
| `LT_Eyelid` | `Head` | -0.1083, -0.0500, -0.0326 | 69.16, -90.00, 0.00 |
| `R_Eye` | `Head` | -0.1083, -0.0500, 0.0330 | 69.16, -90.00, 0.00 |
| `R_NeckGuardTarget` | `Head` | -0.0406, 0.0046, 0.1040 | 69.16, -90.00, 0.00 |
| `RB_Eyelid` | `Head` | -0.1083, -0.0500, 0.0330 | 69.16, -90.00, 0.00 |
| `RT_Eyelid` | `Head` | -0.1083, -0.0500, 0.0330 | 69.16, -90.00, 0.00 |
| `R_Collarbone` | `Ribcage` | 0.1527, 0.0002, -0.0614 | -85.29, -119.63, 40.09 |
| `R_Upperarm` | `R_Collarbone` | -0.1279, 0.0000, 0.0000 | 0.28, 1.51, 34.73 |
| `R_Forearm` | `R_Upperarm` | -0.2407, 0.0000, 0.0000 | -87.86, 75.23, -98.76 |
| `R_Palm` | `R_Forearm` | -0.2607, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `R_Index1` | `R_Palm` | -0.0871, 0.0338, 0.0107 | -0.79, 1.77, -2.31 |
| `R_Index2` | `R_Index1` | -0.0330, 0.0000, 0.0000 | 2.13, -4.30, 1.96 |
| `R_Index3` | `R_Index2` | -0.0252, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `R_Middle1` | `R_Palm` | -0.0868, -0.0130, 0.0073 | 0.50, -1.12, 1.57 |
| `R_Middle2` | `R_Middle1` | -0.0331, 0.0000, 0.0000 | 5.06, -12.33, 0.28 |
| `R_Middle3` | `R_Middle2` | -0.0285, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `R_Pinky1` | `R_Palm` | -0.0840, -0.0343, 0.0007 | 1.75, -3.91, 5.22 |
| `R_Pinky2` | `R_Pinky1` | -0.0242, 0.0000, 0.0000 | 2.51, -7.40, -0.10 |
| `R_Pinky3` | `R_Pinky2` | -0.0209, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `R_Ring1` | `R_Palm` | -0.0888, 0.0095, 0.0107 | 0.59, -1.33, 0.96 |
| `R_Ring2` | `R_Ring1` | -0.0338, 0.0000, 0.0000 | 3.38, -7.95, 1.25 |
| `R_Ring3` | `R_Ring2` | -0.0304, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |
| `R_Thumb1` | `R_Palm` | -0.0090, 0.0295, -0.0140 | 18.42, -48.13, -36.40 |
| `R_Thumb2` | `R_Thumb1` | -0.0300, 0.0000, 0.0000 | -2.37, 3.35, -1.43 |
| `R_Thumb3` | `R_Thumb2` | -0.0327, 0.0000, 0.0000 | 0.00, 0.00, 0.00 |

</details>

> [!TIP]
> The `Apex Helmet` prefab from the example contains the `Head` bone with the correct position and rotation. It is located in the prefab root there, so its values differ from the table.