> **NOTES:**
>   *  This case study was built for **_spg_v4_**
>   *  An optimized version of this case study, relying on **_spg_v5_**, can be found [here]
(https://github.com/pd3d/spg/wiki/Case-Study:-SPG-Optimized-for-Surface-Files)
>   *  The following guide was developed and has only been tested for **Houdini 17**
>   *  The following guide expects user familiarity with **Houdini**

---

## Introduction

To understand the usage of the SPG, we are supplying an example called **cruciform**. The cruciform geometry is used in biaxial-planar mechanical characterization experiments.

The following steps will guide users through the **spg** using the **cruciform** example:

---

## Process

0.  **Open spg_v4.hipnc using any Houdini 17 version**
    1.  The **spg** network has been set to **update manually**
        *   We highly recommend that this option is conserved by the user
        *   Certain operations in the network can highjack the computer's RAM (depending on the input model)

1.  **Use _import_geometry_ node to load the cruciform file**
    1.  The default cruciform file path and name are:
        ```
        $HIP/cruciform/w25r12.5.stl
        ```
        > **NOTES:**
        >   *  The **$HIP** prefix is used by **Houdini** to point to the program's main directory
        >   *  Other geometry extensions, such as .OBJ may be supported... but have not been tested...
        >   *  If you DO NOT see the geometry, remember to press `Ctrl + M`
        
![Import Geometry](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_import.PNG)   

2.  **Transform Input Geometry**
    
    This node was created for OCD freaks. Use its `Move Centroid to Origin` button to center the input geometry
    
3.  **Convert Input Geometry from a Surface Mesh to a Voxel-based Volume (Voxelization)**
    *   The **VDB from Polygons** node converts the input geometry, tipically in a surface mesh form (.STL, .OBJ), into a voxel-based volume
    *   The process uses [VDB standards](https://www.openvdb.org/about/)
    *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/vdbfrompolygons.html)
    
    > **NOTE:** The performance of the entire program relies heavily on the **voxel size** parameter specified here. The smaller the size, the higher the resolution, and the longer the wait!
    
![Voxelize Input Geometry](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_voxelize.PNG)

4.  **Erode Volume**
    *   In order to generate speckles embedded within the volume, without intersecting with its surfaces _(a)_, an enclosed, scaled-down variant _(b)_ of the original volume must be created
    *   The **VDB Reshape SDF** node generates the new embedded volume by _eroding_ the outermost voxels composing the original volume
    *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/vdbreshapesdf.html)

![Eroding Volume](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_erode.PNG)

5.  **Generating Random Point Cloud with Eroded Volume**
    *   In order to generate speckles in a random pattern, we must divide the eroded volume into a point cloud
    *   The **Points from Volume** node discretizes the eroded volume into evenly (or randomly) spaced points
    *   Proper strain tracking requires a random distribution or makers, points, or speckles
    *   The resulting point cloud acts a reference for the placement of the solid body that represents the speckle
    *   Several parameters within the **Points from Volume** node can be modified to modify the randomization of the speckles
    *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/pointsfromvolume.html) 

![Eroding Volume](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_randpoints.PNG)

6.  **Generating and Distributing Speckles**
    *   Generating speckles requires the use of a geometry primitive like a sphere (others could be used)
    *   The **Copy Stamp** node replicates the generated sphere over each point generated previously
    *   More information about the sphere node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/sphere.html)
    *   More information about the copy node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/copy.html) 

![Eroding Volume](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_spheres_multiview.PNG)

7.  **Convert Speckles to Voxel-based Volumes**
    *   Speckles must be converted to volumes in order to perform boolean operations
    *   The **VDB from Polygons** node converts the input geometry, tipically in a surface mesh form (.STL, .OBJ), into a voxel-based volume
    *   The process uses [VDB standards](https://www.openvdb.org/about/)
    *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/vdbfrompolygons.html)

![Eroding Volume](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_voxelspheres_multiview.PNG)

8.  **Combine Volumes**
    *   To create the desired volumetric speckle pattern, the voxel-based speckles will be subtracted from the original voxel-based cruciform
    *   The **VDB Combine** node will be used to complete this boolean operation
    *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/vdbcombine.html)

![Combine Volumes](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_combine.PNG)

9.  **Geometry Conversion**
    *   After performing the combination, two important volumes remain:
        *   Voxel-base Speckles _(direct output of 7.)_
        *   Voxel-base Cruciform wo. Speckles _(direct output of 8.)_

    *   Converting the geometry type (or primitive type) depends on the manufacturing technology (i.e. surface printing, voxel printing):
        *   **Surface Printing** (or standard printing) requires converting volumes to surface files (i.e. .STL, .OBJ)
            *   The **Convert VDB** node transforms the voxel-based volume into a surface mesh
            *   This node must be used on both the voxel-based speckles and cruciform
            *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/convertvdb.html)

        *   **Voxel Printing** requires advanced voxel-based printers and printing software
            *   _To do..._ 

![Spheres Remesh](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_remeshpheres_multiview.PNG)

![Cruciform Remesh](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_remesh.PNG)

    

10.  **Mesh Reduction**
     *   Polygon count reduction trims the size of the output file
     *   The **PolyReduce** node can reduce the number of polygons describing the input mesh by percentage and quality
     *   The polygon reduction can be mediated to ensure the preservation of important features
     *   More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/polyreduce.html)

![Polyreduce 100%](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_polyreduce_100.PNG)

![Polyreduce 25%](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_polyreduce_25.PNG)

![File Size Comparison](https://github.com/pd3d/spg/blob/master/media/file_size_comparison.PNG)   

11.  **Optimization**
     *   Iterative checks on output meshes

12.  **Export**
     *  Export resulting geometries using the **File** node in the _write files_ configuration
     *  More information about the parameters of this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/file.html)
     *  We recommend exporting files as .OBJ
     *  We recommend that any additional file extension conversions be performed using third-party applications such as [MeshLab](http://www.meshlab.net/)

13.  **Printing Demonstration**
     *   **Surface Printing**
         *   The resulting speckle and cruciform meshes were uploaded to [GrabCAD Print](https://grabcad.com/print?locale=en) for evaluation, material selection, slicing, and printing

![Assembly ISO View](https://github.com/pd3d/spg/blob/master/media/cruciform_print_iso_view.PNG)

![Assembly ISO Check](https://github.com/pd3d/spg/blob/master/media/cruciform_print_iso_check.PNG)

![Printed Samples](https://github.com/pd3d/spg/blob/master/media/cruciform_fig_printed.jpg)
    
---

## Discussion
This section was created to expand the explanation/clarification/discussion of several concepts briefly mentioned above

**_(a)_** The importance of _surface intersections_ depends on the output format/extension of the SPG. **IF the program results in surface meshes** (most common), surface intersections will generate errors, holes, inverted normals. **IF the program results in voxels** (most advanced printers), intersections will be handled inherently.
