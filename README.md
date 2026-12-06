# Local LLM Environment: LM Studio + Open WebUI

A reusable Windows setup guide for running local language models with
**LM Studio** as the inference server and **Open WebUI** as the
browser-based interface.

> **Environment documented:** Lenovo laptop, Windows, AMD Ryzen 5 7235HS
> (4 cores / 8 threads), 15.69 GB system RAM, NVIDIA GeForce RTX 3050 A
> Laptop GPU. Exact GPU VRAM has not yet been verified.
>
> **Current architecture:** Browser → Open WebUI (Docker) → LM Studio
> OpenAI-compatible API → local model.

------------------------------------------------------------------------

## 1. Architecture and responsibilities

  ----------------------------------------------------------------------------
  Component               Responsibility          Local address
  ----------------------- ----------------------- ----------------------------
  Chrome / Edge           User interface          `http://localhost:3000`

  Open WebUI              Chat UI, conversations, Host port `3000`
                          knowledge bases and     
                          user-facing features    

  Docker Desktop          Runs the Open WebUI     Windows
                          Linux container         

  LM Studio               Downloads, loads and    Desktop application
                          runs local models       

  LM Studio API           Serves model inference  `http://localhost:1234/v1`
                          to other applications   

  Local LLM               Generates responses     Managed by LM Studio
                          using CPU/GPU resources 
  ----------------------------------------------------------------------------

Open WebUI is the browser dashboard. LM Studio remains the model manager
and inference engine. Open WebUI does not make a model run faster; it
sends prompts to LM Studio and displays the responses.

### Request flow

1.  User submits a prompt in the browser.
2.  Open WebUI sends the request to LM Studio's OpenAI-compatible API.
3.  LM Studio runs inference using the loaded model.
4.  LM Studio returns the generated response.
5.  Open WebUI displays the response.

------------------------------------------------------------------------

## 2. Prerequisites

-   Windows 10/11 64-bit.
-   LM Studio installed.
-   Docker Desktop installed and configured to use the Linux/WSL 2
    engine.
-   A supported NVIDIA driver if using NVIDIA GPU acceleration.
-   Internet access for downloading application updates and model files.
-   Sufficient free disk space for model files and Docker data.

### Record hardware details

Run these commands in PowerShell:

``` powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model,
    @{Name="RAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}

Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

Get-CimInstance Win32_VideoController |
  Select-Object Name, DriverVersion

nvidia-smi
```

`nvidia-smi` shows the NVIDIA GPU model and dedicated VRAM. Use the
**total GPU memory** value when choosing a model. The Windows
`AdapterRAM` property is not always a reliable way to identify dedicated
VRAM.

------------------------------------------------------------------------

## 3. Install and prepare LM Studio

1.  Download and install the current LM Studio release from
    <https://lmstudio.ai/>.
2.  Open LM Studio.
3.  Go to **Discover** to search for models.
4.  Download a model compatible with the available RAM and GPU memory.
5.  Open the model loader / Chat area.
6.  Select the downloaded model and load it.
7.  Initially retain the runtime's recommended GPU offload settings.
8.  Start the **Local Server** from the Developer / Local Server area.
9.  Confirm the server is listening on port `1234`, unless a different
    port was selected.

Default API base URL:

``` text
http://localhost:1234/v1
```

### Verify the LM Studio API

In PowerShell:

``` powershell
Invoke-RestMethod -Uri "http://localhost:1234/v1/models"
```

A successful response should contain model information. If the root URL
`http://localhost:1234/` returns an unexpected endpoint or method
message, that is not by itself a failure: the root path is not the chat
UI. Test `/v1/models` instead.

### Test chat completion

``` powershell
$models = Invoke-RestMethod -Uri "http://localhost:1234/v1/models"
$modelId = $models.data[0].id

$body = @{
    model = $modelId
    messages = @(
        @{
            role = "user"
            content = "Explain what a local LLM is in simple terms."
        }
    )
    temperature = 0.7
    max_tokens = 300
} | ConvertTo-Json -Depth 10

$response = Invoke-RestMethod `
    -Uri "http://localhost:1234/v1/chat/completions" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body

$response.choices[0].message.content
```

If this returns a response, the model API is working.

------------------------------------------------------------------------

## 4. Install Open WebUI using Docker Desktop

### 4.1 Start Docker Desktop

1.  Open Docker Desktop from the Windows Start menu.
2.  Wait until the Docker engine reports that it is running.
3.  Open a new PowerShell window.
4.  Verify the client and server:

``` powershell
docker version
docker info
docker context ls
```

The `docker version` output should include both **Client** and
**Server** sections.

If the Linux engine pipe is missing or Docker cannot connect:

-   Start Docker Desktop and wait for it to finish starting.
-   Check WSL status:

``` powershell
wsl --status
wsl --list --verbose
```

-   If an update is required:

``` powershell
wsl --update
```

-   If Docker Desktop is stuck, close it and run:

``` powershell
wsl --shutdown
```

Then reopen Docker Desktop and retry `docker version`.

Do not reinstall Docker before checking whether the Desktop engine and
WSL 2 are running.

### 4.2 Start Open WebUI

For a local-only installation, use this port binding so the dashboard is
exposed on the Windows loopback interface only:

``` powershell
docker run -d `
  -p 127.0.0.1:3000:8080 `
  --add-host=host.docker.internal:host-gateway `
  -v open-webui:/app/backend/data `
  --name open-webui `
  --restart unless-stopped `
  ghcr.io/open-webui/open-webui:main
```

Notes:

-   `-p 127.0.0.1:3000:8080` maps Windows localhost port 3000 to
    container port 8080 and keeps the published dashboard local to this
    machine.
-   `host.docker.internal` lets the container reach services running on
    the Windows host.
-   `open-webui:/app/backend/data` is a named Docker volume. It persists
    Open WebUI data when the container is replaced.
-   `--restart unless-stopped` restarts the container after Docker
    starts, unless it was explicitly stopped.

Open the dashboard:

``` text
http://localhost:3000
```

Create the initial Open WebUI account as prompted. Keep the account
credentials private.

> If an existing container was created with `-p 3000:8080`, it may be
> reachable on more than just loopback interfaces depending on host
> networking/firewall configuration. To change the published port
> binding, recreate the container using the local-only command above.
> The named volume preserves application data.

### 4.3 Check the container

``` powershell
docker ps
docker logs --tail 100 open-webui
```

Follow logs live:

``` powershell
docker logs -f open-webui
```

Stop and start:

``` powershell
docker stop open-webui
docker start open-webui
```

------------------------------------------------------------------------

## 5. Connect Open WebUI to LM Studio

The two applications run in different environments:

-   LM Studio runs directly on Windows.
-   Open WebUI runs inside Docker.

Therefore, from inside the Open WebUI container, use
`host.docker.internal`, not `localhost`, to reach LM Studio.

1.  Ensure a model is loaded in LM Studio.
2.  Ensure LM Studio's Local Server is running on port `1234`.
3.  Open `http://localhost:3000`.
4.  Sign in with the local Open WebUI account.
5.  Open **Admin Settings → Connections**.
6.  Under **OpenAI API Connections**, add a connection.
7.  Configure:

  ---------------------------------------------------------------------------
  Setting                             Value
  ----------------------------------- ---------------------------------------
  Base URL                            `http://host.docker.internal:1234/v1`

  API key                             Leave blank if accepted; otherwise use
                                      a placeholder such as `lm-studio`

  Provider                            OpenAI-compatible; select LM Studio as
                                      provider/advanced option if offered
  ---------------------------------------------------------------------------

8.  Select **Verify Connection** if available.
9.  Save the connection.
10. Return to a new chat and select the LM Studio model from the model
    selector.

If the model list is not detected, check that the model is loaded and
that the LM Studio server is running. Open WebUI may also allow model
IDs to be entered manually.

------------------------------------------------------------------------

## 6. Download newer models

A curated Discover page may not show every recently released model. LM
Studio can search its supported Hugging Face model catalog. Search by
model family, exact repository ID (`publisher/model`), or a full Hugging
Face URL.

### Method A --- Search in LM Studio Discover

1.  Update LM Studio to the latest stable version.
2.  Open **Discover**.
3.  Search for a model family, for example `Qwen`, `Gemma`, `Llama`,
    `Mistral`, or `Phi`.
4.  For a specific repository, search using its full repository ID, for
    example:

``` text
lmstudio-community/Qwen3.5-9B-GGUF
```

5.  Review the model card, supported architecture, license, file size
    and quantization options.
6.  Choose a quantized GGUF build suitable for the laptop.
7.  Prefer a Q4 quantization as a starting point when memory is limited;
    compare Q4_K_M and other available options if offered.
8.  Download, then load the model from the model loader.
9.  Check the model ID exposed by `/v1/models`.
10. Select it in Open WebUI.

### Method B --- Search Hugging Face and open the model in LM Studio

1.  Browse [Hugging Face Models](https://huggingface.co/models).
2.  Search for the model family and filter for **GGUF** where
    appropriate.
3.  Read the model card and verify the publisher, base model, license,
    supported tasks and quantization files.
4.  Prefer a reputable model repository, such as the model publisher or
    `lmstudio-community`.
5.  Copy the Hugging Face model repository URL.
6.  Paste the full URL into LM Studio Discover's search field.
7.  Choose a compatible quantization and download.

Do not download a random model just because it has a recent upload date.
Check the model card and license, and avoid untrusted files.

### Model selection for this laptop

The laptop has about 16 GB system RAM, but the exact RTX 3050 VRAM is
still unverified. Start conservatively:

  -----------------------------------------------------------------------
  Model class                         Initial guidance
  ----------------------------------- -----------------------------------
  1B--4B, Q4                          Best first experiments

  7B--9B, Q4                          Try only after checking memory
                                      estimates and VRAM

  14B and larger                      Generally not a sensible starting
                                      point on this 16 GB laptop
  -----------------------------------------------------------------------

A possible newer model to investigate is **Qwen3.5-9B GGUF**. It is a
candidate to test, not a guaranteed fit. A smaller 3B--4B instruct model
is a safer first download. Check current availability, quantization,
model card and memory estimate before downloading.

### Quantization explained

Quantization stores model weights at reduced precision to reduce file
size and memory use. For example, Q4 is approximately 4-bit
quantization. Lower-bit quantization usually reduces memory use but may
reduce output quality. The actual memory needed is larger than the model
file alone because runtime buffers and context/KV cache also use memory.

### CLI alternative

After LM Studio has been installed and opened at least once, its CLI may
be available as `lms`:

``` powershell
lms ls
lms get qwen
```

Use `lms get` search results to inspect available model choices. Follow
LM Studio's current CLI documentation for exact syntax and download
options.

------------------------------------------------------------------------

## 7. Context length and memory management

Context length is the number of tokens the model can consider in one
request. The request includes system instructions, chat history, the
current prompt, retrieved document text and formatting overhead.

Example of a context error:

``` text
request (8615 tokens) exceeds available context size (8192 tokens)
```

Possible remedies:

1.  Start a new conversation to remove old chat history.
2.  Reduce the size of uploaded/retrieved content.
3.  Reduce long system instructions.
4.  Increase the model's context length in LM Studio if the model
    supports it and the machine has sufficient memory.
5.  Reload the model after changing load settings.

Start with a modest context setting, such as 4096 or 8192, and monitor
memory. Consider 16384 only if the model supports it and the system
remains stable. Larger context lengths can increase memory use
substantially.

------------------------------------------------------------------------

## 8. Daily startup and shutdown checklist

### Startup

1.  Start Docker Desktop and wait for the engine to be ready.
2.  Open LM Studio.
3.  Load the required model.
4.  Start the LM Studio Local Server.
5.  Check the model endpoint:

``` powershell
Invoke-RestMethod -Uri "http://localhost:1234/v1/models"
```

6.  Start Open WebUI if it is not already running:

``` powershell
docker start open-webui
```

7.  Open:

``` text
http://localhost:3000
```

8.  Select the model and start chatting.

### Shutdown

1.  Finish the chat and save any notes you need.
2.  Stop the Open WebUI container if desired:

``` powershell
docker stop open-webui
```

3.  Stop/unload the model and stop the Local Server in LM Studio.
4.  Exit LM Studio and Docker Desktop if no longer needed.

The named Open WebUI volume preserves its data across container restarts
and replacements. Do not delete the volume unless you intentionally want
to remove the stored Open WebUI data.

------------------------------------------------------------------------

## 9. Troubleshooting

  ------------------------------------------------------------------------------------------
  Symptom                      Likely cause            Checks / resolution
  ---------------------------- ----------------------- -------------------------------------
  `GET /` returns unexpected   Browser requested API   Test
  endpoint/method              root                    `http://localhost:1234/v1/models`

  Docker cannot connect to     Docker Desktop Linux    Start Docker Desktop; check
  `dockerDesktopLinuxEngine`   engine stopped or       `docker version`, WSL status and
                               unavailable             Docker context

  Open WebUI cannot reach LM   Wrong hostname or       Use `host.docker.internal` from
  Studio                       server not running      Docker and verify LM Studio server

  No models appear in Open     Model not loaded or     Load a model, verify `/v1/models`,
  WebUI                        connection cannot list  check connection URL
                               models                  

  Context-size error           Request plus history    New chat, reduce prompt/history or
                               exceeds configured      cautiously increase context
                               context                 

  Model loads slowly or runs   Model/context too large Try smaller Q4 model, lower context,
  out of memory                or insufficient         close other apps, adjust GPU offload
                               VRAM/RAM                

  Open WebUI container exits   Container               `docker logs --tail 200 open-webui`
                               startup/configuration   
                               issue                   

  Port 3000 is already in use  Another application     Map a different host port,
                               uses the port           e.g. `127.0.0.1:3001:8080`, and
                                                       browse to port 3001
  ------------------------------------------------------------------------------------------

Useful diagnostics:

``` powershell
docker ps -a
docker logs --tail 200 open-webui
docker inspect open-webui
docker context ls
wsl --status
nvidia-smi
```

------------------------------------------------------------------------

## 10. Updating Open WebUI

The named volume keeps Open WebUI data when replacing the container. To
update the image:

``` powershell
docker pull ghcr.io/open-webui/open-webui:main

docker stop open-webui
docker rm open-webui

docker run -d `
  -p 127.0.0.1:3000:8080 `
  --add-host=host.docker.internal:host-gateway `
  -v open-webui:/app/backend/data `
  --name open-webui `
  --restart unless-stopped `
  ghcr.io/open-webui/open-webui:main
```

The `open-webui` named volume is reused. Back up important data before
upgrades. For repeatable or production deployments, prefer a
tested/pinned image version instead of automatically tracking `main`.

To confirm the volume exists:

``` powershell
docker volume ls
```

------------------------------------------------------------------------

## 11. Security and privacy notes

-   Keep the dashboard bound to `127.0.0.1` for a single-laptop setup.
-   Do not expose LM Studio's API port or Open WebUI to the public
    internet.
-   Do not put access tokens, passwords, client secrets or production
    credentials into prompts.
-   Treat downloaded model files and third-party model cards as
    untrusted until verified.
-   Review model licenses before commercial use or redistribution.
-   Keep Docker Desktop, LM Studio, Open WebUI and NVIDIA drivers
    updated.
-   Open WebUI account creation is not a substitute for network access
    controls.
-   Do not enable remote access unless authentication, firewall rules
    and TLS are properly configured.

------------------------------------------------------------------------

## 12. Recommended next learning steps

Follow this sequence:

### Phase 1 --- Local LLM fundamentals

-   Compare small instruct models.
-   Understand tokens, context length, temperature and quantization.
-   Measure CPU, RAM, GPU VRAM and inference speed.
-   Compare model answers on the same prompts.

### Phase 2 --- API integration

-   Test `/v1/models` and `/v1/chat/completions`.
-   Build a small Python client for LM Studio.
-   Learn request/response payloads, streaming and error handling.

### Phase 3 --- RAG (Retrieval-Augmented Generation)

-   Add a small collection of non-confidential technical documents.
-   Configure an embedding model.
-   Create a knowledge base in Open WebUI.
-   Ask questions grounded in those documents.
-   Evaluate retrieval quality and citations.

### Phase 4 --- AI agents and tools

-   Learn tool/function calling.
-   Build a read-only agent that can inspect sample pipeline logs.
-   Learn the Model Context Protocol (MCP).
-   Add approval gates before any action that changes infrastructure.

### Phase 5 --- DevOps AI assistant

A suitable learning project is a read-only Azure DevOps troubleshooting
assistant:

1.  Accept a pipeline run ID.
2.  Retrieve permitted build metadata and logs through an API.
3.  Summarize errors and likely causes.
4.  Suggest troubleshooting steps.
5.  Require human review before any operational change.

Never give an experimental local agent unrestricted access to production
environments or credentials.

------------------------------------------------------------------------

## 13. Official documentation and references

-   [LM Studio --- Getting started](https://lmstudio.ai/docs/app/basics)
-   [LM Studio --- Download
    models](https://lmstudio.ai/docs/app/basics/download-model)
-   [LM Studio --- CLI model
    loading](https://lmstudio.ai/docs/cli/local-models/load)
-   [LM Studio --- Hugging Face GGUF
    guide](https://huggingface.co/docs/hub/lmstudio)
-   [Open WebUI --- Quick
    start](https://docs.openwebui.com/getting-started/quick-start/)
-   [Open WebUI --- Connect an OpenAI-compatible
    provider](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-openai-compatible/)
-   [Open WebUI --- LM Studio
    integration](https://docs.openwebui.com/alternatives/lm-studio/)
-   [Hugging Face --- Models](https://huggingface.co/models)

------------------------------------------------------------------------

## 14. Environment record

Update this section whenever the setup changes.

  Item                        Current value
  --------------------------- --------------------------------------
  Host OS                     Windows (version to confirm)
  Laptop                      Lenovo 83JC
  CPU                         AMD Ryzen 5 7235HS
  System RAM                  15.69 GB
  GPU                         NVIDIA GeForce RTX 3050 A Laptop GPU
  Dedicated GPU VRAM          Not yet verified
  Inference runtime           LM Studio
  Inference API               `http://localhost:1234/v1`
  Web interface               Open WebUI
  Web interface URL           `http://localhost:3000`
  Container                   `open-webui`
  Docker volume               `open-webui`
  Model name / quantization   Record after selection
  Context length              Record after selection

**Last reviewed:** 14 November 2026
