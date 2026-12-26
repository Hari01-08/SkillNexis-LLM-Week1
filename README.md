# Prompt evaluation and AI text summarization

**Hariharan J R** · Skill Nexis · Generative AI & LLM Development · Week 1

How much does a clearer prompt help? In one test, the model invented a $45 registration fee. Asking it to answer “Unknown” when the passage omitted the fee prevented that error. In another test, even a detailed prompt selected the old room number.

[Read the assignment and results](Assignment.md) · [View the executed notebook](AI_Text_Summarizer.ipynb) · [Inspect the five summaries](results/summaries.csv)

## Results from the saved run

| Check | Basic prompts | Revised prompts |
| --- | ---: | ---: |
| Correct target answer | 3/10 | 6/10 |
| Followed task and format | 9/10 | 8/10 |

All five final summaries contained only claims supported by their passages and fit the requested limits. These are small development examples. The [comparison data](results/prompts.csv) includes the errors and the reasons for each score.

## Run in Google Colab

1. Download [the notebook](AI_Text_Summarizer.ipynb). Open [Google Colab](https://colab.research.google.com/) and choose **File → Upload notebook**.
2. Choose **Runtime → Run all**. The first run downloads [FLAN-T5 Base](https://huggingface.co/google/flan-t5-base), about 1 GB. A CPU is enough. No API key or separate dataset is needed.
3. Find **Try your own text**, replace `my_text`, choose `max_words` from 8 to 80 and run that cell again.

## Run locally

Use Python 3.11 or 3.12 in a fresh virtual environment. From this directory run

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab AI_Text_Summarizer.ipynb
```

The saved run used Python 3.12, PyTorch 2.8.0 on CPU and Transformers 4.57.3. Outputs may vary by hardware. If an output changes, the notebook flags it for review before reusing its score.

## How the summarizer works

FLAN-T5 writes a short draft. Python uses the draft's keywords to rank the original sentences, gives extra weight to context and numbers, then returns up to two source sentences within the word limit. The notebook shows the draft and final summary together in each example. This makes factual checks easier, although the selected sentences can leave out context.
