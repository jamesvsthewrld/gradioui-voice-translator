# Voice Translator

Voice Translator is a Gradio-powered web application that transcribes English speech, translates it into multiple languages, and generates voice outputs for each translation using ElevenLabs TTS. The app supports Russian, Turkish, Swedish, German, Spanish, and Japanese.

## Features

- **Speech-to-Text**: Transcribes spoken English using AssemblyAI.
- **Translation**: Translates the transcript into six languages.
- **Text-to-Speech**: Generates audio files for each translation using ElevenLabs.
- **Interactive UI**: Record your voice and instantly receive translated audio and text.

## Demo

![Demo Screenshot](demo_screenshot.png)

## Installation

1. **Clone the repository**
   ```sh
   git clone https://github.com/yourusername/voice-translator.git
   cd voice-translator
   ```

2. **Set up Python environment**
   ```sh
   python -m venv gradio-env
   source gradio-env/Scripts/activate  # Windows
   # or
   source gradio-env/bin/activate      # macOS/Linux
   ```

3. **Install dependencies**
   ```sh
   pip install gradio assemblyai translate elevenlabs
   ```

## Usage

1. **Configure API Keys**
   - Set your AssemblyAI API key in [`voice_translator.py`](voice_translator.py) (`aai.settings.api_key`).
   - Set your ElevenLabs API key in [`voice_translator.py`](voice_translator.py) (`api_key` in `ElevenLabs`).
   - Replace `<your-voice-id>` in [`voice_translator.py`](voice_translator.py) with your ElevenLabs voice ID.

2. **Run the app**
   ```sh
   python voice_translator.py
   ```

3. **Open the Gradio interface**
   - The app will launch in your browser.
   - Record your English speech and click "Submit".
   - Download or listen to the translated audio outputs.

## File Structure

- [`voice_translator.py`](voice_translator.py): Main application logic and Gradio UI.
- [`simple_vtv.py`](simple_vtv.py): A simplified version supporting Spanish, Turkish, and Japanese.
- [`index.py`](index.py): Example Gradio interface.
- `.gradio/flagged/`: Stores flagged audio and CSV logs.
- `gradio-env/`: Python virtual environment.

## How It Works

1. **Transcription**:  
   [`transcribe_audio`](voice_translator.py) uses AssemblyAI to convert speech to text.

2. **Translation**:  
   [`translate_text`](voice_translator.py) translates the transcript into six languages using the `translate` library.

3. **Text-to-Speech**:  
   [`text_to_speech`](voice_translator.py) generates MP3 audio files for each translation using ElevenLabs.

4. **Gradio UI**:  
   The interface lets users record, submit, and receive translated audio and text.

## Customization

- **Languages**:  
  Edit the `languages` list in [`translate_text`](voice_translator.py) to add/remove target languages.

- **Voice Settings**:  
  Adjust parameters in `VoiceSettings` for different voice styles.

## Contributing

Pull requests are welcome! Please open issues for suggestions or bugs.

## License

This project is for educational and personal purposes only.

## Acknowledgements

- [Gradio](https://gradio.app/)
-
