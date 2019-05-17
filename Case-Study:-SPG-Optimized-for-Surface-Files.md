> **NOTES:**
>   *  This case study was built for **_spg_v5_**
>   *  This case study was built as an optimized version of **_spg_v4_**
>   *  Follow this case study for any applications in which the input geometry consists of a surface file (.STL, .OBJ)
>   *  For best results, operate on (import/export) .OBJ files
>   *  The following guide was developed and has only been tested for **Houdini 17**
>   *  The following guide expects user familiarity with **Houdini**

---

## Process

0.  **Open spg_v5.hipnc using any Houdini 17 version**
    1.  The **spg** network has been set to **update manually**
        *   We highly recommend that this option is conserved by the user
        *   Certain operations in the network can highjack the computer's RAM (depending on the input model)


1.  **Repeat steps 1-6 of the _Case Study: Cruciforms for Biaxial Planar Mechanical Testing_ [guide](https://github.com/pd3d/spg/wiki/Case-Study:-Cruciforms-for-Biaxial-Planar-Mechanical-Testing)**
    *  The _spg_v5.hipnc_ network looks almost identical to that of its predecessor
    *  The _spg_v5.hipnc_ network relies on surface normal inversion and merging as opposed to voxel-based volumes and boolean operations

2.  **Tune Speckles Polygon Count**
    *  Instead of converting the speckles into a voxel-based volume, the program uses them as surfaces
    *  The **PolyReduce** node can reduce the number of polygons describing speckles' mesh by percentage and quality
    *  The polygon reduction can be mediated to ensure the preservation of important features
    *  More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/polyreduce.html)

![Polygon Reduction Spheres](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_opt_polyreduce_spheres.PNG)

3.  **Reverse Normals**
    *  The program calculates the inverse normals of the speckles' surface to generate corresponding cavities in the original mesh
    *  The **Reverse** node can invert the normals of any surface mesh
    *  More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/reverse.html)

![Spheres Normal Reversal](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_opt_reverse_spheres.PNG)

4.  **Merge**
    *  Rather than subtracting volumes, the program combines the original surface mesh with the inverted normals of the generated speckles
    *  The **Merge** node can combine all input surfaces in one
    *  More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/merge.html)

![Merge](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_opt_merge.PNG)

4.  **Export**
    *  Export resulting geometries using the **File** node in the _write files_ configuration
    *  More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/file.html)
    *  We recommend exporting files as .OBJ
    *  We recommend that any additional file extension conversions be performed using third-party applications such as [MeshLab](http://www.meshlab.net/)

---

## Comparison

*   **File Size**
    *  2X to 10X reduction in file size

![File Size spg_v4](https://github.com/pd3d/spg/blob/master/media/file_size_comparison.PNG)

![File Size spg_v5](https://github.com/pd3d/spg/blob/master/media/file_size_comparison_opt.PNG)