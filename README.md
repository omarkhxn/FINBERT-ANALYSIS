# Transformer-Based Event Extraction from Financial News Articles

> **In plain words:** For my dissertation I trained an AI model (FinBERT) to read financial news and tag it positive, negative or neutral. It was right about 75% of the time. I then checked whether the news moved the S&P 500, and found no significant effect.
---
## Abstract
In the modern era of information abundance, financial news plays a pivotal role in shaping investment decisions and market trends. 
Financial news articles contain valuable insights into market events, company performance, and economic indicators. 
Extracting relevant events from these articles is essential for investors, analysts, and traders. 
Traditional event extraction methods struggle with the complexity and nuance of natural language, which motivates the use of transformer-based models.

This project uses transformer models, particularly BERT and its successors, to identify and classify events in financial news. These events include earnings reports, mergers and acquisitions, and economic indicators such as unemployment rates and GDP growth. 
A pre-trained model is fine-tuned on annotated financial news data. It captures both **explicit** and **implicit** event mentions, and the attention mechanism offers some interpretability. 
The approach is adaptable to different financial domains and scales well.
---

**Research questions:**

1. How accurately can fine-tuned transformer models extract events from financial news?
2. Can they detect implicit event mentions that rule-based systems miss?
3. What does the attention mechanism reveal about which text drives predictions?

---

## What I built

The dissertation sets out an event extraction approach. The analysis I ran (chapter 4 of `Dissertation 1.0.docx`) is a sentiment version of it:

1. **Data:** two public Kaggle datasets: CNBC financial news articles, and S&P 500 daily prices (trimmed to 2007 to 2020).
2. **Cleaning:** dropped the 32 articles with no description, joined title and description, lower-cased the text, removed URLs and symbols, and shortened very long descriptions to 250 tokens with GPT-3.5 Turbo.
3. **Labels:** labelled each article positive, negative or neutral with GPT-3.5 Turbo, then spot-checked the labels.
4. **Fine-tuning:** fine-tuned FinBERT (a BERT model pre-trained on financial text) on the labelled articles. Split: about 81% training, 10% test, 9% validation, keeping the label mix in each split.
5. **Market link:** predicted a sentiment for every article, matched articles to S&P 500 trading days, and measured the cumulative abnormal return (CAR) around positive and negative news.

## Results

- Validation accuracy: about 75.5%. Test accuracy: about 75%.
- Average CAR around positive news: about 0.40%. Around negative news: about 0.16%. The differences were not statistically significant, so the analysis does not show that news sentiment moves the S&P 500.

## Limitations

- The labels came from GPT-3.5 Turbo, not from people, so the model learned to copy those labels.
- No rule-based or classic machine learning baseline was run, so there is no comparison against simpler methods.
- The dataset is small for this task, and the market test found no significant effect.

## Files

- `Dissertation 1.0.docx`: the full dissertation.
- `FinBERT-master/`: notebooks for cleaning, preprocessing, fine-tuning and the S&P 500 analysis, plus the cleaned data in `archive/`.
