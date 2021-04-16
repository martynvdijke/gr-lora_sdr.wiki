# Frame detector

The frame detector is a block designed for LoRa that only outputs samples if a preamble is detected.
Once a preamble has been detected it will look at the set threshold value and see if the current power of the input sample is below preamble power - thresshold.
This is done as a ratio of the noise level.

![frame_detector](images/lucid/frame_detector_v3.png)


