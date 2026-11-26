# Voice Banking Assistant

> A hands-free banking workflow simulation built with Streamlit.

Use the microphone interface to try a voice command and inspect the results in the transaction history. Use demo inputs for this simulated workflow.

## Run locally

```bash
python -m pip install streamlit SpeechRecognition PyAudio
python -m streamlit run main.py
```

Microphone input requires a working audio device. The implementation is in [main.py](main.py).
