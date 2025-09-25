# Breakout and Fanout tools for BGA footprints

Definitions:

- Breakout:

     The combination of fanouts and escape traces,
     which allow routing out of the BGA pad array to the perimeter of the device
     prior to general routing of the PCB.

- Fanout Pattern:

     When adding fanouts to the BGA, enabling routing on the inner
     layer, the pattern may vary considerably depending on the layer
     stackup, via model, and pin density. The pattern may range from
     simple quadrant-matrix to a set of complex alternating
     arrangements. Using the appropriate fanout patttern will make a
     significant difference on the success of breakouk and routing
     of the BGA.

## Step-by-step

> [!NOTE]
> Add necessary attributes to the footprint, either in the .fp file or in the instance in the pcb layout.
>
>  Required attributes are:
>  - ```fanout_style``` (enumerated),
>
>    Valid values for ```fanout_style``` are:
>    - ```FANOUT_THROUGH_VIA_IN_PAD```, puts a via in every pad that is found in the footprint.
       Checks preventing via annulus overlapping the pad are done.
       The via is not tented.
>    - ```FANOUT_BLIND_VIA_IN_PAD``` (not yet implemented),
>    - ```FANOUT_MICRO_VIA_IN_PAD``` (not yet implemented),
>    - ```FANOUT_QUADRANT_DOG_BONE_THROUGH_VIA``` (not yet implemented),
>    - ```FANOUT_QUADRANT_DOG_BONE_BLIND_VIA``` (not yet implemented),
>    - ```FANOUT_QUADRANT_DOG_BONE_MICRO_VIA``` (not yet implemented).
>
>  - ```number_of_columns``` (integer),
>  - ```number_of_rows``` (integer),
>  - ```pad_diameter``` (double),
>  - ```pad_clearance``` (double),
>  - ```pad_soldermask_clearance``` (double),
>  - ```courtyard_length``` (double),
>  - ```courtyard_width``` (double).

> [!WARNING]
> Save your work, or make a back-up copy before.

Invoke the fanout tool with:

```:Fanout(U1)```