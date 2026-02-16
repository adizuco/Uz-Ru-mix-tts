# Uzbek-Russian Dual-Language TTS Generator

A Text-to-Speech (TTS) system that processes mixed Uzbek-Russian transcripts using dual-file input: one with phonetic transliteration for TTS generation and another with original Cyrillic text for metadata.

## 🎯 Features

- **Dual-file processing**: Separate files for TTS input (phonetic) and metadata (original Cyrillic)
- **Mixed language support**: Handles Uzbek and Russian text seamlessly
- **Automatic retry logic**: Exponential backoff for failed API requests (3 attempts)
- **Resume capability**: Skips already-generated files, allowing you to restart the process
- **Comprehensive logging**: Tracks failed files and provides detailed progress reports

## 📋 Requirements

```bash
pip install requests
```

## 📁 Project Structure

```
uz-ru-tts/
├── generate_audio_dual_files.py    # Main TTS generation script
├── original_transcript.txt          # Original text (Russian in Cyrillic)
├── phonetic_transcript.txt          # Phonetic text (Russian in Latin)
├── model_uz.pt                      # Uzbek TTS model
├── output_audio/                    # Generated audio files (created automatically)
├── metadata.txt                     # TTS dataset format (pipe-delimited)
└── metadata.csv                     # Alternative CSV format
```

## 🚀 Usage

### 1. Prepare Your Transcript Files

Create two text files with numbered lines:

**original_transcript.txt** (Russian in Cyrillic):
```
1. Привет, как дела?
2. Это тест вовремя.
```

**phonetic_transcript.txt** (Russian in Latin phonetic):
```
1. Privet, kak dela?
2. Eto test vovremya.
```

### 2. Configure the API

Edit `generate_audio_dual_files.py` and update the API URL:

```python
API_URL = 'https://your-tts-api-endpoint.com/tts'
SPEAKER = 'SPEAKER_01'
GENDER = 'male'
```

### 3. Run the Script

```bash
python generate_audio_dual_files.py
```

The script will:
- Read both transcript files
- Generate audio using the **phonetic text**
- Save metadata using the **original Cyrillic text**
- Create audio files in `output_audio/` folder
- Generate `metadata.txt` and `metadata.csv` files

## 🔄 How It Works

1. **Phonetic text → TTS API**: Russian words in Latin script (e.g., "vovremya") are sent to the TTS model
2. **Original text → Metadata**: Russian words in Cyrillic (e.g., "вовремя") are saved to metadata files
3. **Automatic retry**: Failed requests are retried up to 3 times with exponential backoff
4. **Resume support**: Already-generated files are skipped on restart

## 📊 Output Format

**metadata.txt** (TTS dataset standard):
```
audio_1.wav|Привет, как дела?
audio_2.wav|Это тест вовремя.
```

**Audio files**: WAV format in `output_audio/` folder

## ⚠️ Error Handling

- Failed files are logged to `failed_files.txt`
- The script can be interrupted with `Ctrl+C` and resumed later
- Progress is saved automatically

## 🛠️ API Configuration

The script expects a TTS API endpoint that accepts:

**Request**:
```json
{
  "text": "phonetic text here",
  "gender": "male",
  "speaker": "SPEAKER_01"
}
```

**Response**: WAV audio file (binary)

## 📝 License

MIT License - Feel free to use and modify for your projects.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
