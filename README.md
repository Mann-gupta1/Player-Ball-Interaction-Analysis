### Player-Ball Interaction Analysis

This project demonstrates a Computer Vision pipeline to analyze player interactions with the ball in a sports video. The solution dynamically overlays biomechanical insights on the video, including touch counts, ball rotation, and player movement velocity.

This is designed as a proof of concept showcasing applied skills in Computer Vision, Deep Learning, and Multimodal Sports Analytics.

### Problem Statement

Given a sports video, dynamically extract and overlay the following information:

Touch Count (Right Leg) – Count the number of times the player touches the ball with their right leg.

Touch Count (Left Leg) – Count the number of times the player touches the ball with their left leg.

Ball Rotation – Detect whether the ball is rotating forward or backward.

Player Movement Velocity – Estimate the player’s velocity at each touch point.

Deliverables include:

Annotated video with dynamic overlays.

Report detailing methods, models, and techniques used.

### Features

Touch Detection – Real-time counting of left vs. right leg touches using pose estimation and ball tracking.

Ball Rotation Estimation – Analyzes texture/feature flow on the ball surface to classify forward/backward spin.

Velocity Estimation – Calculates player velocity at every touch event using positional keypoints.

Dynamic Visualization – Annotated video overlay with counters, velocity values, and rotation direction.
