# Rx
The Rx block is a wrapper block around all the blocks in order to receive packets needed which are:
- frame_sync
- fft_demod
- gray demap
- deinterleaver
- hamming decoding
- header decoder
- dewhitening
- crc verify


![tx](images/plantuml/out/rx.png)