# CLEARVOICE
### DSP-Based Speech Enhancement Using FIR and IIR Digital Filters

CLEARVOICE is a Digital Signal Processing (DSP)-based speech enhancement application designed to reduce background noise and improve speech clarity using FIR and IIR digital filters.

The application provides an interactive interface for uploading audio, processing speech, comparing filter performance, and downloading enhanced audio in multiple formats.

## Features

- **FIR Enhancement:** Speech enhancement using a Finite Impulse Response filter.
- **IIR Enhancement:** Speech enhancement using an Infinite Impulse Response filter.
- **FIR vs IIR Comparison:** Compare the results of both filtering techniques.
- **Noise Reduction:** Adjustable spectral noise reduction.
- **Flexible Audio Input:** Supports common audio and video formats through FFmpeg decoding.
- **Multiple Export Formats:** WAV, MP3, FLAC, M4A (AAC), OGG and OPUS.
- **Audio Playback:** Listen to original and enhanced audio.
- **Signal Visualization:** Waveform, Power Spectral Density (PSD), and filter frequency response plots.
- **Performance Analysis:** Processing time, peak amplitude and RMS measurements.
- **Normalization:** Optional peak normalization of enhanced audio.

## Technologies Used

- Python
- NumPy
- SciPy
- SoundFile
- Matplotlib
- Gradio
- FFmpeg

## Installation

Clone this repository:

```bash
git clone https://github.com/amitha-tech/CLEARVOICE.git
cd CLEARVOICE
```
Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

Open `Clearvoice.ipynb` in Google Colab or Jupyter Notebook and run the cells in order.

The application launches an interactive Gradio interface.

**Note:** FFmpeg is used for audio decoding and format conversion. The notebook installs the required Python packages.

## How It Works

1. Upload an audio recording.
2. Select FIR Enhancement, IIR Enhancement, or FIR vs IIR Comparison.
3. Adjust the noise reduction strength.
4. Optionally select a noise-only segment for noise estimation.
5. Run the enhancement process.
6. Listen to and compare the results.
7. Download the enhanced audio in your preferred format.

## Project Objective

The objective of CLEARVOICE is to demonstrate the practical application of digital signal processing techniques in speech enhancement and to provide an interactive platform for exploring FIR and IIR filtering methods.

## Future Improvements

- AI-based speech recognition and transcription.
- Automatic subtitle generation.
- Advanced machine-learning-based noise reduction.

- 
## Application Screenshots

### 1. CLEARVOICE Interface
![Main Interface](screenshots01-title.png.png)

### 2. Processing Mode Selection
![Processing Modes](screenshots02-processingmodes.png.png)

### 3. Noise Profile Selection
![Noise Profile](screenshots03-noiseprofile.png.png)

### 4. Audio Enhancement Options
![Enhancement Options](screenshots04-enhancementoptions.png.png)

### 5. Audio Processing Results
![Audio Results](screenshots05-audioresults.png.png)

### 6. Download Options
![Download Options](screenshot06-downloadoptions.png.png)

### 7. Signal Analysis
![Signal Analysis](screenshots07-signalanalysis.png.png)

### 8. Filter Response Graphs
![Filter Response](screenshots08-filterresponsegraphs.png.png)

### 9. Performance Analysis
![Performance Analysis](screenshots09-performancestatus.png.png)


## Author

**Amitha Thomas**

B.Tech – Electronics and Communication Engineering

Government Engineering College, Wayanad

---

*CLEARVOICE – Improving speech clarity through Digital Signal Processing.*
