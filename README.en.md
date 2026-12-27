# GT-1000CORE Tone Agent

[日本語](README.md) · [Verification plan](docs/PLATFORM_VERIFICATION.md)

Describe a goal and review the individual parameter changes before approving a temporary patch edit. This unofficial local prototype has **no verified hardware transfer**. It does not listen to audio or measure the result.

![Fictional patch proposal with two delay increases, lower gain and a small midrange increase](docs/proposal.svg)

## Preview a proposal

From the project root with Python 3.11+ and a virtual environment active:

```sh
python3 -m pip install -r requirements.txt
python3 -m gtcore_agent.server
```

Open http://127.0.0.1:8765 and stay in **DEMO**. Leave the device disconnected. The page checks available ports and local Ollama models on startup.

1. Read the simulated patch using **パッチを読み込む**.
2. Select **デモルール** and enter **空間** (more space). This rule needs no AI model.
3. Choose **変更案を生成**. Compare Delay 1 level (30 → 40) and feedback (32 → 39) with the two amp adjustments above. Stop here to review without applying.

## What approval controls

The editor limits proposals to eight changes across 12 supported parameters in DIST1/2, AMP A, EQ1 and Delay1. Each has a range and a step limit. An optional local Ollama model can propose values. The application handles validation and approval.

Hardware mode is designed to check device identity, reject conflicting edits and read back temporary changes. Undo depends on unchanged values. Back up patches first. Persistent writes, routing edits and automatic audio comparisons are outside this prototype. Keep the service local.

[MIT](LICENSE)
