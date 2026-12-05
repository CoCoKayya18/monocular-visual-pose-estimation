# Monocular Visual Pose Estimation with SIFT and PnP

**Computer Vision | Geometric Pose Estimation | C++ & OpenCV**

## Project Overview

This project presents a monocular camera pose estimation prototype based on local image features and geometric 2D–3D correspondences.

The implemented pipeline combines camera calibration, Scale-Invariant Feature Transform (SIFT), descriptor matching, feature stability analysis and Perspective-n-Point (PnP) pose estimation to estimate the position and orientation of a calibrated camera relative to a planar reference target.

The project investigates how visual feature extraction, correspondence quality and camera geometry contribute to monocular pose estimation.

| Category | Details |
| --- | --- |
| Project Type | Academic Engineering Project |
| Technical Domain | Computer Vision, Geometric Pose Estimation |
| Programming Language | C++ |
| Computer Vision Framework | OpenCV |
| Feature Extraction | SIFT |
| Feature Matching | Brute-Force L2 Descriptor Matching |
| Pose Estimation | Perspective-n-Point (PnP) |
| Evaluation Environment | Recorded Monocular Video |

## Technical Contributions

- Implementation of a modular computer vision pipeline in C++.
- Reference image feature extraction and descriptor export.
- Camera calibration integration and image undistortion.
- Frame-by-frame SIFT feature extraction and descriptor matching.
- Experimental feature stability analysis across consecutive video frames.
- Generation of planar 2D–3D correspondences for geometric pose estimation.
- Integration of OpenCV's PnP solver for camera rotation and translation estimation.
- Visualization of image features and correspondence diagnostics.

## Methodology

The implemented pipeline consists of three primary stages: reference image preparation, video-based feature matching and geometric pose estimation.

### 1. Camera Calibration and Image Undistortion

Monocular pose estimation requires knowledge of the intrinsic camera parameters and lens distortion characteristics.

The implementation loads the available camera calibration parameters and applies image undistortion to compensate for optical distortion in the recorded video frames.

The intrinsic camera matrix is defined as:

```text
    ⎡ fₓ   0   cₓ ⎤
K = ⎢ 0    fᵧ  cᵧ ⎥
    ⎣ 0    0    1 ⎦
```

Here, fₓ and fᵧ represent the focal lengths in pixel coordinates, while cₓ and cᵧ define the principal point.

These parameters establish the geometric relationship between three-dimensional object coordinates and their corresponding image projections.

### 2. Reference Image Feature Extraction

Scale-Invariant Feature Transform (SIFT) [1] is used to detect distinctive local features within a planar reference image.

SIFT extracts local image features designed to remain invariant to image scale and rotation while providing robustness against moderate viewpoint and illumination changes.

Each detected keypoint is associated with a descriptor that characterizes its local image neighborhood. The extracted keypoints and descriptors are exported for subsequent feature matching and physical point annotation.

<p align="center">
  <img src="docs/assets/sift_result.jpg"
       width="75%"
       alt="SIFT feature extraction on the planar reference target">
</p>

*Figure 1: SIFT keypoints extracted from the reference image using the implemented feature extraction pipeline.*

*Image credit: Carnage from Spider-Man: The Animated Series (1994–1998), based on characters from Marvel Comics. Original reference image retrieved from the [Spider-Man Wiki](https://spiderman.fandom.com/de/wiki/Carnage) [6]. All rights to the original artwork belong to the respective copyright holders. SIFT feature extraction and keypoint visualization were generated as part of this project.*

A selected subset of reference features provides the basis for establishing correspondences between image observations and known planar object coordinates.

### 3. Descriptor Matching

For each recorded video frame, SIFT keypoints and descriptors are extracted and compared against the reference descriptors.

The implementation uses brute-force descriptor matching with the Euclidean distance metric and mutual cross-checking [4].

| Processing Step | Function |
| --- | --- |
| Frame Acquisition | Load consecutive monocular video frames |
| Undistortion | Compensate for camera lens distortion |
| Feature Extraction | Detect SIFT keypoints and compute descriptors |
| Descriptor Matching | Associate reference features with observed image features |
| Cross-Checking | Retain mutually consistent descriptor matches |
| Correspondence Visualization | Inspect matched image locations |

The resulting feature matches provide candidate image observations for the subsequent pose estimation stage.

### 4. Feature Stability Analysis

Reliable geometric pose estimation depends on the quality and consistency of the available feature correspondences.

A separate experimental stage analyzes the spatial variation of matched feature positions across recorded video frames.

Reference features are ranked according to the observed spread of their matched pixel coordinates.

<table>
  <tr>
    <th width="50%">Initial Feature Selection</th>
    <th width="50%">Selection After Variance Analysis</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/assets/selected_keypoints.jpg"
           width="100%"
           alt="Initially selected reference keypoints">
    </td>
    <td align="center">
      <img src="docs/assets/selected_keypoints_after_variance.jpg"
           width="100%"
           alt="Reference keypoints selected after variance analysis">
    </td>
  </tr>
</table>

*Figure 2: Reference feature selection before and after the experimental variance-based analysis.*

*Image credit: Original Carnage artwork from Spider-Man: The Animated Series (1994–1998), retrieved from the [Spider-Man Wiki](https://spiderman.fandom.com/de/wiki/Carnage) [6]. All rights to the underlying artwork belong to the respective copyright holders. Feature selection, variance analysis and keypoint overlays were generated as part of this project.*

This experiment investigates feature behavior across multiple observations. Pixel-coordinate variance is influenced by camera motion and viewpoint changes and therefore does not independently establish descriptor reliability or geometric accuracy.

### 5. Perspective-n-Point Pose Estimation

The Perspective-n-Point (PnP) problem estimates the transformation between an object coordinate system and a calibrated camera coordinate system using known 3D object points and their corresponding 2D image projections.

The underlying geometric relationship follows the pinhole camera model, in which three-dimensional points are projected onto a two-dimensional image plane.

<p align="center">
  <img src="docs/assets/Central_Projection_Idealised_Camera_Model.png"
       width="85%"
       alt="Central projection and idealized pinhole camera geometry">
</p>

*Figure 3: Central projection and geometric representation of an idealized camera model.*

*Image credit: Olaf Peters (OlafTheScientist), 2020, [Central Projection – Idealised Camera Model](https://commons.wikimedia.org/wiki/File:Central_Projection_Idealised_Camera_Model.png), Wikimedia Commons [5]. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Reproduced without modification.*

For a planar reference target, the object points are represented as:

**X = [X, Y, 0]ᵀ**

The ideal undistorted perspective projection model is defined as:

**s · u = K(RX + t)**

| Parameter | Description |
| --- | --- |
| X | Three-dimensional object point |
| u | Homogeneous image coordinates |
| K | Intrinsic camera matrix |
| R | Rotation from the object frame to the camera frame |
| t | Translation from the object frame to the camera frame |
| s | Homogeneous scale factor |

The implementation uses OpenCV's `solvePnP` function [2] to estimate the rotation and translation parameters from the available correspondences.

The estimated rotation vector can be converted into a rotation matrix using the Rodrigues transformation.

The camera center expressed in the object coordinate system is obtained as:

**C = −Rᵀt**

This transformation expresses the estimated camera position relative to the planar reference target.

## Experimental Demonstration

The prototype was evaluated using recorded monocular video sequences and a planar reference image.

The available experimental material includes:

- Camera calibration parameters.
- Extracted reference keypoints and descriptors.
- Feature selection visualizations.
- Recorded input and demonstration videos.
- Image correspondence diagnostics.
- Estimated rotation and translation vectors.

The experimental implementation demonstrates the integration of local visual features, descriptor matching and geometric camera pose estimation within a modular C++ computer vision pipeline.

The evaluation focuses on implementation behavior and visual inspection rather than quantitative pose accuracy.

## Engineering Findings and Limitations

The project highlights the importance of maintaining consistent feature identities throughout the pose estimation pipeline.

Each matched image feature must correspond to the correct physical point in the object coordinate system. Incorrect associations can produce geometrically inconsistent pose estimates even when individual descriptor matches appear plausible.

The archived implementation contains a correspondence indexing mismatch and inconsistent distortion handling in the pose estimation stage. These issues limit the reliability of the generated pose estimates.

Furthermore, no independent ground-truth camera trajectory or systematic reprojection-error evaluation is available.

Consequently, the repository represents an experimental computer vision prototype rather than a quantitatively validated pose estimation system.

Potential extensions include:

- Consistent reference feature and object point indexing.
- RANSAC-based correspondence filtering using `solvePnPRansac`.
- Systematic reprojection-error analysis.
- Comparison against ground-truth camera poses.
- Evaluation under varying illumination, viewing angles and partial occlusion.

## Repository Structure

| Path | Description |
| --- | --- |
| `Homework3/preprocessing/` | Reference image feature extraction and descriptor export |
| `Homework3/siftMatching/` | Video-based feature matching and stability analysis |
| `Homework3/poseEstimate/` | Planar 2D–3D correspondence processing and pose estimation |
| `Homework3/CameraStuff/` | Camera calibration data and supporting utilities |
| `Homework3/data/` | Reference images and experimental input data |
| `Homework3/Makefile` | Build configuration |
| `docs/assets/` | Technical illustrations and experimental visualizations |

## Build and Execution

### Dependencies

- C++
- G++
- OpenCV
- Make
- pkg-config

The project uses a Makefile-based build configuration.

From the repository root:

```bash
cd Homework3
make
```

The Makefile defines separate executable targets for reference preparation, feature matching and pose estimation.

The archived implementation contains machine-specific paths for input videos, reference images and calibration files. These paths must be adapted to the local execution environment before running the individual pipeline stages.

The repository preserves the original academic implementation and experimental workflow.

## Academic Context

| Category | Details |
| --- | --- |
| Program | Robotics Engineering |
| Institution | UAS Technikum Wien |
| Location | Vienna, Austria |
| Project Type | Academic Engineering Project |
| Technical Areas | Computer Vision, Camera Geometry, Feature Extraction and Geometric Pose Estimation |

## References

[1] Lowe, D. G. (2004). Distinctive Image Features from Scale-Invariant Keypoints. *International Journal of Computer Vision*, 60, 91–110.  
[Original Publication](https://doi.org/10.1023/B:VISI.0000029664.99615.94)

[2] OpenCV. Perspective-n-Point Pose Computation.  
[OpenCV Documentation](https://docs.opencv.org/4.x/d5/d1f/calib3d_solvePnP.html)

[3] OpenCV. Introduction to SIFT.  
[OpenCV Documentation](https://docs.opencv.org/4.x/da/df5/tutorial_py_sift_intro.html)

[4] OpenCV. Feature Matching.  
[OpenCV Documentation](https://docs.opencv.org/4.x/dc/dc3/tutorial_py_matcher.html)

[5] Peters, O. (2020). Central Projection – Idealised Camera Model. Wikimedia Commons.  
[Original Illustration](https://commons.wikimedia.org/wiki/File:Central_Projection_Idealised_Camera_Model.png) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[6] Spider-Man: The Animated Series (1994–1998). Carnage character imagery.  
[Image Source – Spider-Man Wiki](https://spiderman.fandom.com/de/wiki/Carnage)

## Acknowledgements

This project uses [OpenCV](https://github.com/opencv/opencv) for camera calibration, image undistortion, SIFT feature extraction, descriptor matching and geometric pose estimation.

## Third-Party Material and Copyright

The camera projection illustration by Olaf Peters is third-party material licensed under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).

The Carnage reference imagery originates from Spider-Man: The Animated Series (1994–1998) and was used as experimental input for computer vision processing.

The original Spider-Man artwork, characters and associated intellectual property belong to their respective copyright holders.

The SIFT feature extraction, feature selection, variance analysis and corresponding visual overlays were generated as part of this academic engineering project.

No ownership of the underlying third-party artwork is claimed. Any license applicable to the source code in this repository does not extend to third-party copyrighted material.
