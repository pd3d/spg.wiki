> **NOTES:**
>   *  This case study was built for **_spg_v5_**
>   *  The following guide was developed and has only been tested for **Houdini 17**
>   *  The following guide expects user familiarity with **Houdini**

---

## Introduction

<p align="justify">Brain aneurysms have a prevalence rate of 3-5% in the general population having an overall rupture risk of 1.2% within 5 years from diagnosis. According to the Brain Aneurysm Foundation, there are more than three brain aneurysm ruptures every hour across the United States and approximately half a million deaths worldwide each year [1].</p>

<p align="justify">In the present study, we leverage magnetic resonance imaging (MRI) to perform 4D (i.e. three-dimensional and time-resolved) flow measurements in a [3D-printed, rigid] giant brain aneurysm, aiming at investigating the volumetric velocity and pressure fields under a physiological cardiac waveform. The use of a rigid geometry is a widespread computational and experimental practice [and limitation] given the lack of sufficient in vivo data on patient-specific vessel wall constitutive properties [1].</p>

<p align="justify">Our team aims to overcome these limitations by providing researchers with high-fidelity 3D-printed models. High-fidelity models feature mechanical behaviors that approximate human tissue mechanics. These behaviors can be achieved by leveraging the most advanced additive manufacturing systems, like the Stratasys PolyJet J750.</p>

<p align="justify">In addition to realistic properties, additive manufacturing can be used to enhanced the mechanical characterization process itself. Rather than adapting the model for the placement of surface sensors [1], speckle patterns can be embedded along the model's surface and across its thickness. These patterns can then be used for optical strain tracking!</p>

<p align="justify">The following tutorial describes this process...</p>

---

## Process

0.  **Open spg_v5.hipnc using any Houdini 17 version**
    1.  The **spg** network has been set to **update manually**
        *   We highly recommend that this option is conserved by the user
        *   Certain operations in the network can highjack the computer's RAM (depending on the input model)

1.  **Import Geometry**
    *   Use **File** node set to _read files_
    *   Import the file named **_ane_mesh.stl_**

![Import Geometry](https://github.com/pd3d/spg/blob/master/media/ane_fig_import.PNG)  

2.  **Convert Input Geometry into Voxel-based Volume**

![Voxelize Geometry](https://github.com/pd3d/spg/blob/master/media/ane_fig_voxel.PNG)

3.  **Erode Voxel-based Volume**

![Erode Volume](https://github.com/pd3d/spg/blob/master/media/ane_fig_erodevoxel.PNG)

4.  **Generate Speckles**
    *   Generate reference, randomly distributed points using **Points from Volume**
    *   Use **Sphere** as a mesh primitive to generate speckles
    *   Use **Copy Stamp** to propagate sphere primitives to each point reference location

![Generate Speckles](https://github.com/pd3d/spg/blob/master/media/ane_fig_spheres.PNG)

5.  **Reduce Speckle Polygon Count**
    *   Polygon count reduction is optional but recommended
    *   Polygon count reduction can decrease the output file size [significantly](https://github.com/pd3d/spg/wiki/Case-Study:-SPG-Optimized-for-Surface-Files)

![Reduce Polygon Count](https://github.com/pd3d/spg/blob/master/media/ane_fig_spheres_reduce.PNG)

6.  **Reverse Speckle Normals**

![Reverse Normals](https://github.com/pd3d/spg/blob/master/media/ane_fig_spheres_reverse.PNG)

7.  **Merge Meshes**
    *   Use the merge node to combine the input geometry and the inverted normals of the speckles

![Merge](https://github.com/pd3d/spg/blob/master/media/ane_fig_spheres_merge.PNG)

8.  **Export Surface Files**

---

## References

[1] Amili O, Schiavazzi D, Moen S, Jagadeesan B, Van de Moortele P-F, Coletti F (2018) Hemodynamics in a giant intracranial aneurysm characterized by in vitro 4D flow MRI. PLoS ONE 13(1): e0188323. [https://doi.org/10.1371/journal.pone.0188323](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0188323)