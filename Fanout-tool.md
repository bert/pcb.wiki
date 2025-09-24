# [TODO] fanout tool for BGA footprints

## Step-by-step

- Add necessary attributes to the footprint, either in the .fp file or in the instance in the pcb layout.

  Required attributes are:
  - <b>"fanout_style"</b> (enumerated, for valid values see below),
  - <b>"number_of_columns"",/b> (integer),
  - <b>"number_of_rows"</b> (integer),
  - <b>"pad_diameter"</b> (double),
  - <b>"pad_clearance"</b> (double),
  - <b>"pad_soldermask_clearance"</b> (double),
  - <b>"courtyard_length"</b> (double),
  - <b>"courtyard_width"</b> (double).