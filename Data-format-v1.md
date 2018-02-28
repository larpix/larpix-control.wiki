We've gone back and forth on ideas for packet storage. Here's my proposed specification based on conversations with Dan. It uses HDF5, which is a somewhat-restrictive choice, but it's more flexible and portable than ROOT (and less crash-y), yet easier to work with than a custom binary format. It also has room for metadata so files can be self-descriptive.

## File layout

One file per run. The exact meaning of what constitutes a "run" is not part of the specification.

In HDF5, the basic units are the "group" (aka directory) and "dataset" (aka data table/array). Both groups and datasets can also have attributes (aka dict, mapping strings to strings, ints, or other simple types).

Each file has a ``/DAQ`` group and an ``/analysis`` group. The contents of ``/DAQ`` are laid out in this specification. The contents of ``/analysis`` are analysis-specific.

### Summary of layout
```
- / (root group)
  - /DAQ
    - /DAQ/packets
      - /DAQ/packets/chain_x (packet data)
      - /DAQ/log/chain_x (communications log data)
      - /DAQ/config/chain_x
        - /DAQ/config/chain_x/chip_y (configuration registers)
  - /analysis
```
Comment: not sure if chain (aka daisy chain) is the right way to split up this data

## Dataset and group specifications

## / (root group)

Attributes:
```
"format version": 1
"creation timestamp": 15.......000 [the UNIX timestamp as an 8-byte unsigned integer]
"message": "A message describing the data in here"
```

## /DAQ

Attributes:
```
"larpix-control version": "x.y.z"
```

## /packets/chain_x (packet data)

Dataset type: 8-byte unsigned integer
Shape: (x,) [1-dimensional, extendable length, ``maxshape=(None,)``]

- ``/`` (the root group)
  - attributes: ``{'format version': '1', 'larpix-control version': 'x.y.z', 'save-timestamp': '<the ISO-8601 timestamp>'}``
- ``/runlist`` (a dataset in the root group)
  - attributes: ``{'_message': 'long-form description of file contents'}``
  - 2D dataset of "strings of length 50" (shape = ``(num_dsets, 4)``)
  - Each row corresponds to a dataset in ``/packets`` and in ``/configs``.
  - Row structure: ``['start time', 'end time', 'dataset-name', 'short message']``
- ``/packets/<dataset-name>`` (a dataset in the ``/packets`` group)
  - attributes: ``{'message': 'long-form description of this group of packets'}``
  - 1D dataset of "bytes of length 8" (shape = ``(num_packets,)``
  - Each row is one packet received from the LArPix FPGA, structured according to the FPGA interface in this repository
- ``/configs/<dataset-name>`` (a dataset in the ``/configs`` group whose name matches one in ``/packets``)
  - attributes: ``{'message': 'long-form description of the chips' configurations'}``
  - 1D dataset of "bytes of length 64" (shape = ``(num_chips,)``)
  - Structure: ``dset[i][0]`` gives the chip ID number, and ``dset[i][1:]`` gives the contents of the configuration register

### Storage efficiency

Assuming no compression, here's one possible scenario:

- ``/packets``: 30 datasets, each with 100,000 packets: 24MB
- ``/configs``: 30 datasets, each with configurations for 256 chips: 49kB = 0.049MB
- ``/runlists``: 30 rows, one for each dataset: 6kB = 0.006MB

The total of 24.055MB (plus ~2kB for attributes) is dominated by the packet data, as it should be. And it is compressed enough that it could be emailed as an attachment. Note that the max rate of packets is 10kHz per board (taking into account dropped packets) so this file could be though of as reading at the maximum rate for 10 seconds for 30 full daisy chains, aka 7680 chips or 245k pixel channels, aka 1/4 of the near detector's 1,000,000 pixels.