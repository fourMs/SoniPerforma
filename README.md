# SoniPerforma

A Max/MSP patch that **sonifies live video** using the *sonifyer* technique developed in the fourMs lab.

## Description
- Captures webcam video and creates a motiongram (time‑stack of motion history).
- Applies an inverse FFT to the motiongram, turning visual motion into audible sound.
- Demonstrates the link between visual motion and audio synthesis, as presented in the fourMs Jamoma showcase.

## Installation
1. Clone the repository.
2. Open `SoniPerforma.maxpat` in Max/MSP.
3. Allow webcam access and press **Start**.

## Usage
- The UI shows the live video feed and the generated motiongram.
- Adjust the FFT parameters to shape the resulting timbre.
- Route the audio output to speakers or a DAW.

## License
MIT – see `LICENSE`.
