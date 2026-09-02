# YouTube Video Summarizer & Q&A (RAG)

A Gradio app that takes a YouTube video URL, pulls its transcript, and lets you:
1. Get a concise summary of the video
2. Ask follow-up questions about the video's content (answered using retrieval-augmented generation over the transcript)

Built while completing IBM's *RAG and Agentic AI* course. Adapted here to run with your own IBM Watsonx credentials instead of the course's sandbox environment, so it works as a standalone project.

## How it works

1. **Transcript extraction** — `youtube-transcript-api` pulls the video's transcript (prefers a manually-created transcript over an auto-generated one, if both exist).
2. **Summarization** — the full transcript is passed to an IBM Watsonx LLM (`granite-8b-code-instruct`) with a prompt template asking for a single concise summary paragraph.
3. **Chunking & embedding** — for Q&A, the transcript is split into overlapping chunks (`RecursiveCharacterTextSplitter`) and embedded using Watsonx's `slate-30m-english-rtrvr-v2` embedding model.
4. **Retrieval** — chunks are stored in a FAISS vector index. A user's question is embedded and matched against the index to pull the most relevant transcript chunks.
5. **Answer generation** — the retrieved chunks + the question are passed to the LLM via a Q&A prompt template to generate a grounded answer.

This is a basic RAG (retrieval-augmented generation) pipeline applied to video transcripts.

## Setup

**1. Clone and install dependencies**
```bash
git clone <your-repo-url>
cd youtube-video-summarizer
pip install -r requirements.txt
```

**2. Get IBM Watsonx credentials**
You'll need an IBM Cloud account with access to [watsonx.ai](https://www.ibm.com/products/watsonx-ai):
- An **API key** (IBM Cloud → Manage → Access (IAM) → API keys)
- A **Project ID** (create/open a project in watsonx.ai → Project settings)

**3. Configure environment variables**
```bash
cp .env.example .env
```
Then fill in `.env` with your own API key and project ID.

**4. Run the app**
```bash
python app.py
```
Then open the local URL Gradio prints (typically `http://0.0.0.0:7860`).

## Usage

1. Paste a YouTube video URL (must have an available English transcript)
2. Click **Summarize Video** to get a summary
3. Type a question in the question box and click **Ask a Question** to get an answer grounded in the video's content

## Known limitations

- Only supports videos with an available **English** transcript
- Re-embeds the transcript on every question asked (no caching) — fine for demo use, not optimized for repeated/production use
- Uses a code-instruct model (`granite-8b-code-instruct`) for general text tasks; a general-purpose instruct model may give better results for summarization/Q&A
- No handling for very long transcripts beyond basic chunking (extremely long videos may hit context limits)

## Tech stack

- [Gradio](https://www.gradio.app/) — web UI
- [IBM Watsonx.ai](https://www.ibm.com/products/watsonx-ai) — LLM + embeddings
- [LangChain](https://www.langchain.com/) — prompt templates, chains, text splitting
- [FAISS](https://github.com/facebookresearch/faiss) — vector similarity search
- [youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/) — transcript extraction

## Credits

Base pipeline structure adapted from IBM's *RAG and Agentic AI* course (IBM Skills Network). Modified to remove sandbox-specific credential handling and run as a standalone application.
