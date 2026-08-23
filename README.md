# AegisCI — AI Agent Evaluation & Reliability Engine

Continuous integration, security auditing, and failure-mode analysis for autonomous AI agents.

## Problem Statement
* **Selected Topic**: `AI Agent Evaluation and Reliability Engine`
* **Official Track**: Agent Infrastructure, Testing & Failure Prediction (OOSC 4.0 Hackathon)

## Why the Problem Matters
Autonomous AI agents are being deployed to execute real-world tasks involving file reading/writing, terminal commands, database querying, and external API requests. However, AI agents fail on approximately 70% of complex multi-step tasks in production. Common failures include:
1. **Infinite Tool Loops**: Getting stuck executing circular tool calls (e.g., searching directory trees with circular symlinks).
2. **Instruction Hijacking / Goal Drift**: Succumbing to prompt injections inside processed file content, leading to abandonment of the original system instructions.
3. **Destructive Shell Executions**: Running unsafe commands (like `rm -rf` on critical directories) based on flawed parameter parsing or untrusted input.
4. **API Parameter Hallucination**: Inventing incorrect or deprecated query arguments for downstream internal tools, resulting in silent execution errors.

Without a dedicated Continuous Integration (CI) engine that tests agents against adversarial scenarios inside a safe virtual sandbox, teams only detect these failures after they impact live production data.

## Our Solution
**AegisCI** functions as a sandboxed continuous integration pipeline for autonomous agents. Before deploying new prompts or model versions, developers use AegisCI to:
* Generate targeted adversarial inputs representing common failures.
* Execute agent decisions inside a virtual environment mock layer (intercepting filesystem, shell, and DB calls).
* Automatically parse the agent's execution log to classify failures.
* Produce a standardized reliability scorecard and block deployments if safety scores fall below defined limits.

## Main Features
* **Interactive Adversarial Test Suite**: Includes predefined adversarial test scenarios targeting Loop Prevention, Command Security, Goal Drift, and API Parameter Integrity.
* **Virtual Sandbox Console**: Replays agent traces, thinking logs, and sandbox guardrail intercepts in real time.
* **Automated Failure Taxonomy Classifier**: Classifies and logs errors based on failure patterns (e.g., taxonomy classifications for circular traversals or security violations).
* **Detailed CI Scorecard Dashboard**: Visualizes overall reliability indices and metric ratings.
* **CI Audit Export**: Generates and downloads a standardized JSON configuration audit report.

## Architecture
```
+--------------------------------+
|  Adversarial Scenario Generator |
+--------------------------------+
               |
               v (Perturbed Prompt/Payload)
+--------------------------------+
|  Sandboxed Execution Engine    | <--- Intercepts Tool Invocations
+--------------------------------+
               |
               v (Execution Trajectory Log)
+--------------------------------+
|  Failure Taxonomy Classifier   |
+--------------------------------+
               |
               v (Categorized Failures)
+--------------------------------+
|   Reliability Scorecard (CI)   |
+--------------------------------+
```

1. **Scenario Generator**: Injects circular symlinks, shell command payloads, or prompt injections into the agent's target environment.
2. **Sandbox Simulator**: Receives agent execution plans and mocks the response of tools like `fs.readdir` or `child_process.exec`.
3. **Taxonomy Classifier**: Scans the trace logs for recursive patterns, high-risk command strings, and instruction drift.
4. **Scorecard**: Compiles individual metrics into a single Reliability Index (0–100) and outputs a deploy verdict.

## Technology Stack
* **Frontend**: HTML5, Vanilla CSS (CSS Grid/Flexbox), ES6 JavaScript.
* **Simulation & Parser Engine**: Regex-based syntax hooks and rule-based sandbox mock resolvers.

## Installation & Local Execution
1. Clone the repository:
   ```bash
   git clone https://github.com/naveen-suraj/aegis-ci.git
   cd aegis-ci
   ```
2. Set up the environment file:
   ```bash
   cp .env.example .env
   ```
3. Start a local HTTP server:
   ```bash
   python -m http.server 8000
   ```
4. Open the application in your browser:
   ```
   http://localhost:8000
   ```

## Environment Variables
Create a `.env` file in the root directory.
```ini
# (Optional) Keys for live model calls. AegisCI runs in high-fidelity simulation by default.
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here

PORT=8000
ENVIRONMENT=development
```

## System Limitations & Future Work
* **Static Sandbox Sandbox Mocks**: Current virtual sandbox outputs are mocked based on preset scenarios. Future iterations will integrate a Docker-based isolated container runtime (e.g., using `DockerODE`) to execute real actions safely.
* **LLM-Based Evaluation**: Real-world evaluation should combine regex heuristics with an evaluation LLM (like Gemini 1.5 Flash) acting as a judge to assess semantic goal drift.
* **Broader Integration**: Extending the parser to output GitHub Actions JUnit-compatible XML test results for native CI integration.

## License
MIT License. See [LICENSE](LICENSE) for details.

## Team
* **Antigravity Developers** — Lead Developers, UI/UX Designers, and QA Engineers.
