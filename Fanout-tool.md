# [TODO] fanout tool for BGA footprints

## Step-by-step

- Add necessary attributes to the footprint, either in the .fp file or in the instance in the pcb layout.

  Required attributes are:
  - ```fanout_style``` (enumerated, for valid values see below),
  - ```number_of_columns``` (integer),
  - ```number_of_rows``` (integer),
  - ```pad_diameter``` (double),
  - ```pad_clearance``` (double),
  - ```pad_soldermask_clearance``` (double),
  - ```courtyard_length``` (double),
  - ```courtyard_width``` (double).