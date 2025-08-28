Reconstruct a jigsaw puzzle from scrambled pieces using OpenCV + Python. This repo includes:

A simple grid puzzle demo (cut, shuffle, and auto-solve by matching).

A more advanced jigsaw piece demo (segment pieces, describe shapes & textures, then assemble).

Clean, modular code with CLI scripts and notebooks.

Works offline. Designed for teaching computer vision concepts (segmentation, contour features, keypoint matching, and homographies).

📸 Demo

Cut & Shuffle: splits an image into N×N tiles, shuffles, and saves a collage.

Auto-Solve (Grid): reorders tiles by visual similarity.

Auto-Solve (Jigsaw): segments irregular pieces and attempts assembly using contour + feature cues.

Add your demo GIFs/screens here: assets/demos/

🧠 Approach (High-Level)
1) Grid Puzzle (easier)

Split image into tiles (NxN)

Extract descriptors per tile (e.g., color histograms + ORB/BRISK)

Compute pairwise similarity of tile edges

Solve layout via greedy/bipartite matching + local refinement

2) Irregular Jigsaw (harder)

Background removal → thresholding or GrabCut

Find piece contours and convex hulls

Compute shape descriptors (Hu moments, contour signatures)

Compute edge descriptors (boundary curvature, FFT of edge, SIFT/ORB along borders)

Use feature matches + RANSAC to hypothesize neighbor relations

Assemble with graph search (start from most confident pairings → propagate)

This project includes both pipelines so you can compare complexity and accuracy.
