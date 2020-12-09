# Frame Synchronization

Frame synchronization is the problem of align the receiver and transmitter in time and frequency, this is the most complex algorithmic and computational part of the entire project and must be done in several steps.

- [Frame Synchronization](#frame-synchronization)
  - [Preamble structure](#preamble-structure)
  - [Step 0](#step-0)
  - [Step 1](#step-1)
  - [Step 2](#step-2)

## Preamble structure

First the preamble structure itself is of large importance and, where we can see that each preamble consists of three parts that can be distinguished from each other.

![preamble-structure](../images/png/preamble-structure.png)[1]

The first part of the preamble is a number of upchrips that start at 0 and indicate the beginning of a new packet. Then the network identifers follow where the information is stored from which device the packet is and to which device the packet is heading to.
Lastly the downchirps are sent and these downchirp together with the upchirps are used for synchronization,



## Step 0

![init](../images/png/sync_init.png)[1]

## Step 1

![step1](../images/png/sync_step1.png)[1]

## Step 2

![step2](../images/png/sync_step2.png)[1]

