# [TODO] fanout tool for BGA footprints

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