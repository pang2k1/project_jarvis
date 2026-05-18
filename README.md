# project_jarvis
This README is handwritten with no AI used, so pardon my French. 

So this project is an ambitious one. I'm trying to build a locally run AI assistant like J.A.R.V.I.S in Ironman. 

I think the code that can be shared here would only be for the JARVIS interface (co-authored by Anthropic of course 😉), 
other than that, it will be about the system architecture of how each model works together, and what their purposes are. 

The goal of this project is to create an assistant where it is actively following me anywhere, always online, available on mobile (android) and PC. 
The current capabilities are to do normal tasks like productivity stuff on Google Workspace, Local PC Optimization recommendations, Internet Browsing on demand, 
which can be done by voice. 

Please note that for V1.0, the capabilities are super limited, it will feel like you are talking to the first version of ChatGPT -- answer yes, actual execution no. 

I also am very concern about the privacy and security, so what I did is to try and have everythin run locally. No external connections, 
except for Cowork chat that is online and will eventually be sent to Anthropic + the voice AI would send your audio data to Google. 
Basically offline backend and online front-end, so your files in the computers are safe, but your inputs to AI (text and voice data) 
will be collected and send to their providers.

The workflow for V1.0 is super simple.
-   [Online] Claude Cowork: Orchestrator, planner, analyzer
-   [Local] MCP: Ollama
-   [Local] Execution Model: Qwen 2.5:14b
-   [Local] Interface Hosting: localhost on Chrome
-   [Online] Interface Voice: Amazon Polly API via Puter.js
-   [Online] Documentation: Anytype
-   [Online] Connectors: Whatever is available on Claude

V2.0 Plan:
- On Desktop
  - Live dashboard artifact
  - Custom skills
  - Startup on boot
  - Local Whisper STT (replace web speech api for support on Brave browser)
  - GitHub integration, so commit, push, pull, etc.
  - Self-host Puter.js for safety
- On Mobile
  - Make the webapp mimics android native app
  - Voice orb, dashboards, quick actions --> the whole Jarvis' features
  - Cloud LLM via Puter.js -> one-way connection only
    - Privacy rule: local Ollama NEVER uploads to cloud, the cloud LLM is isolated with no access to local PC
    - Auto detection: Home WIFI uses Ollama, mobile data uses cloud LLM
  - TTS: same as webui
  - Hosting: on GitHub ot Puter for accessibility
