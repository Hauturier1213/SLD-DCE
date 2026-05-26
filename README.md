# SLD-DCE: A Multilingual Tool-Calling Data Synthesis Framework via Semantic-Logic Decoupling and Dual-Control Environment

This repository contains the official anonymous release of prompt templates and dataset samples for the paper **"SLD-DCE: A Multilingual Tool-Calling Data Synthesis Framework via Semantic-Logic Decoupling and Dual-Control Environment"**.  

To facilitate the double-blind review process, we provide comprehensive system prompts and human-verified training data samples across three typologically diverse languages/dialects: Russian (ru), Malay (ms), and Cantonese (yue).



---



## 📂 Repository Structure

```text
.
├── README.md
├── data/
│   ├── SLD_DCE_ru_sample.jsonl             # OpenAI Message format for Russian
│   ├── SLD_DCE_ru_sharegpt_sample.jsonl    # ShareGPT format for Russian (Fine-tuning ready)
│   ├── SLD_DCE_ms_sample.jsonl             # OpenAI Message format for Malay
│   ├── SLD_DCE_ms_sharegpt_sample.jsonl    # ShareGPT format for Malay (Fine-tuning ready)
│   ├── SLD_DCE_yue_sample.jsonl            # OpenAI Message format for Cantonese
│   └── SLD_DCE_yue_sharegpt_sample.jsonl   # ShareGPT format for Cantonese (Fine-tuning ready)
└── prompts/
    ├── agent_simulator_prompt.md           # System prompt for the Agent Simulator (SLD Strategy)
    └── user_simulator_prompt.md            # System prompt for the User Simulator (CoT & Persona)
```



## 🔴 Prompts Specification

The `prompts/` directory contains the complete backbone prompts used in our multi-agent simulation framework. These templates implement our **Semantic and Logic Decoupling (SLD)** strategy to resolve API corruption and language mismatch issues:

1. **`agent_simulator_prompt.md`**: Enforces strict English constraints on internal reasoning chains and structured tool-calling JSON payloads, while dynamically adapting the conversational response to the localized target language.
2. **`user_simulator_prompt.md`**: Implements a Chain-of-Thought (CoT) setup to simulate human user behavior (emotions, urgency, and communication styles) and restricts the interactive dialogue entirely within the target language.

*Note: In both files, the core SLD constraints and structural boundaries are highlighted or clearly labeled for ease of review.*

## 📊 Data Specification

To ensure maximum compatibility and readability, the `data/` directory provides our synthesized interaction trajectories in two standard formats.

### 1. Standard Message Format (`*_sample.jsonl`)

This format follows the standard OpenAI API schema (`role`, `content`, `tool_calls`). It clearly illustrates our **Dual-Control Environment (DCE)** mechanism, where *both* the agent and the user can invoke tools.

**Example Snippet (Russian):**

```json
"dialogue": [
  {
    "role": "user",
    "content": "Здравствуйте! У меня проблемы с мобильным интернетом...",
    "tool_calls": null
  },
  {
    "role": "assistant",
    "content": "",
    "tool_calls": [
      {
        "id": "call_00_MOSQgjWmcdfaSzr0rE6SxJvo",
        "name": "get_customer_by_phone",
        "arguments": "{\"phone_number\": \"555-123-2002\"}"
      }
    ]
  },
  {
    "role": "assistant",
    "content": "Отлично, я нашел вашу учетную запись. Теперь давайте проверим статус...",
    "tool_calls": null
  },
  {
    "role": "user",
    "content": "Хорошо, я проверю настройки на телефоне. Пожалуйста, подождите минуту.",
    "tool_calls": [
      {
        "id": "call_00_XPhQgXJOiqPuAeFiMLlE2gPB",
        "name": "check_network_status",
        "arguments": "{}"
      }
    ]
  }
]
```

### 2. ShareGPT Fine-Tuning Format (`*_sharegpt_sample.jsonl`)

This format is transformed specifically for immediate downstream fine-tuning. It aligns with popular instruction-tuning frameworks (e.g., Llama-Factory), encapsulating the `tools` definitions and mapping the multi-turn, multi-agent interactions into flat conversational arrays (`messages` / `conversations`) optimized for LLM supervised fine-tuning.

### 🔍 Key Dataset Features:

1. **Semantic and Logic Decoupling (SLD)**: As shown in the snippet above, the `"content"` contains natural, localized conversational text in the target language (e.g., Russian). However, the `"tool_calls"` array—including function names and arguments—remains strictly in English. This design completely eliminates execution crashes caused by accidental translation of API parameters.
2. **Dual-Control Actions**: Unlike standard datasets where only the agent calls tools, our trajectories show **both roles** actively interacting with the environment:
    - **`assistant`** executes backend digital APIs (e.g., `get_customer_by_phone`).
    - **`user`** executes asynchronous frontend device actions (e.g., `check_network_status`).
3. **Grounded Reasoning**: The subsequent natural language responses from both the User and the Agent are directly conditioned on the deterministic execution feedback received from the underlying sandbox environment.

## 🔒 Anonymity Compliance

In strict adherence to the double-blind review policies of the conference:

- All explicit references to authors, affiliations, and tracking funding codes have been completely removed.
- Git commit histories and metadata within this repository have been fully scrubbed and anonymized.
- The full source code implementation, hardware setup specifications, and the complete unified multi-lingual dataset will be made fully public upon the paper's formal acceptance.