
## Floppy disk image contents

### BACKGROUND.SEQ
The background in seq format, loaded from disk at startup in order to preserve memory.

### WH.USR, WO.USR, BH.USR, BO.USR
A pretrained set of network parameters (weights and biases) included for convenience. Accuracy is ~95%.

### NEURAL00.USR...NEURAL0F.USR
The training dataset of 1593 handwritten digits.

### PETSCIIBOY.PRG
The executable.

## How to run

Either attach the floppy image to an emulator or write it to a real floppy and load it in a Commodore 64 (the first one is recommended for a performance gain).

PETSCII-Boy has been successfully tested on VICE and Denise. No real hardware was available during test phase.

## Main Menu
 
![vice-screen-2025050316305225](https://github.com/user-attachments/assets/f6421ef5-eb63-4743-a640-19fa6ec4d2e5)

Note that, initially, the neural network is untrained so, in order to correctly make it predict a digit you have to load the provided parameters or complete a training session from scratch.

