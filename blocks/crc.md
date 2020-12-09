# CRC

The LoRa SDR is able to put an additional CRC check into the packet, the CRC manner is different 

## Header
The header CRC is as from [1] not based on a polynomial.

## Payload
The payload CRC is based on a CCITT-16 polynomial, which is the following

<p align="center"><img src="https://rawgit.com/in	git@github.com:martynvdijke/gr-lora_sdr.wiki/None/svgs/994405040d98851ad46ed0e8a7c900a4.svg?invert_in_darkmode" align=middle width=131.90621069999997pt height=15.572667pt/></p>
[1]

Its noteworthy to mention that the 16-bits CRC is not calculated over the entire payload, but the last two bytes of the payload are excluded. Finally,
the CRC of the rest of the payload is XORed with these last two bytes of the payload.