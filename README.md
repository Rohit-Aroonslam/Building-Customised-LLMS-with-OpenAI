# Building-Customized-LLMs

Assignments completed as part of **Building Customized LLMs with OpenAI**, a Columbia+ course. All credit for the course material, assignment designs, and starter notebooks belongs to the course instructors. This repo holds my completed work and notes.

## Module 1 Assignment: RAG Chatbot on Apple's 10-K Report
`Module 1/`

A Retrieval Augmented Generation (RAG) chatbot that answers questions from Apple's latest 10-K filing. The notebook follows the course steps:
- Download the 10-K from SEC EDGAR and parse the HTML with BeautifulSoup
- Split the text into 2000-character chunks (100 overlap) with LangChain
- Embed the chunks and store them in a FAISS vector index (130 chunks)
- Retrieve the top 3 most similar chunks for a query, and add them to the prompt
- Generate the answer with an LLM, first by hand and then with LangChain's `RetrievalQA` chain

The course notebook uses the OpenAI API. I replaced it with the free Google Gemini API (`gemini-embedding-001` for embeddings, Gemini Flash-Lite for chat), so the notebook runs without paid keys. The pipeline and steps are unchanged.

The notebook downloads the latest 10-K, which is now fiscal year 2026, so answers cover 2024 to 2026 even though the starter text says "2024 report".

## Module 2 Assignment: Fine-Tuning Llama 2 with QLoRA
`Module 2/`

Fine-tunes a 7-billion-parameter Llama 2 model on a 1,000-example subset of the OpenAssistant dataset (`mlabonne/guanaco-llama2-1k`) using a free Colab T4 GPU:
- 4-bit quantization (bitsandbytes) so the model fits in 16 GB of memory
- QLoRA: only small LoRA adapter matrices are trained
- Supervised fine-tuning with `SFTTrainer` from Hugging Face `trl`

The course notebook pins old library versions that no longer install on current Colab. I updated the install step and the `SFTConfig` / `SFTTrainer` setup for current `trl`, and capped the sequence length at 512 tokens to fit the T4's memory.

## Setup
Both notebooks run in [Google Colab](https://colab.research.google.com/). Open a notebook, then:
1. Add your own API key in Colab **Secrets** (key icon in the left sidebar) and turn on **Notebook access**:
   - Module 1: `GOOGLE_API_KEY`, a free key from [Google AI Studio](https://aistudio.google.com/)
   - Module 2: `HF_TOKEN`, an optional read-only [Hugging Face](https://huggingface.co/settings/tokens) token
2. Module 2 only: choose **Runtime → Change runtime type → T4 GPU**.
3. Choose **Runtime → Run all**, or run the cells top to bottom.

No API keys, downloaded filings, or model files are stored in this repo.
