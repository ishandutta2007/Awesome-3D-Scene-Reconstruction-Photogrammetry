# Awesome-3D-Scene-Reconstruction-Photogrammetry

# Awesome 3D Scene Reconstruction & Photogrammetry [![Awesome](https://awesome.re)](https://awesome.re)



Top 3D Scene Reconstruction Photogrammetry (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source 3D scene reconstruction software, Structure-from-Motion (SfM) pipelines, Multi-View Stereo (MVS) libraries, Neural Radiance Fields (NeRF), 3D Gaussian Splatting tools, and commercial/SaaS photogrammetry platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Full Photogrammetry Pipelines & GUI Suites](#full-photogrammetry-pipelines--gui-suites)

  - [Structure-from-Motion (SfM) & Multi-View Stereo (MVS)](#structure-from-motion-sfm--multi-view-stereo-mvs)

  - [3D Gaussian Splatting & Neural Radiance Fields (NeRF)](#3d-gaussian-splatting--neural-radiance-fields-nerf)

  - [Aerial Drone Mapping & GIS Photogrammetry](#aerial-drone-mapping--gis-photogrammetry)

  - [SLAM, RGB-D & Real-Time 3D Scanning](#slam-rgb-d--real-time-3d-scanning)

  - [Mesh Processing & Point Cloud Utilities](#mesh-processing--point-cloud-utilities)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Full Photogrammetry Pipelines & GUI Suites



* [Meshroom (AliceVision)](https://alicevision.org) - Node-based open-source 3D reconstruction software based on the AliceVision photogrammetric computer vision framework. ([Source Code](https://github.com))

* [COLMAP](https://github.io) - General-purpose Structure-from-Motion (SfM) and Multi-View Stereo (MVS) pipeline with both graphical and command-line interfaces. ([Source Code](https://github.com))

* [OpenMVS](https://github.com) - Open Multi-View Stereo reconstruction library aiming to fill the gap between sparse point clouds and textured 3D meshes.

* [Regard3D](https://regard3d.org) - Free, multi-platform, open-source Structure-from-Motion program that converts photos of an object into a 3D model. ([Source Code](https://github.com))

* [MicMac](https://ensg.eu) - Free, open-source photogrammetric suite developed by IGN France for 3D reconstruction in terrestrial, aerial, and satellite domains. ([Source Code](https://github.com))

* [OpenMVG](https://github.com) - Open Multiple View Geometry library providing a complete Structure-from-Motion pipeline for computer vision scientists and developers.

* [VisualSFM](http://ccwu.me) - GUI application for 3D reconstruction using Structure-from-Motion with multicore bundle adjustment and GPU acceleration.



### Structure-from-Motion (SfM) & Multi-View Stereo (MVS)



* [GLOMAP](https://github.com) - General-purpose global Structure-from-Motion system that is orders of magnitude faster than incremental SfM while matching COLMAP accuracy.

* [TheiaSfM](http://theia-sfm.org) - Computer vision library aimed at providing efficient and reliable algorithms for global and incremental Structure-from-Motion. ([Source Code](https://github.com))

* [MVE (Multi-View Environment)](https://tu-darmstadt.de) - End-to-end pipeline for image-based geometry reconstruction including SfM, MVS, and Floating Scale Surface Reconstruction. ([Source Code](https://github.com))

* [PMVS2 / CMVS](https://ens.fr) - Patch-based Multi-View Stereo and Clustering Views for Multi-View Stereo software for dense 3D reconstruction. ([Source Code](https://github.com))

* [GTSAM](https://gtsam.org) - C++ library implementing smoothing and mapping (SAM) in robotics and vision using factor graphs and Bayes networks. ([Source Code](https://github.com))

* [Ceres Solver](http://ceres-solver.org) - Open-source C++ library for modeling and solving large, complicated nonlinear least squares and bundle adjustment problems. ([Source Code](https://github.com))



### 3D Gaussian Splatting & Neural Radiance Fields (NeRF)



* [Nerfstudio](https://nerf.studio) - Modular PyTorch framework simplifying end-to-end creation, training, and testing of NeRFs and 3D Gaussian Splats. ([Source Code](https://github.com))

* [gsplat](https://gsplat.studio) - CUDA-accelerated differentiable rasterization library for 3D Gaussian Splatting with Python bindings. ([Source Code](https://github.com))

* [3D Gaussian Splatting (Inria)](https://inria.fr) - Official reference implementation for real-time radiance field rendering via 3D Gaussian Splatting. ([Source Code](https://github.com))

* [Instant-NGP](https://github.io) - Fast neural graphics primitives enabling near-instant training of NeRFs, SDFs, and neural images on NVIDIA GPUs. ([Source Code](https://github.com))

* [Postshot / Brush](https://github.com) - Cross-platform 3D reconstruction engine built in Rust using WebGPU for fast 3D Gaussian Splatting without proprietary CUDA dependencies.

* [LichtFeld Studio](https://github.com) - High-performance C++ and CUDA interactive 3D Gaussian Splatting training and visualization studio.

* [SuperSplat](https://superspl.at) - Open-source browser-based editor for inspecting, cropping, optimizing, and publishing 3D Gaussian Splats. ([Source Code](https://github.com))

* [NeuS2](https://github.com) - Fast neural surface reconstruction using multi-resolution hash encodings to extract high-fidelity 3D meshes from multi-view images.



### Aerial Drone Mapping & GIS Photogrammetry



* [OpenDroneMap (ODM)](https://opendronemap.org) - Command-line toolkit for processing aerial drone imagery into orthophotos, digital elevation models (DEMs), and 3D textured models. ([Source Code](https://github.com))

* [WebODM](https://opendronemap.orgwebodm/) - User-friendly, extendable web interface and API for OpenDroneMap with map visualization and point cloud measurement tools. ([Source Code](https://github.com))

* [NodeODM](https://github.com) - Lightweight REST API server wrapping OpenDroneMap for distributed cloud or local photogrammetry processing.

* [PDAL (Point Data Abstraction Library)](https://pdal.io) - C++ library and CLI tools for translating and manipulating point cloud data across GIS and photogrammetry formats. ([Source Code](https://github.com))

* [CloudCompare](https://danielgm.net) - 3D point cloud and triangular mesh processing software designed for comparing dense point clouds from photogrammetry and LiDAR. ([Source Code](https://github.com))



### SLAM, RGB-D & Real-Time 3D Scanning



* [Open3D](http://open3d.org) - Modern open-source library supporting rapid 3D data processing, RGB-D odometry, TSDF volume integration, and surface reconstruction. ([Source Code](https://github.com))

* [RTAB-Map](http://github.io) - Real-Time Appearance-Based Mapping library for RGB-D, stereo, and LiDAR graph-based SLAM 3D reconstruction. ([Source Code](https://github.com))

* [ORB-SLAM3](https://github.com) - Accurate open-source library for visual, visual-inertial, and multi-map SLAM supporting monocular, stereo, and RGB-D cameras.

* [Kintinuous / ElasticFusion](https://github.com) - Real-time dense visual SLAM system capable of building globally consistent surfel-based 3D models without pose graph optimization.

* [DUSt3R](https://naverlabs.com) - Geometric 3D vision foundation model enabling dense, unconstrained 3D reconstruction from uncalibrated image pairs without known camera intrinsics. ([Source Code](https://github.com))

* [MASt3R](https://github.com) - Grounding image matching in 3D for dense multi-view stereo and metric 3D reconstruction from arbitrary photos.



### Mesh Processing & Point Cloud Utilities



* [MeshLab](https://meshlab.net) - Open-source system for processing, cleaning, healing, remeshing, texturing, and converting unstructured 3D triangular meshes. ([Source Code](https://github.com))

* [Blender](https://blender.org) - Free and open-source 3D creation suite widely used for cleaning, retopologizing, baking textures, and rendering photogrammetry scans. ([Source Code](https://blender.org))

* [PCL (Point Cloud Library)](https://pointclouds.org) - Standalone, large-scale, open C++ project for 2D/3D image and point cloud processing. ([Source Code](https://github.com))

* [Instant Meshes](https://github.com) - Interactive field-aligned mesh generator for automatic quad-dominant retopology of dense photogrammetry scans.



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global photogrammetry and 3D reconstruction software market is estimated at **$1.6B–$2.0B+ in 2025–2026** (growing at ~12%–16% CAGR), driven by drone mapping, digital twins, AEC, and generative AI 3D capture. The sector is **moderately fragmented** rather than winner-take-all: while enterprise heavyweights (such as Epic Games' RealityCapture, Pix4D, Agisoft, and Trimble) anchor surveying and VFX workflows, specialized mobile/AI startups (Luma AI, Polycam) and strong open-source pipelines continue to capture distinct verticals.

| Platform | Description | Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [RealityCapture (Capturing Reality / Epic Games)](https://capturingreality.com) | High-speed commercial photogrammetry software capable of combining laser scans and photos into ultra-dense 3D meshes. | **$1,250/user/year** standalone seat (or **$1,850/user/year** Unreal Subscription bundle) for entities with ≥$1M annual gross revenue. | **Free forever** with full feature access and no project/export caps for individuals, students, educators, and businesses generating **<$1M USD gross annual revenue**. | **~$22.5B valuation** (2024 Disney round; ~$10B–$15.7B secondary) / **~$5.7B annual revenue** (parent Epic Games, 2024) |
| [Luma AI](https://lumalabs.ai) | Cloud-powered 3D capture app and web platform turning smartphone videos into photorealistic NeRFs, 3D Gaussian Splats, and game-ready meshes. | Starts at **$30/month** ($25/mo billed annually at $300/yr) for Plus (10,000 credits/mo); Pro $90/mo (40,000 credits/mo); Ultra $300/mo (150,000 credits/mo). | Free 3D Capture app supports free NeRF/Splat capture and web viewing (non-commercial); web workspace provides introductory trial credits (~30 watermarked draft-res generations/mo, non-commercial; no unlimited permanent free tier). | **$4B valuation** ($900M Series C) / **tens of millions USD est. ARR** |
| [Polycam](https://poly.cam) | Mobile and web 3D scanning platform supporting LiDAR capture, cloud photogrammetry, Gaussian Splatting, and floor plan generation. | Starts at **$30/month** ($150/yr or $12.50/mo billed annually) for Basic; Business starts at **$400/year per user**; Enterprise starts at **$1,200/year per user** (3-seat min). | **Free forever** plan limited to **5 photogrammetry captures** (max **150 photos/capture**), **GLTF-only mesh exports**, and public link sharing (7-day free trial on annual Basic plan). | **~$6M–$6.5M est. annual revenue** ($22.1M total VC funding) |
| [Agisoft Metashape](https://agisoft.com) | Standalone commercial photogrammetry product performing photogrammetric processing of digital images and generating 3D spatial data. | One-time perpetual license: **$179 USD** (Standard Edition, node-locked) and **$3,499 USD** (Professional Edition); Educational licenses at $59 (Standard) / $549 (Pro). | **30-day free trial** with full Professional Edition access and no project size, export, or watermark restrictions (no permanent free tier after trial). | **~$3M–$5M est. annual revenue** (bootstrapped private company, $0 VC) |
