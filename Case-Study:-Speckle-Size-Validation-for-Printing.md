> **NOTES:**
>   *  This case study was built for **_spg_v5_**
>   *  This case study follows the [Giant Brain Aneurysm](https://github.com/pd3d/spg/wiki/Case-Study:-Giant-Brain-Aneurysm) case
>   *  The following guide was developed and has only been tested for **Houdini 17**
>   *  The following guide expects user familiarity with **Houdini**


---

## Introduction

When dealing with embedded geometries in Houdini, it is easy to lose a sense of dimensionality. While Houdini allows users to create infinitesimal objects, manufacturing technologies have size limitations. To test the model manufacturing feasibility, without committing the printer to the material and time of the actual part, a new validation section has been added to the **_spg_v5_** network.

![Validation Network](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_network.PNG)

---

## Process

0.  **Open spg_v5.hipnc using any Houdini 17 version**
    1.  The **spg** network has been set to **update manually**
        *   We highly recommend that this option is conserved by the user
        *   Certain operations in the network can highjack the computer's RAM (depending on the input model)

1.  **Convert Speckels into Voxel-based Volumes**

![Voxelize Speckles](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_voxelize_speckles.PNG)  

2.  **Subtract Volumes**
    *   Using [VDB Combine](https://www.sidefx.com/docs/houdini/nodes/sop/vdbcombine.html), subtract the voxel-based base 
        geometry (in this case the aneurysm model) and the voxel-based speckles

![Subtract Volumes](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_combine.PNG)

3.  **Slice Viewer**
    * Using the [Volume Slice](https://www.sidefx.com/docs/houdini/nodes/sop/volumeslice.html) and [Merge](https://www.sidefx.com/docs/houdini/nodes/sop/merge.html) nodes, the validation network allows users to visualize cross-sections of the combined voxel-based volumes, for the purpose of inspecting the ratio/proportion between speckles and model thickness (thickness of the aneurysm wall)

![Slice Viewer](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_slice_view.PNG)

> **NOTE:**
> * Visual inspection may be enough for some users, rendering the rest of the guide as **optional**
> * **However**, the need for further resizing of the model outside of Houdini (i.e. scale changes within the printer's slicer) would benefit from the fabrication of a **slice** or **section** of the final model
> * The remaining steps of this guide discuss the fabrication of said **slice** or **segment**

4.  **Cut Slice or Segment**
    * Using the [Switch](https://www.sidefx.com/docs/houdini/nodes/sop/switch.html) node, the user can select the best slice for fabrication
    * Using the [Box](https://www.sidefx.com/docs/houdini/nodes/sop/box.html) node, the user uses the slice as a reference to fabricate a thin box
    * Using the [Transform](https://www.sidefx.com/docs/houdini/nodes/sop/xform.html) node, the user can resize said box to cut as much of the model as needed  

![Slice Cut](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_slice_cut.PNG)

5.  **Cut and Remesh**
    * Using the [Boolean](https://www.sidefx.com/docs/houdini/nodes/sop/boolean.html) node, the program cuts the model using the cut box/plane/slice
    * Two [Boolean](https://www.sidefx.com/docs/houdini/nodes/sop/boolean.html) nodes are used, one for the speckles and one for the base model (in this case, the aneurysm)
    * Using the [Remesh](https://www.sidefx.com/docs/houdini/nodes/sop/remesh.html) node, create an adaptive mesh for both models

![Remesh](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_remesh.PNG)

> **NOTE:**
> * The resultant mesh from the [Boolean](https://www.sidefx.com/docs/houdini/nodes/sop/boolean.html) operation may not be proper for slicing and 3D printing
> * Using the [Remesh](https://www.sidefx.com/docs/houdini/nodes/sop/remesh.html) is highly recommended

![Remesh](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_noremesh.PNG)

6.  **Export Surface Files**

7.  **Visualizing in Printer Slicer**
    * Printer slicers like GrabCAD Print can give the user some preview of the print, but do not necessarily advice the user on the effects of scaling the object
    * For demonstration, three copies of the exported slices were printed (100%, 75%, and 50% scale)

![GrabCAD Print](https://github.com/pd3d/spg/blob/master/media/ane_fig_validation_slicer.PNG)

6.  **Printed Slices**
    * Successful printing of small features heavily relies on the printer's resolution

![Printed](https://github.com/pd3d/spg/blob/master/media/ane_fig_printed_slice.JPG)
![Printed](https://github.com/pd3d/spg/blob/master/media/ane_fig_printed_slice_3.png)
