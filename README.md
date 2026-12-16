# LLM for GenAI: Assignment 1

## Assignment 1A (Variant 4, Clinical Protocol Lookup Assistant)

Contents:

- `LLM_For_GenAI_A1.ipynb`: the full pipeline (A1 extraction and cleaning, A2 tokenization and packing, A3 architecture audit, A4 CPT, A5 perplexity and forgetting, B1 instruction dataset, B2 QLoRA Adapter B, B3 comparison), with inferences after every step.
- `Raw_dataset/`: the 27 source PDFs (19 NICE, 8 WHO).
- `assignment_1a_data/domain_corpus/*.txt`: the 27 cleaned documents produced by A1.
- `assignment_1a_data/clinical_qa_pairs.jsonl`: 135 curated question-answer pairs (5 per source document, each ending with the Variant 4 disclaimer). B1 checks them and writes `instruction_dataset.jsonl` plus the 108 / 27 training and evaluation splits.

### Running it

1. Open `LLM_For_GenAI_A1.ipynb` in Jupyter or VS Code with this repository as the working directory and select a CUDA-enabled GPU runtime.
2. Run the notebook cells from top to bottom. The first cell installs the required Python packages.

The notebook reads PDFs and Q&A data from the local `Raw_dataset/` and `assignment_1a_data/` folders; it does not clone the repository or mount cloud storage. Qwen2.5-0.5B is downloaded from Hugging Face. Every run writes to a new timestamped folder under `runs/LLM_For_GenAI_Assignment_1A/`, so no earlier checkpoint or result is reused. The last cell collects the submission files into `submission/` in that folder and can export the HTML.
