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
Run tests: `start .\cmake-build\bin\Debug\xor_code_tests.exe`  
Run example: `start .\cmake-build\bin\Debug\xor_code_run.exe`  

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

In this section, we briefly explain how our implementation of the encoding works. There were some details that were not explained in the paper. We will share how we implemented these details in this section.

## Encoding

The basic idea of the encoding is to take a series of bytes and a key and turn them into several short DNA strands, each strand containing a small portion of the data. We call this part the payload. To do this, we first divide the input data into the different payloads such that each payload has a fixed number of bytes. This number can be changed by the user but has to be at least $1$. Afterward, each payload is converted into a DNA sequence.

To do this, each byte of a payload is first converted to a $5$- or $6$-digit tertiary number using a Huffman encoding. Then, each digit of the tertiary number is converted to a nucleotide using a rotating encoding that ensures that two consecutive nucleotides are never the same.

To ensure that we know the order of the payloads while decoding, we add an address block to the back of each payload. The address of a payload is a $32$-bit number that is converted to nucleotides in the same way as the payloads. Finally, we add a sense nucleotide and a primer to the front and back of each strand. The sense nucleotide is necessary to ensure that we can check if a strand is inverted during decoding. The primers are used for the random access of the data. The primer is selected from a list of pre-generated primers using the hash value of the given key.

After the payload strands are created, we still need to create the xor strands that give this encoding its name. To create an xor strand, we take at least two consecutive payload strands and create an xor payload. The xor operation between payloads is done by performing the xor operation for each nucleotide that has the same position within the payload, i.e. the first nucleotides of each payload are used to create the first nucleotide of the xor payload. The xor operation between nucleotides is done by mapping each nucleotide to a two-bit binary number and using those for the xor operation. The mapping works as follows: $A\rightarrow 00$, $C\rightarrow 01$, $G\rightarrow 10$, $T\rightarrow 11$.

After the xor payload has been created, the xor strand is created the same way as a payload strand. The address of the xor strand is the smallest address of the payload strands that were used to create the xor strand. To distinguish between xor strands and payload strands during decoding, a single byte is added to the beginning of the address block of each strand. The byte is $00000000$ if the strand is a payload strand, and $11111111$ otherwise.

To choose which payload strands should be used to create xor strands, two variables are important, $size$ and $step$. Both can be changed by the user. The $size$ variable determines how many consecutive payload strands are part of each xor strand creation. It must be at least $2$. The $step$ variable determines the smallest address of the payload strands used in the creation of the xor strands. An xor strand is generated starting at each payload strand with address $n * step$ with $n\in \mathbb{N}$.

Let's take $size = 3$ and $step = 2$ as an example. Then the first xor strand ( $n=0$ ) is created using the payload strands with addresses $0$, $1$ and $2$. The second xor strand ( $n=1$ ) is created using the payload strands with addresses $2$, $3$ and $4$.

## Decoding

During decoding, we first filter out all strands that have the wrong primers and repair all strands that are reversed or inverted. Then we try to repair and restore as many missing or damaged payload strands as possible using the xor strands. This is done in several steps.

First, we use the existing payload strands to recreate the xor strands. If these xor strands match existing xor strands, we can mark the associated payload strands as correct. The next step is to identify existing xor strands where all but one of the associated payload strands are marked as correct. We can then use these to recreate the one missing payload strand. If there are still indices for which there is no payload strand that we could identify as correct, we simply select one of the existing payload strands with those indices, if they are available, and mark them as correct. We then attempt to recreate the missing strands again using the strands marked as correct. If strands are still missing after this, we simply randomly select the nucleotides for these strands.

After that, we just need to convert all the payloads back into binary data by reversing the process that was described above. Finally, all binary payloads are reassembled in the order specified by the indices.