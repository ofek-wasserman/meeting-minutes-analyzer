# AI Meeting Minutes Analyzer

An AI-powered tool that transcribes audio recordings and generates structured meeting minutes using open-source language models.

## What It Does

This tool processes audio recordings of meetings and automatically creates professional meeting minutes, including:
- Full transcription using OpenAI Whisper
- Executive summary with attendees, location, and date
- Key discussion points
- Important takeaways
- Action items with assigned owners
- Downloadable markdown format

## Features

- **Audio Transcription**: Uses OpenAI's Whisper API for accurate speech-to-text
- **Multiple LLM Options**: Choose between Llama, Qwen, or Mistral models
- **Real-time Streaming**: Watch the summary being generated live
- **Markdown Export**: Download formatted minutes for documentation
- **GPU-Accelerated**: Runs on Google Colab with free GPU access

## Technologies Used

- **OpenAI Whisper API** - Speech-to-text transcription
- **HuggingFace Transformers** - Open-source LLM access
- **PyTorch** - Deep learning framework
- **Gradio** - Interactive web interface
- **Google Colab** - Cloud GPU environment
- **4-bit Quantization** - Memory-efficient model loading

## Prerequisites

Before you start, you need:
1. A Google account (for Google Colab access)
2. OpenAI API key - Get one at https://platform.openai.com/api-keys
3. HuggingFace account and token - Get one at https://huggingface.co/settings/tokens
4. Audio file of your meeting (supported formats: mp3, wav, m4a, flac)

## Installation & Setup

### Step 1: Open in Google Colab

1. Go to Google Colab: https://colab.research.google.com
2. Click **File** → **Upload notebook**
3. Upload the notebook from: `notebooks/meeting_minutes_analyzer.ipynb`
4. **Important**: Change runtime to GPU
   - Click **Runtime** → **Change runtime type**
   - Select **T4 GPU** from the dropdown
   - Click **Save**

### Step 2: Set Up API Keys in Colab Secrets

1. Click the **key icon (🔑)** in the left sidebar
2. Add two secrets:
   - Name: `OPENAI_API_KEY`, Value: your OpenAI API key
   - Name: `HF_TOKEN`, Value: your HuggingFace token
3. Toggle both secrets ON for the notebook

### Step 3: Run the Installation Cell

Run the first code cell to install required packages (takes 2-3 minutes)

### Step 4: Run All Other Cells

Click **Runtime** → **Run all** to launch the interface

## Usage

### Basic Workflow

1. **Upload Audio**: Click "Choose Audio File" and select your meeting recording
2. **Select Model**: Choose Llama (recommended), Qwen, or Mistral
3. **Generate Summary**: Click "Generate Summary" button
4. **Wait for Processing**:
   - Transcription: 10-60 seconds depending on audio length
   - Summary generation: 1-5 minutes
5. **Download Results**: Click "Download Summary" to get a markdown file

### Optional Features

- **Try Different Models**: Compare outputs from different LLMs
- **Regenerate**: Click "Clear" and try again with different settings

## Example Use Cases

**Corporate Meetings**
- Board meetings
- Team standups
- Client calls
- Strategy sessions

**Academic Settings**
- Thesis committee meetings
- Research group discussions
- Student organization meetings

**Personal Use**
- Interview recordings
- Podcast preparation
- Study group sessions

## Project Structure

```
meeting-minutes-analyzer/
├── notebooks/
│   └── meeting_minutes_analyzer.ipynb  # Main Colab notebook
├── screenshots/                        # Demo images
├── requirements.txt                    # Package dependencies (reference)
├── .env.example                        # API key setup instructions
├── .gitignore                          # Files to ignore
├── LICENSE                             # MIT License
└── README.md                           # This file
```

## Important Notes

### GPU Requirement
This project requires a GPU to run the language models. 
Google Colab provides free GPU access (T4 GPU with 15GB memory). 
The project will NOT work on CPU-only environments.

### API Costs
- **OpenAI Whisper**: Charges per minute of audio transcribed
- **HuggingFace Models**: Free to use (running on your Colab GPU)
- Check pricing at: https://openai.com/pricing

### Model Loading Time
The first time you select a model, it needs to be downloaded (~4-8GB) and loaded into GPU memory (takes 1-5 minutes). 
Subsequent generations with the same model are faster.

### Colab Session Limits
- Free Colab sessions timeout after 90 minutes of inactivity
- Maximum runtime is 12 hours

## Troubleshooting

### "No GPU available" error
- Make sure you changed the runtime to GPU (Runtime → Change runtime type → T4 GPU)
- Free Colab GPU might be unavailable during peak hours
- Try again later or upgrade to Colab Pro

### "API key not found" error
- Verify both secrets are set in Colab (click 🔑 icon)
- Make sure secret names are exactly: `OPENAI_API_KEY` and `HF_TOKEN`
- Toggle secrets ON for the notebook

### Model loading is slow
- First load downloads the model (4-8GB) - this is normal
- Use the same model for multiple summaries to avoid reloading
- Consider using Llama (fastest) if speed is important

### Transcription errors
- Check audio quality (clear speech, minimal background noise)
- Whisper works best with English but supports 90+ languages
- Audio files over 25MB may need to be split

## Performance Tips

- **Audio Quality**: Use clear recordings with minimal background noise
- **Audio Length**: Shorter clips (< 15 minutes) process faster
- **Model Selection**: Llama is fastest, Mistral is most accurate
- **Batch Processing**: Process multiple meetings with the same model to avoid model reloading

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

**Ofek Wasserman**
- GitHub: [@ofek-wasserman](https://github.com/ofek-wasserman)
- Email: ofek.wass@gmail.com

## About This Project

This project was created as part of the "LLM Engineering: Master AI and Large Language Models" course by Ed Donner on Udemy. It demonstrates the practical application of:
- Speech-to-text with OpenAI Whisper
- Working with open-source LLMs (Llama, Qwen, Mistral)
- GPU-accelerated inference in Google Colab
- Model quantization for memory efficiency
- Building interactive AI applications with Gradio
- Streaming text generation for real-time user feedback

## Acknowledgments

- Course: [LLM Engineering: Master AI and Large Language Models](https://www.udemy.com/course/llm-engineering-master-ai-and-large-language-models/) by Ed Donner
- Built with [OpenAI Whisper API](https://openai.com/research/whisper)
- Models from [HuggingFace](https://huggingface.co)
- UI powered by [Gradio](https://gradio.app)
- Runs on [Google Colab](https://colab.research.google.com)

## Additional Resources

- [OpenAI Whisper Documentation](https://platform.openai.com/docs/guides/speech-to-text)
- [HuggingFace Transformers](https://huggingface.co/docs/transformers)
- [Google Colab Guide](https://colab.research.google.com/notebooks/intro.ipynb)
- [Gradio Documentation](https://www.gradio.app/docs)
