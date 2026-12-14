## 3D LiDAR Point Cloud Object Annotation & QA Benchmark (CVAT)

A structured 3D Spatial Data Annotation & Quality Assurance (QA) project executed in CVAT (Computer Vision Annotation Tool) using real 64-beam Velodyne LiDAR street scans from the KITTI Autonomous Driving Benchmark.

Project Scope & Deliverables

* **Annotation Platform: CVAT 3D Point Cloud Workspace (Top, Side, Front, and 3D Perspective orthogonal projections)**
* **Dataset Source: KITTI Velodyne LiDAR Street Scans (000000.pcd – 000005.pcd, 6 sequential frames)**
* **Export Format: Supervisely 3D Point Cloud JSON (meta.json, key_id_map.json, and per-frame 9-DOF cuboid annotations in annotation_docs/*.pcd.json)**
* **Target Taxonomy: Car, Pedestrian, Cyclist, Van**

3D Annotation & QA Standards Applied

Every 3D cuboid (x, y, z centroid, length, width, height, and roll, pitch, yaw) was verified across all four viewports:
1. Heading / Yaw Orientation: Verified forward X-axis directional arrows against vehicle body geometry to prevent 180° orientation errors.
2. Ground-Plane Flush Alignment: Adjusted Z-axis lower bounds in Side and Front orthographic views so cuboids rest cleanly at tire-road contact without capturing ground-plane noise.
3. Occlusion & Sparse-Point Completion: Maintained full physical vehicle dimensions on distant or L-shaped partially occluded LiDAR returns rather than shrinking bounding boxes around sparse laser hits.
4. Multi-View Tightness Check: Cross-checked bounding edges in Bird's-Eye (Top), Side, and Front projections to prevent background point bleed.

**Repository Contents**

* **Sample Output.png — Multi-viewport CVAT 3D annotation screenshot showing orientation arrows and orthogonal alignment.**
* **meta.json & key_id_map.json — Class schema and object tracking ID mappings.**
* **annotations_docs/000000.pcd.json – 000005.pcd.json — Exported 3D cuboid coordinates, dimensions, and rotation matrices per frame.**
