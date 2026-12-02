# Warrior — 3D Character Modeling & Animation

![Blender](https://img.shields.io/badge/Blender-4.2_LTS-E87D0D?style=for-the-badge&logo=blender&logoColor=white)
![3D Modeling](https://img.shields.io/badge/3D-Character_Modeling-454545?style=for-the-badge)
![Rigify](https://img.shields.io/badge/Rigging-Rigify-454545?style=for-the-badge)

**From raw geometry to a fully articulated 3D character.**

A humanoid warrior developed in Blender, exploring the artistic and technical stages of a 3D character production pipeline — from initial geometry and digital sculpting to texture creation, skeletal rigging and character animation.

## Overview

Warrior is an individual academic project developed for the **Virtual Environment Modeling (MAV)** course, as part of the Bachelor's Degree in Informatics and Multimedia Engineering at the Lisbon School of Engineering (ISEL).

The project explores the development of a humanoid character for interactive 3D environments, combining visual detail, efficient geometry and skeletal animation within a single production workflow.

Each major development stage is preserved in a separate Blender project, allowing the character's evolution to be explored from its initial geometry to its animated representation.

## Character Development Pipeline

```mermaid
flowchart LR
    A[Base Mesh] --> B[High-Poly Sculpt]
    B --> C[Retopology]
    C --> D[UV Mapping]
    D --> E[Texturing]
    E --> F[Rigging]
    F --> G[Animation]
```

### 01 — Base Mesh

The foundation of the character, establishing its silhouette, anatomical proportions and primary geometric structure.

This stage focuses on building the underlying humanoid geometry before introducing more complex surface details.

- Polygonal modeling
- Character proportions and anatomy
- Mesh structure and symmetry
- Character accessories and equipment

<table>
  <tr>
    <td align="center">
      <img src="screenshots/front-view-lowpoly.png" width="700" alt="Warrior base mesh — front orthographic view" />
      <br />
      Base Mesh — Front Orthographic View
    </td>
  </tr>
</table>

### 02 — High-Poly Sculpting

The base geometry is refined through digital sculpting to introduce greater definition, volume and surface complexity.

The high-resolution model serves as the foundation for transferring fine surface details onto a more efficient mesh during the subsequent production stages.

- Digital sculpting
- Multiresolution modeling workflow
- Surface refinement
- Anatomical and equipment detailing

<table>
  <tr>
    <td align="center">
      <img src="screenshots/front-view-highply.png" width="700" alt="High-poly warrior sculpt — front orthographic view" />
      <br />
      High-Poly Sculpt — Front Orthographic View
    </td>
  </tr>
</table>

Close-up views highlighting anatomical musculature, forearm vascularity, facial sculpting and cloth folds:

<table>
  <tr>
    <td align="center">
      <img src="screenshots/highpoly-details1.png" width="420" alt="High-poly sculpt close-up of torso, face and forearm vascularity" />
      <br />
      Torso, Facial &amp; Forearm Detail
    </td>
    <td align="center">
      <img src="screenshots/highpoly-details2.png" width="420" alt="High-poly sculpt back view showing back anatomy and cloth folds" />
      <br />
      Back Anatomy &amp; Cloth Detail
    </td>
  </tr>
</table>

### 03 — Retopology

The detailed character is represented through a lower-density polygonal mesh, balancing visual fidelity with geometric efficiency.

This stage is particularly important for character deformation, animation and potential integration into real-time 3D environments.

- High-poly to low-poly workflow
- Mesh optimization
- Edge flow and topology
- Geometry preparation for rigging

<table>
  <tr>
    <td align="center">
      <img src="screenshots/front-view-retropology.png" width="700" alt="Retopologized low-poly warrior mesh — front orthographic view" />
      <br />
      Retopology — Optimized Low-Poly Mesh
    </td>
  </tr>
</table>

### 04 — UV Mapping & Texturing

The character's geometry is unwrapped into UV coordinates and prepared for texture mapping.

Separate texture sets are provided for the character's skin and props, combining surface color, lighting information and high-frequency geometric detail.

| Texture Map            | Purpose                                                             |
| ---------------------- | ------------------------------------------------------------------- |
| Color Map (CM)         | Defines surface colors and visual appearance.                       |
| Normal Map (NM)        | Reproduces fine surface details without increasing mesh complexity. |
| Ambient Occlusion (AO) | Represents indirect shadowing and occluded surface areas.           |

The repository includes six texture maps:

| Skin          | Props          |
| ------------- | -------------- |
| `SKIN_CM.png` | `PROPS_CM.png` |
| `SKIN_NM.png` | `PROPS_NM.png` |
| `SKIN_AO.png` | `PROPS_AO.png` |

<table>
  <tr>
    <td align="center">
      <img src="screenshots/Maps.png" width="700" alt="Blender shader node setup and UV texture layout" />
      <br />
      Shader Node Setup &amp; UV Texture Layout
    </td>
  </tr>
</table>

### 05 — Rigging & Skinning

A skeletal structure provides the foundation for posing and animating the humanoid character.

Following the Rigify-based workflow introduced in the course, this stage connects character geometry to an animation-oriented control system.

Technical concepts explored include:

- Humanoid armature construction
- Base rig and control rig
- Forward Kinematics (FK)
- Inverse Kinematics (IK)
- Skinning and vertex groups
- Weight painting and mesh deformation
- Character posing

<table>
  <tr>
    <td align="center">
      <img src="screenshots/rigging.png" width="600" alt="Warrior character with Rigify armature and control rig" />
      <br />
      Rigify Armature &amp; Control Rig
    </td>
  </tr>
</table>

### 06 — Character Animation

The final stage explores character movement through skeletal animation and keyframe-based techniques.

The animation module focuses on three fundamental actions commonly used in interactive 3D environments:

| Animation | Description                                            |
| --------- | ------------------------------------------------------ |
| Idle      | Stationary movement and subtle changes in posture.     |
| Walk      | Coordinated locomotion with alternating limb movement. |
| Run       | Faster and more dynamic character locomotion.          |

The workflow introduces pose creation, keyframe interpolation, animation timing and cyclic motion.

The animation directory also includes a video demonstration of the project.

<table>
  <tr>
    <td align="center">
      <img src="screenshots/animation.gif" width="700" alt="Warrior character locomotion animation in Blender" />
      <br />
      Character Locomotion Animation
    </td>
  </tr>
</table>

## Repository Structure

```text
warrior-modeling/
│
├── Pasta A - Modelação/
│   ├── BaseMesh.blend
│   ├── HighPolyMesh.blend
│   └── RetopologyMesh.blend
│
├── Pasta B - Texturização/
│   ├── CM_Textures/
│   │   └── textures/
│   │       ├── PROPS_AO.png
│   │       ├── PROPS_CM.png
│   │       ├── PROPS_NM.png
│   │       ├── SKIN_AO.png
│   │       ├── SKIN_CM.png
│   │       └── SKIN_NM.png
│   ├── Front View.png
│   └── UVTexMap.blend
│
├── Pasta C - Armação e Animação/
│   ├── Rigging.blend
│   ├── Animating.blend
│   └── VD89.avi
│
├── screenshots/
│   ├── front-view-lowpoly.png
│   ├── front-view-highply.png
│   ├── highpoly-details1.png
│   ├── highpoly-details2.png
│   ├── front-view-retropology.png
│   ├── Maps.png
│   ├── rigging.png
│   ├── animation.avi
│   ├── animation.gif
│   └── animation.mp4
│
├── .gitattributes
└── README.md
```

The original directory names have been preserved to reflect the organization of the academic project.

## Tools & Technologies

| Technology      | Application                                            |
| --------------- | ------------------------------------------------------ |
| Blender 4.2 LTS | Character modeling, sculpting, texturing and animation |
| Rigify          | Humanoid rig generation and animation controls         |
| Multiresolution | High-resolution sculpting workflow                     |
| UV Editing      | Texture coordinate generation                          |
| Texture Baking  | Surface detail representation                          |
| Weight Painting | Skeletal deformation control                           |
| Git LFS         | Large Blender project file management                  |

## Getting Started

### Requirements

- [Blender](https://www.blender.org/download/) — version 4.2 LTS recommended
- [Git](https://git-scm.com/)
- [Git LFS](https://git-lfs.com/)
- Rigify add-on for working with the character rig

### Clone the Repository

The Blender project files are managed using Git Large File Storage (LFS).

```bash
git lfs install
git clone https://github.com/SimaoFRodrigues/warrior-modeling.git
cd warrior-modeling
git lfs pull
```

### Explore the Project

Open Blender and navigate to **File → Open**.

Select the project file corresponding to the development stage you wish to explore:

| Project File           | Development Stage                         |
| ---------------------- | ----------------------------------------- |
| `BaseMesh.blend`       | Initial character geometry                |
| `HighPolyMesh.blend`   | High-resolution sculpting                 |
| `RetopologyMesh.blend` | Optimized character topology              |
| `UVTexMap.blend`       | UV mapping and texturing                  |
| `Rigging.blend`        | Skeletal structure and character controls |
| `Animating.blend`      | Character animation                       |

If external textures are missing, use Blender's **File → External Data → Find Missing Files** and select the corresponding texture directory.

## Technical & Artistic Takeaways

This project brings together several disciplines involved in digital character production:

- Understanding the relationship between visual fidelity and computational cost.
- Developing geometry with deformation and animation in mind.
- Transferring high-resolution surface information into texture maps.
- Connecting skeletal structures to character geometry.
- Understanding movement through poses, timing and interpolation.
- Organizing a multi-stage 3D production workflow.

Rather than treating modeling, texturing and animation as isolated processes, the project explores how each stage contributes to the development of a functional digital character.

## Academic Context

|              |                                              |
| ------------ | -------------------------------------------- |
| Institution  | Lisbon School of Engineering — ISEL          |
| Degree       | Informatics and Multimedia Engineering       |
| Course       | Virtual Environment Modeling (MAV)           |
| Project Type | Individual Academic Project                  |
| Field        | 3D Computer Graphics & Character Development |

## Author

**Simão Rodrigues**

[![GitHub](https://img.shields.io/badge/GitHub-SimaoFRodrigues-181717?style=for-the-badge&logo=github)](https://github.com/SimaoFRodrigues)

## Acknowledgments

Developed within the academic framework of the Virtual Environment Modeling course at ISEL, following the character modeling, sculpting, rigging and animation methodologies introduced throughout the course by Professor Hugo Cordeiro.

---

<p align="center">
  <sub>Modeling · Sculpting · Texturing · Rigging · Animation</sub>
</p>
