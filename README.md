# Local AI setup

A step-by-step guide to running AI models on your own laptop, from picking a model
to writing Python that talks to it. Everything here was done on one Windows laptop
over a few evenings, with Claude as a helper along the way.

---

## 1. What "local AI" means

Running AI locally means the model lives on your laptop instead of in someone's cloud.
Your prompts and documents never leave your machine, there's no per-use cost, and it
works offline. The trade-off: your laptop's memory and GPU decide how big and fast a
model you can run.

## 2. Where models come from

- **Hugging Face** (https://huggingface.co/models): the biggest library of open models.
  You can filter by task, size and license.
- **LM Studio** (https://lmstudio.ai): a desktop app that searches Hugging Face for you,
  downloads models and runs them, with a chat window and a local API server.
- **Ollama** (https://ollama.com): a command-line alternative to LM Studio.

## 3. Models are made for different jobs

| You want to… | Look for | Examples of model types |
|---|---|---|
| Chat, write, reason, research | Chat / instruct models | Qwen, Llama, Mistral, Gemma |
| Write or explain code | Coding models | Qwen Coder, DeepSeek Coder |
| Search your own documents | Embedding models | nomic-embed-text |
| Turn text into speech | Text-to-speech models | Kokoro |
| Make music | Music models | ACE-Step |

**How to choose:** start from the job, then pick the biggest model that fits your
hardware (section 4). Read the model card on Hugging Face for its strengths and license.

For this demo we use a general chat and research model (Qwen), plus an embedding
model, a voice model and a song model.

## 4. Check your laptop first

What matters most:

- **GPU memory (VRAM):** the bigger, the faster. Models that don't fit run partly on the CPU, which is slower.
- **RAM:** models that don't fit in VRAM spill into RAM. 32 GB is comfortable, 64 GB is roomy.
- **Disk space:** models are several GB each. Leave 50 to 100 GB free.

**Quick rule:** a "quantized" model (Q4) needs roughly half a GB per billion
parameters. So a 7B model needs about 4 to 5 GB, and a 35B model about 20 GB.
LM Studio shows whether each download will fit your machine.

### The laptop used in this demo

| Part | Spec |
|---|---|
| OS | Windows 11, 64-bit |
| CPU | AMD Ryzen 9 7940HS |
| RAM | 64 GB |
| GPU | NVIDIA RTX 4050, 6 GB VRAM |
| Storage | _add your SSD size here_ |

## 5. Get a helper for the journey

You'll hit errors along the way: blocked DLLs, wrong ports, packages that won't install.
Having an AI assistant to ask questions makes it much faster. I used Claude, plus the
**Claude Code** extension inside VS Code, which can read your project and run commands
with you. A paid Claude plan gives you enough usage to keep asking as you go.
More at https://claude.com/claude-code.

---

## 6. Install the dev tools

| Tool | Why | Get it |
|---|---|---|
| Git | Version control, cloning repos | https://git-scm.com/downloads |
| Python 3.12 | Runs the scripts | https://www.python.org/downloads/ |
| uv | Fast Python package manager | https://docs.astral.sh/uv/ |
| VS Code | Code editor | https://code.visualstudio.com |
| Claude Code extension | AI helper inside VS Code | VS Code Extensions panel, search "Claude Code" |
| ffmpeg | Audio conversion | `winget install --id Gyan.FFmpeg -e` |

### Windows tip: Smart App Control

Windows Smart App Control can block Python that uv downloads by itself (errors about a
DLL such as `_ssl`). The fix that worked:

1. Install the signed Python 3.12 from python.org.
2. Tell uv to use it: `set UV_PYTHON_PREFERENCE=only-system`
3. Delete the project's `.venv` folder and run `uv sync` again.

Some compiled packages can still be blocked. In that case, look for a pure-Python
alternative (for example the standard library's `urllib` instead of the `openai` package).

---

## 7. Run a model locally

### First: know which app you have

There are two apps from the same company, and they look different. Instructions for
one won't match the other, so check which one you installed before following any guide.

| | **LM Studio** | **LM Studio Bionic** |
|---|---|---|
| What it is | The classic app for downloading and running models | A newer "agent" app built on the same engine |
| Where the server switch is | **Developer** tab, then **Start Server** | **Settings**, then **Local Models**, then **Local Model API** |
| Default address | `http://localhost:1234/v1` | Shown in that setting (mine was `http://localhost:1235/v1`) |

> In this demo I had **Bionic**, while most guides (and my AI helper at first) described
> **LM Studio**. I kept looking for tabs that didn't exist. If menus don't match a
> guide, check which app you're in.

### Steps

1. Install the app (https://lmstudio.ai). This demo used Bionic.
2. Download a chat model. This demo used **Qwen 3.6 35B A3B** (`qwen3.6-35b-a3b`).
3. Download an embedding model: **nomic-embed-text v1.5**
   (`text-embedding-nomic-embed-text-v1.5`).

   > **Two ways to get a model into Bionic.** You can download it from inside Bionic,
   > which is the easy path. In this demo I downloaded Qwen *first*, then installed
   > Bionic, and the model didn't show up on its own. I had to point Bionic at the
   > model I already had before it appeared in the model list.
   >
   > Two parts to it:
   >
   > **a. Put the model file where Bionic looks.** Move or copy the model file you
   > downloaded into the models folder in your user folder. It needs a
   > publisher folder, then a model folder, then the model file inside. Mine was:
   >
   > ```
   > C:\Users\<you>\.lmstudio\models\lmstudio-community\Qwen3.6-35B-A3B-GGUF
   > ```
   >
   > A file left in Downloads is invisible to the app, because it only scans this folder.
   >
   > **b. Pick it in Bionic:**
   > 1. Go to **Assistant**, then **Agent**.
   > 2. At the top, find **Models**. It has two settings: **Root model** and
   >    **Vision subagent model**.
   > 3. Open the **Root model** drop-down (it starts as "No default") and pick your
   >    local model, here **Qwen 3.6**.
   >
   > If your model isn't in that list, Bionic's docs cover this under **Models** ("Choose a Cloud, Local, or Remote Model"
   > and "Download Local Models"): https://lmstudio.ai/docs/bionic/quick-start

4. Chat with the model in the app to check it works.
5. Turn on the **local server** (see the table above for where the switch is).
6. Check the server is up: open `http://localhost:<port>/v1/models` in your browser.
   You should see a list with your model's name. Use that port in your scripts.

## 8. Talk to it from Python

A minimal script using only the standard library:

```python
import json, urllib.request

req = urllib.request.Request(
    "http://localhost:1235/v1/chat/completions",
    data=json.dumps({
        "model": "qwen3.6-35b-a3b",
        "messages": [{"role": "user", "content": "Explain embeddings in two sentences."}],
    }).encode(),
    headers={"Content-Type": "application/json"},
)
print(json.load(urllib.request.urlopen(req))["choices"][0]["message"]["content"])
```

---

## 9. Project: podcast maker

Turns PDFs into a two-host podcast episode, all locally.

1. **Script writer:** the local model writes a short dialogue between two hosts.
2. **Voices:** Kokoro (`kokoro-onnx`) reads each host's lines in a different voice.
   Model files `kokoro-v1.0.onnx` and `voices-v1.0.bin` come from
   https://github.com/thewh1teagle/kokoro-onnx/releases. ffmpeg turns the WAV into an MP3.
3. **Knowledge store:** `pypdf` splits PDFs into chunks, the embedding model turns them
   into vectors, and numpy finds the chunks closest to a topic.
4. **Grounded episode:** pick a topic, pull the top 5 chunks, and the model writes a
   script using only those.

## 10. Project: AI song maker (ACE-Step 1.5)

```
git clone https://github.com/ACE-Step/ACE-Step-1.5.git
cd ACE-Step-1.5
uv sync --python 3.12 --python-preference only-system
uv run acestep
```

Open http://127.0.0.1:7860, click **Initialize Service** (the first time downloads the
model weights), choose **Custom** mode, paste lyrics, describe the style and click
**Generate**. Lyrics in Hindi worked well.

---

## What's next

- One command that runs the whole podcast pipeline
- GitHub Actions to test the code on every push
- Deploying parts of it to Google Cloud
