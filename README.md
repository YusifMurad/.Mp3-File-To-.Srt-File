# MP3 File to SRT File

Convert MP3 audio files into `.srt` subtitle files for free using OpenAI Whisper on Google Colab, with no local installation required.

## What I Built and Why
When working with audio and video content (such as narrations, clips, or videos needing captions), manually writing timestamps and subtitles takes a lot of time, while local transcription can be slow or heavy on a standard laptop. I built this notebook workflow so anyone can turn an MP3 file into a clean `.srt` subtitle file quickly in the browser using free cloud GPU/compute resources.

## Problem Solved
- Manual subtitle creation and timestamping are slow and error-prone.
- Running speech-to-text models locally requires setup and hardware resources that are not always available or fast enough.
- Many online transcription tools either limit usage, cost money, or require complex workflows.

## Tools & Technologies Used
- **OpenAI Whisper:** Speech recognition model used to transcribe spoken audio into text and generate subtitle segments/timestamps.
- **Google Colab:** Cloud notebook environment used to run the script for free without local setup.
- **Python:** Scripting and file handling for processing audio and exporting `.srt` output.

## Installation & Usage
No local installation is needed to run the notebook:

1. Open the notebook in **Google Colab**.
2. Upload your `.mp3` audio file when prompted (or place it in the notebook working environment / Google Drive if configured).
3. Run the notebook cells in order (`Runtime` -> `Run all`, or execute cell by cell).
4. Once transcription finishes, download the generated `.srt` subtitle file and use it in your video editor or media player.

*(Optional local note: If adapting the code locally in Python, install the required Whisper and audio dependencies via `pip` before running the script.)*

## Challenges Faced
- **Session & File Handling in Colab:** Uploaded files in Colab can reset when a runtime disconnects or restarts, so downloading the generated `.srt` file promptly is important.
- **Model Speed vs. Accuracy Trade-off:** Larger Whisper models improve transcription accuracy, while smaller models run faster—choosing the right balance depends on audio length, clarity, and available runtime.
- **Audio Clarity & Formatting:** Background noise, fast speech, or punctuation/line breaks in subtitles can require quick review and minor cleanup in the final `.srt` file.
