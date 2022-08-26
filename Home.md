This Code is an implementation of the xor based DNA Encoding created by Bornholt et al..
Link to paper: https://dl.acm.org/doi/10.1145/2872362.2872397

The Encoding works by turning any kind of binary input data and a key into multiple strands of DNA. Each strand has a maximum length that is based on the amount of bytes that are stored per strand. The strands are simply represented as a string of the Nucleotides A, C, G and T.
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

(Details on how to use the encode and decode functions in C++)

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