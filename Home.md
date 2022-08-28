This Code is an implementation of the xor based DNA Encoding created by Bornholt et al..
Link to paper: https://dl.acm.org/doi/10.1145/2872362.2872397

The Encoding works by turning any kind of binary input data and a key into multiple strands of DNA. Each strand has a maximum length that is based on the amount of bytes that are stored per strand. The strands are represented as a `std::vector` of the Nucleotides A, C, G and T and each Nucleotide is represented as a number (A: 0, C: 1, G: 2, T: 3).
The Decoding then takes multiple strands of DNA and a key as input and tries to decode them into the original data. To do that it tries to recreate missing or corrupted data using the xor strands that were also created in the Encoding phase.

# How to install

## C++

1.
2.
3.

## Python

1.
2.
3.

# How to use

## C++

To use the encode function first include `encode.h` in your project. You can then call `xorCode::encode`. There are two ways to call the function. First you can call it with a `std::string` as key and a `std::ifstream` to supply the data. The other way is to just provide a filePath as `std::string`. The name of the file will then be used as the key and the content of the file will be used as the data. Both versions of the function return a `std::vector` of strands where each strand is represented as a `std::vector` of nucleotides and each nucleotide is represented as an integer (A: 0, C: 1, G: 2, T: 3).

To use the decode funtion first include `decode.h` in your project. You can then call `xorCode::decode`. The function needs two arguments. The first is the key as `std::string` and the second is a `std::vector` of strands where each strand is represented as a `std::vector` of nucleotides and each nucleotide is represented as an integer (A: 0, C: 1, G: 2, T: 3). The function then returns a `std::vector` of `std::uint8_t` representing the data that was encoded in the strands.

## Python

(Details on how to use the encode and decode functions in Python)

# Settings

The code includes functions that can change the following settings:

- MaxStrandLength: The maximum length of each strand (determines how many bytes are stored per strand)
- XorSize: The amount of strands included in each xor operation
- XorStep: The size of the gap between the starting strands of the xor operations

For more details on the different settings look [here](https://github.com/StausWimbes/XOR_based_DNA_encoding_Wiki/wiki/Settings).

# Implementation Details

Since some implementation details were not mentioned or poorly explained in the paper we had to decide ourself how to implement certain details of the encoding.

For more details on the implementation details look [here](https://github.com/StausWimbes/XOR_based_DNA_encoding_Wiki/wiki/Implementation-Details).