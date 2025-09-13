# Voice AI Assignment - Call Quality Analyzer

This project is a submission for the Voice AI startup assignment. It is a system that analyzes a sales call recording to extract key quality metrics as required.

### My Approach

This system provides a comprehensive analysis of a sales call by employing a step-by-step pipeline within a Google Colab notebook. The notebook is designed for clarity and reliability.

The process begins by having the user manually upload the required audio file, ensuring a stable starting point. The core analysis then uses two distinct, powerful libraries: the official `openai-whisper` for highly accurate transcription and `pyannote.audio` for precise speaker diarization (identifying who spoke when).

The outputs from these two models are then programmatically combined to create a unified timeline of the conversation. From this combined data, all the required metrics are calculated: the **talk-time ratio**, the **longest monologue**, and a regex-based count for the **number of questions asked**. Finally, a pre-trained sentiment analysis model from the `transformers` library is used to determine the **call sentiment**, and a final, **actionable insight** is presented based on the key events of the conversation.

### How to Run

The notebook is designed to be run in the free tier of Google Colab.

1.  Open the `.ipynb` notebook file in Google Colab.
2.  Set the runtime environment to **T4 GPU** (`Runtime` -> `Change runtime type`).
3.  Run the cells sequentially from top to bottom, following the prompts for file upload and login.

### Hugging Face Authentication

This project requires gated models from Hugging Face. To run the notebook, you will need a free Hugging Face account and an access token.

1.  **Accept User Conditions:** Please ensure you are logged into your Hugging Face account and have accepted the terms on the following two model pages:
    * [pyannote/speaker-diarization-3.1](https://huggingface.co/pyannote/speaker-diarization-3.1)
    * [pyannote/segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0)

2.  **Run the Notebook:** When you run the notebook, a cell will prompt you to log in. Please paste your own Hugging Face access token (`read` access is sufficient) to proceed with the analysis.
