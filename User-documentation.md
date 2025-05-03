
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
 
![Main Menu](https://github.com/user-attachments/assets/f6421ef5-eb63-4743-a640-19fa6ec4d2e5)

Note that, initially, the neural network is untrained so, in order to correctly make it predict a digit you have to load the provided parameters or complete a training session from scratch.

## Training process

Training is started by pressing <kbd>F1</kbd>

![Training](https://github.com/user-attachments/assets/83035d2d-c433-45d4-aa58-dbf49862100a)

Training is performed by loading two times (epochs) an entire dataset (1593 digits). This allows the network to reach an accuracy of approximately 95%.

Pressing a key during training prompts the user to interrupt the process, leaving the network parameters in a partially trained status.

In order to preserve memory the dataset has been split into smaller batches of maximum 100 records. After a batch has been loaded from disk the network uses its data for the training process. Once completed this phase, batch data is being checked for accuracy computation.

## Saving data

Current network parameters can be saved to disk, allowing a training session to be interrupted and resumed afterward.

> [!WARNING]  
> Any previous parameters state will be overwritten