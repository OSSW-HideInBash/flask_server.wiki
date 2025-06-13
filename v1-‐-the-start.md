# ** Overview**


This script forms the core pipeline of the AnimatedDrawings system, taking a single image input and generating an animated character using pose annotation and motion retargeting configuration.

It runs in two stages:

Extracts annotations (skeleton and segmentation) from an image.

Uses those annotations to generate a full animation using a predefined motion and retargeting configuration.
---------------------------------------------------------------------------------------------------------------------------------------------------------


**# ⚙️ Pipeline Steps**

1. image_to_annotations(img_fn, char_anno_dir)
Takes an image (e.g., a hand-drawn character).

Outputs:

Processed segmentation masks

Keypoint (skeleton) data

skeleton.json, keypoints.json, etc.

Output is stored in the directory char_anno_dir.

2. annotations_to_animation(char_anno_dir, motion_cfg_fn, retarget_cfg_fn)
Takes annotation files from step 1.

Applies:

A predefined motion (e.g., "dab", "wave_hello", etc.)

A retargeting configuration that maps motion skeletons to the character skeleton

Output: an animated video (usually saved as video.gif or .mp4), but here, we intended gif as the default format
---------------------------------------------------------------------------------------------------------------------------------------------------------

# **📥 Command-Line Usage**

python image_to_animation.py <image_path> <output_annotation_dir> [<motion_index>]


**# 🎭 Motion Configuration Options**


0 | dab.yaml | Dabbing

1 | jesse_dance.yaml | Jesse-style dancing

2 | jumping.yaml | Jumping motion

3 | jumping_jacks.yaml | Jumping jacks

4 | wave_hello.yaml | Waving hello

5 | zombie.yaml | Zombie-style walk


**# 🧬 Retargeting Configuration**

The script uses logic to automatically select the right retarget config file based on the chosen motion index:

1 | mixamo_fff.yaml | For Mixamo-style motions

3 | cmu1_pfp.yaml | For CMU jumping motions

other | fair1_ppf.yaml (default) | General-purpose fallback

!!!!!! please be noted that if the right retarget config file is not selected, error 500 will pop-up, caused by the backend, saying they cannot find 
certain parts of the ankles in bvh.config files!!!!

