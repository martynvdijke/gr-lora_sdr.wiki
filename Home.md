# Welcome to the gr-lora_sdr wiki!

Here you will find high level overview of the project and more about the underlying theory of the project.
In the blocks section you will find more information about the different blocks that are used in this project and their function.
In [usage](usage.md) you will find some more information on how to use the project along with some examples.

- [Welcome to the gr-lora_sdr wiki!](#welcome-to-the-gr-lora_sdr-wiki)
- [Acknowledgements](#acknowledgements)
- [General structure and information](#general-structure-and-information)
  - [Transceiver](#transceiver)
  - [Packet structure](#packet-structure)
- [Unit testing](#unit-testing)

# Acknowledgements

Most pictures from this wiki are taken from :

> J. Tapparel, O. Afisiadis, P. Mayoraz, A. Balatsoukas-Stimming, and A. Burg, “An Open-Source LoRa Physical Layer Prototype on GNU Radio” [1]

# General structure and information

In this section a short recap will be given

## Transceiver

The stages of the transceiver are displayed in the following picture :

![general](images/png/flow-transiever.png)[1]

For the transmitting side (Tx) these are :

- [Whitening](blocks/whitening.md')
- (Header and [CRC](blocks/crc.md))
- [Hamming encoding](blocks/hamming.md)
- [Interleaving](blocks/interleaver.md)
- [Gray mapping](blocks/gray_code.md)
- Modulation

For the receiving side (Rx) these are :

- Demodulation
- Gray demapping
- Deinterleaving
- Hamming decoding
- Dewhitening

Each stage has it own specific function and operation and is in more details explained in each block. The receiving side of things is most often the inverse operation to in the end obtain the original payload.

## Packet structure

The packet structure of the LoRa packet looks the following:

![packet-structure](images/png/packet-structure.png)[1]

- Preamble : the preamble is mainly used for synchronization of the packets in time and in frequency, more about this in [synchronization](blocks/frame_sync.md)
- Header : has optional info about the packet such as the length of the packet in bytes, the coding rate and the presence of CRC.
- Payload : the actual payload data to be send or received.
- CRC : is an optional extra manner in which the transmission errors can be further improved by adding cyclic redundancy check.

# Unit testing

As from v0.1 there is basic unit testing and works most of the time (still WIP).
More information can be found on [testing](testing.md)
