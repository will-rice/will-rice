# Will Rice

ML engineer, seven years in speech and audio.

I work on real-time lip sync — audio-driven talking heads, and the inference
work that gets them running in real time: 2-step distillation, distilled VAE,
FP8 quantization, TensorRT. Before that, production TTS and STT serving on
multi-GPU infrastructure, streaming pipelines with endpointing, voice activity
detection and CTC decoding, and on-device ASR and NLU under embedded
constraints.

## Selected work

| | |
| --- | --- |
| [Chatterbox TTS in vllm-omni](https://github.com/vllm-project/vllm-omni/pull/8700) | In-tree support for Resemble AI's Chatterbox in `vllm-project/vllm-omni` — two-stage speech-token and flow-decoder pipeline, chunked streaming, batched voice cloning |
| [TFHubert](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/hubert/modeling_tf_hubert.py) / [TFWav2Vec2](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py) | TensorFlow implementations of Meta's self-supervised speech models, in `huggingface/transformers` |
| [vadkit](https://github.com/will-rice/vadkit) | Multi-provider voice activity detection — FireRedVAD, Silero, FSMN-VAD, WebRTC — behind one streaming API for endpointing |
| [pe-av-syncnet](https://github.com/will-rice/pe-av-syncnet) | SyncNet on Meta's Perception Encoder audio-visual representations, for lip-sync evaluation |
| [whisper-rl](https://github.com/will-rice/whisper-rl) | Reinforcement learning on Whisper, past what supervised fine-tuning reaches |
| [denoisers](https://github.com/will-rice/denoisers) | PyTorch waveform denoisers for speech enhancement |
| [spokestack-python](https://github.com/spokestack/spokestack-python) | Python library for embedded speech: on-device wake word, ASR and natural language understanding |
| [ai-agent-security-2026](https://github.com/will-rice/ai-agent-security-2026) | Kaggle gold — red-teaming LLM agents for multi-step tool-misuse attacks |

## Consulting

Available for consulting on speech, ASR/TTS and inference optimization.

[wrice20@gmail.com](mailto:wrice20@gmail.com) · [LinkedIn](https://www.linkedin.com/in/william-rice/) · [Kaggle](https://www.kaggle.com/willrice)
