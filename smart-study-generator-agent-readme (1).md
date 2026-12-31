# Smart Study Generator Agent

**Smart Study Generator Agent** is an AI-powered personal study assistant built with [Langflow](https://www.langflow.org/) (`v1.14.0`). It is designed to help students understand complex subjects, prepare for exams, organize study materials, and monitor their academic progress using a multi-agent workflow powered by **IBM watsonx.ai**.

---

## Architecture & Workflow

The flow consists of **4 nodes** connected sequentially in a pipeline:

```text
Chat Input (User Query & Files)
      │
      ▼  [message → input_value]
Agent 1: Smart Study Generator (Primary)
      │
      ▼  [response → system_prompt]
Agent 2: Smart Study Generator (Secondary / Synthesizer)
      │
      ▼  [response → input_value]
Chat Output (Playground Display)
```

### Edge Connections

| Source Node | Source Handle | Target Node | Target Handle | Data Type |
| :--- | :--- | :--- | :--- | :--- |
| `ChatInput-vgNmF` | `message` | `Agent-hHWv6` | `input_value` | `Message` |
| `Agent-hHWv6` | `response` | `Agent-BmwBB` | `system_prompt` | `Message` |
| `Agent-BmwBB` | `response` | `ChatOutput-FkUd5` | `input_value` | `Message` |

---

## Key Capabilities

Both agents are instructed to act as a friendly, accurate, and student-focused study companion capable of:

1. **Study Notes Generation** – Creates structured notes with introductions, definitions, step-by-step explanations, and examples.
2. **Automatic Summaries** – Condenses long topics or uploaded materials into concise bullet points or short paragraphs.
3. **Flashcard Generation** – Produces clear Question & Answer pairs focusing on definitions, formulas, and key facts.
4. **Practice Questions & Quizzes** – Generates multiple-choice questions (4 options, correct answer, and explanation) tailored to requested difficulty levels.
5. **Exam Preparation** – Organizes short-answer/long-answer questions, key concepts, and revision points based on provided syllabi.
6. **Personalized Study Plans** – Builds realistic daily or weekly study timetables with breaks and revision sessions.
7. **Document & Multimodal Analysis** – Supports uploading study materials (`pdf`, `docx`, `txt`, `md`, `csv`, `json`, `py`, `jpg`, `png`, etc.) via `ChatInput`.
8. **Performance Analysis & Weak Topic Identification** – Evaluates quiz answers/marks provided by the student to calculate scores, highlight weaknesses, and recommend revision activities.
9. **Progress Monitoring** – Tracks completed/pending topics within the session context.

---

## Components Breakdown

### 1. Chat Input (`ChatInput-vgNmF`)

* **Purpose:** Captures user prompts and optional file attachments from the Playground.
* **Message Storage:** Enabled (`should_store_message: true`).
* **Supported File Types:** Documents (`pdf`, `docx`, `txt`, `md`, `csv`, `json`, `html`, `yaml`), Code (`py`, `js`, `ts`, `sql`, `sh`), and Images (`jpg`, `jpeg`, `png`, `bmp`).

### 2. Primary Agent (`Agent-hHWv6`)

* **Default Model:** `ibm/granite-4-h-small` (via **IBM WatsonX**).
* **Built-in Tools:**
  * **Calculator Tool** (`add_calculator_tool: true`): Safe AST-based arithmetic (`+`, `-`, `*`, `/`, `**`).
  * **Current Date Tool** (`add_current_date_tool: true`): Returns the current UTC date.
* **Configuration:** `max_iterations: 15`, `n_messages: 100`, `stream: true`, `handle_parsing_errors: true`.
* **Role:** Processes the incoming student query and generates the initial structured educational response.

### 3. Secondary Agent (`Agent-BmwBB`)

* **Default Model:** `ibm/granite-4-h-small` (via **IBM WatsonX**).
* **Built-in Tools:** Calculator and Current Date enabled.
* **Configuration:** `max_iterations: 15`, `n_messages: 100`, `stream: true`, `handle_parsing_errors: true`.
* **Role:** Receives the output of the primary agent as its `system_prompt` to further refine and deliver the final comprehensive study response. *(Note: To run a standard single-turn query directly into Agent 2, ensure an `input_value` is provided if needed by your Langflow runtime.)*

### 4. Chat Output (`ChatOutput-FkUd5`)

* **Purpose:** Displays the final AI-generated response in the Langflow Playground.
* **Data Cleaning:** Enabled (`clean_data: true`).
* **Message Storage:** Enabled (`should_store_message: true`).

---

## Supported IBM watsonx.ai Models

Both Agent nodes are pre-configured to support tool-calling models from **IBM WatsonX**, including:

* `ibm/granite-4-h-small` *(default)*
* `meta-llama/llama-3-3-70b-instruct`
* `meta-llama/llama-4-maverick-17b-128e-instruct-fp8`
* `mistralai/mistral-medium-2505`
* `mistralai/mistral-small-3-1-24b-instruct-2503`

---

## Setup & Usage

### Prerequisites

* **Langflow** `v1.14.0` or compatible.
* An **IBM watsonx.ai** account with an API Key and Project ID.

### Environment Variables

Before running the flow, configure the following environment variables (or enter them directly in the Agent node settings):

```env
WATSONX_APIKEY=your_ibm_watsonx_api_key
WATSONX_PROJECT_ID=your_ibm_watsonx_project_id
WATSONX_URL=https://eu-de.ml.cloud.ibm.com
```

### Importing the Flow

1. Open your **Langflow** dashboard.
2. Click **New Flow** or **Upload a Flow**.
3. Select `Smart Study Generator Agent.json`.
4. Verify your **IBM WatsonX** credentials in both Agent nodes.
5. Open the **Playground** and start asking study questions!

---

## Metadata

* **Flow Name:** Smart Study Generator Agent
* **Flow ID:** `217024c7-a859-48ed-bbb1-e4994e4758bf`
* **Last Tested Langflow Version:** `1.14.0`