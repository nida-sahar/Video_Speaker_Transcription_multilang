# Video Speaker Transcription (multilingual)

Speaker-labelled transcription of long videos in English, Urdu and Pashto,
processed like a live stream.

## How it works
Video -> ffmpeg (16 kHz mono) -> speech recognition with word timestamps
+ Sortformer speaker diarization -> speaker-labelled lines.

## Language options
- **Auto (MoE gate):** listens to the first seconds of audio and picks the model
- **English / Urdu:** faster-whisper
- **Pashto:** MMS (facebook/mms-1b-all)

## Usage
1. Open `live_video_speaker_transcription_multilang.ipynb` in Google Colab.
2. Set the runtime to GPU (Runtime -> Change runtime type -> T4 GPU).
3. Run the cells top to bottom. In step 2, choose the language and upload
   the video from your PC.
4. The transcript is saved to `/content/live_data/live_transcript.txt`.

## Notes
- The MMS language-ID model used by the Auto gate is CC-BY-NC licensed.
- Do not commit cookies.txt or any access tokens.
