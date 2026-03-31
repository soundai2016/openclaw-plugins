<div align="center">
  <img src="https://soundai.com/favicon.ico" width="100" height="100" alt="SoundAI Logo" />
  <h1>SoundAI Plugins for OpenClaw</h1>
  <p>The official SoundAI integration suite for the OpenClaw ecosystem.</p>
</div>

---

This repository serves as the central index for SoundAI's official plugins for [OpenClaw](https://openclaw.ai). These plugins allow OpenClaw agents to leverage SoundAI's advanced AI capabilities directly within your terminal.

## 🔌 Available Plugins

All our plugins are published to the official ClawHub registry and can be installed via the OpenClaw CLI.

### 1. SoundAI LLM Provider
Integrates SoundAI's AzeroGPT models as a native LLM provider in OpenClaw.
- **Install**: `openclaw plugins install clawhub:soundai-llm`
- **Registry**: [View on ClawHub](https://clawhub.ai/plugins/soundai-llm)

### 2. SoundAI ASR Provider
Enables OpenClaw to transcribe audio using SoundAI's highly accurate Automatic Speech Recognition.
- **Install**: `openclaw plugins install clawhub:soundai-asr-provider`
- **Registry**: [View on ClawHub](https://clawhub.ai/plugins/soundai-asr-provider)

### 3. SoundAI TTS Provider
Allows OpenClaw to synthesize natural-sounding speech from text using SoundAI's Text-to-Speech engine.
- **Install**: `openclaw plugins install clawhub:soundai-tts-provider`
- **Registry**: [View on ClawHub](https://clawhub.ai/plugins/soundai-tts-provider)

---

## 🚀 Quick Start

1. **Install** the desired plugins using the commands above.
2. **Restart** the OpenClaw gateway to load the newly installed plugins:
   ```bash
   openclaw gateway restart
   ```
3. **Configure** your SoundAI API keys by running the onboarding wizard:
   ```bash
   openclaw onboard
   ```
   *Select **SoundAI** from the provider list and enter your API key.*

## 🔒 Security Note

When installing external plugins, OpenClaw may prompt you to trust the code. You can explicitly allowlist all SoundAI plugins by running:

```bash
openclaw config set plugins.allow '["soundai", "soundai-llm", "soundai-asr-provider", "soundai-tts-provider"]'
openclaw gateway restart
```

## 🤝 Support & Feedback

If you encounter any issues or have feature requests regarding these plugins, please open an issue in this repository or contact our support team.

