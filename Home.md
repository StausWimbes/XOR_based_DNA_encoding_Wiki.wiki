This Code is an implementation of the xor based DNA Encoding created by Bornholt et al..
Link to paper: https://dl.acm.org/doi/10.1145/2872362.2872397

The Encoding works by turning any kind of binary input data and a key into multiple strands of DNA. Each strand has a maximum length that is based on the amount of bytes that are stored per strand.
The Decoding then takes multiple strands of DNA and a key as input and tries to decode them into the original data. To do that it tries to recreate missing or corrupted data using the xor strands that were also created in the Encoding phase.



# How to build/install

## Linux
### C++
Build project: `cmake -B ./cmake-build/ && cmake --build ./cmake-build/`  
Run tests: `./cmake-build/bin/xor_code_tests`  
Run example: `cd cmake-build/bin/ && ./xor_code_run && cd ../..`  

### Python
Install package: `python -m pip install .`  
Run tests: `python -m pytest python/`  
Run example: `python python/examples/main.py`  
Usage without installation: Copy `cmake-build/lib/xor_code_python.cpython-310-x86_64-linux-gnu.so` next to Python files  


## Windows
### C++
Build project: `cmake -B .\cmake-build\; cmake --build .\cmake-build\`  
Run tests: `start .\cmake-build\bin\xor_code_tests.exe`  
Run example: `start .\cmake-build\bin\xor_code_run.exe`  

### Python
Install package: `python -m pip install .`  
Run tests: `python -m pytest .\python\`  
Run example: `python .\python/examples\main.py`  
Usage without installation: Copy `cmake-build/lib/xor_code_python.cp310-win_amd64.pyd` next to Python files  



# How to use

## C++

To use the encode function first include `encode.h` in your file. You can then call `xorCode::encode`. There are three ways to call the function. First you can call it with a `std::string` as key and a `std::istream` to supply the data. The second way is to just provide a filePath as `std::string`. The name of the file will then be used as the key and the content of the file will be used as the data. The third way is to provide a `std::string` as key and a `std::vector<uint8_t>` as data. All versions of the function return a `std::vector` of strands where each strand is represented as a `std::vector` of nucleotides and each nucleotide is represented as an integer (A: 0, C: 1, G: 2, T: 3).

To use the decode funtion first include `decode.h` in your project. You can then call `xorCode::decode`. The function needs two arguments. The first is the key as `std::string` and the second is a `std::vector` of strands where each strand is represented as a `std::vector` of nucleotides and each nucleotide is represented as an integer (A: 0, C: 1, G: 2, T: 3). The function then returns a `std::vector` of `std::uint8_t` representing the data that was encoded in the strands.


## Python

To use the encode function first import `xor_code_python` in your file. You can then call `xor_code_python.encode`. The function needs two arguments. The first is the key as a `string` and the second is a numpy boolean array representing the individual bits of data. The function then returns a `list` of strands where each strand is represented as a `string` of nucleotides and each nucleotide is represented as one of the characters `'A', 'C', 'G', 'T'`.

To use the decode function first import `xor_code_python` in your file. You can then call `xor_code_python.decode`. The function needs two arguments. The first is the key as a `string` and the second is a `list` of strands where each strand is represented as a `string` of nucleotides and each nucleotide is represented as one of the characters `'A', 'C', 'G', 'T'`. The function then returns a numpy boolean array representing the individual bits of the decoded data.



# Settings

The code includes functions that can change the following settings:


## MaxStrandLength

* C++: `getMaxStrandLength()` and `setMaxStrandLength(length)`
* Python: `get_max_strand_length()` and `set_max_strand_length(length)`

This setting defines the maximum amount of nucleotides a strand created by the `encode` function can contain. It also controls how many bytes of data will be stored in each strand. The smallest allowed value for `MaxStrandLength` is `87` which would mean each strand only contains one byte of data. If you try to set `MaxStrandLength` to anything lower than `87` it will stay at whatever value it is currently at.


## XorSize

* C++: `getXorSize()` and `setXorSize(size)`
* Python: `get_xor_size()` and `set_xor_size(size)`

The `XorSize` setting determines how many strands will be used to create one xor strand. The smallest allowed value for `XorSize` is `2`. If you try to set `XorSize` to anything lower than `2` it will stay at whatever value it is currently at.


## XorStep

* C++: `getXorStep()` and `setXorStep(step)`
* Python: `get_xor_step()` and `set_xor_step(step)`

The `XorStep` setting controls how large the gap between the starting strands of two xor operations is. For example if the previous xor operation started at the strand with index `14` then the next xor operation will start at the strand with index `14 + XorStep`. For more information on how the xor operation works look here (TODO: add link). The smallest allowed value for `XorStep` is `1`. If you try to set `XorStep` to anything lower than `1` it will stay at whatever value it is currently at.


# Implementation Details

Since some implementation details were not mentioned or poorly explained in the paper we had to decide ourself how to implement certain details of the encoding.

TODO: Write about implementation details.