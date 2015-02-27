#Data organization and layout.

SAFS deploys a Linux filesystem on each SSD. For an SAFS file, there is a native file in the Linux filesystem on each SSD. To map data in a SAFS file to SSDs, SAFS first splits the file into blocks of the user-defined size and map each block to a particular SSD and a particular location in the native file on the SSD.

The [data organization](http://www.cs.jhu.edu/~zhengda/libsafs/SAFS_file_layout.png).

The details of SAFS design is described in the [paper](http://dl.acm.org/citation.cfm?id=2503225) published in SuperComputing'13.