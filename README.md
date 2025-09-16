# StoryToGhibli

**Transform your speech or text into Studio Ghibli-style hand-painted anime scenes using AI.**

This project takes user input in the form of **audio files** or **text**, transcribes audio using **Groq Whisper API**, and generates **Studio Ghibli-style images** using **Stable Diffusion**.

This Project needs gpu usage, so work on Kaggle.
---

## Features

* Supports **audio input** (`.mp3`, `.wav`, `.webm`) or **manual text input**.
* Automatically transcribes audio using **Whisper AI**.
* Generates **high-quality, whimsical, cinematic Ghibli-style images**.
* Splits long text into sentences for **multi-image output**.
* Displays **progress bar** during image generation.
* Saves images to a specified **output folder**.

---

## Requirements

* Python 3.9+
* Kaggle Notebook or Jupyter environment
* GPU recommended for faster image generation

### Python Packages

```bash
pip install groq
pip install diffusers transformers accelerate safetensors
pip install torch torchvision
pip install pillow tqdm
```

---

## Setup

1. **Groq API Key**:

   * Create an account at [Groq](https://www.groq.com/) and get your API key.
   * Add it to Kaggle secrets as `GROQ_API_KEY`.

2. **Audio files**:

   * Place your `.mp3` / `.wav` files in `/kaggle/input/speech/` (for Kaggle).
   * Files with spaces or special characters are supported.

3. **Output folder**:

   * All generated images will be saved in `/kaggle/working/generated_images/` (default).

---

## Usage

### Step 1: Choose Input Mode

* **File mode**: Select an audio file from `/kaggle/input/speech/`.
* **Text mode**: Enter a story manually.

### Step 2: Transcription

* If audio is selected, the project transcribes it using **Whisper AI**.
* Full transcription is printed in the notebook output.

### Step 3: Image Generation

* Each sentence from the transcription (or text) is used to generate a separate **Ghibli-style image**.
* A **progress bar** shows generation progress.
* Images are displayed in the notebook and saved automatically.

---

## Example Workflow

1. Run the notebook.
2. Choose `file` mode → select an audio file:

   ```
   Sep 16 at 8:59 PM.mp3
   ```
3. The system transcribes audio and prints the full text.
4. Watch images being generated sentence by sentence with a progress bar.
5. Check all images in:

   ```
   /kaggle/working/generated_images/
   ```

---

## Output

* Each sentence generates an image named:

  ```
  image_1.png, image_2.png, ...
  ```
* Images are **Studio Ghibli style**, with cinematic lighting, whimsical atmosphere, and rich detail.

---

## Notes

* Works best with **clear audio** and **story-driven text**.
* Longer stories generate more images; GPU memory may be a constraint.
* Customize the **Ghibli prompt template** in the code to tweak style, colors, or atmosphere.

---

## Project Structure

```
Whispering-Ghibli/
├─ notebook.ipynb          # Main Kaggle notebook
├─ README.md               # This file
├─ requirements.txt        # Optional for local usage
└─ /kaggle/input/speech/   # Audio input files
```

---
