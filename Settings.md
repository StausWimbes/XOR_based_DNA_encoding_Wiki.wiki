## MaxStrandLength

This setting defines the maximum amount of nucleotides a strand created by the `encode` function can contain. It also controls how many bytes of data will be stored in each strand. The smallest allowed value for `MaxStrandLength` is `87` which would mean each strand only contains one byte of data. If you try to set `MaxStrandLength` to anything lower than `87` it will stay at whatever value it is currently at.

## XorSize

The `XorSize` setting determines how many strands will be used to create one xor strand. The smallest allowed value for `XorSize` is `2`. If you try to set `XorSize` to anything lower than `2` it will stay at whatever value it is currently at.

## XorStep

The `XorStep` setting controls how large the gap between the starting strands of two xor operations is. For example if the previous xor operation started at the strand with index `14` then the next xor operation will start at the strand with index `14 + XorStep`. For more information on how the xor operation works look here (TODO: add link). The smallest allowed value for `XorStep` is `1`. If you try to set `XorStep` to anything lower than `1` it will stay at whatever value it is currently at.