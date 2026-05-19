# QA Evaluation Report

## Dataset description

The evaluation set is `data/tech_news_qa.csv`, a curated 1,000-example extractive QA slice of CNN tech, entertainment, and digital-culture news from `glnmario/news-qa-summarization`. Each gold answer is a literal substring of the article context.

## Model

Model: `distilbert-base-cased-distilled-squad`  
Hugging Face Hub: https://huggingface.co/distilbert-base-cased-distilled-squad

## Aggregate metrics

Exact match: **34.40%**  
Token-F1: **46.11%**

The 11.71-point gap between EM and F1 suggests the model often lands near the right evidence but misses the exact gold span. That is consistent with extractive QA on news: the model can identify a relevant sentence or entity cluster, but exact answer boundaries and question intent are fragile.

## Failure-mode taxonomy

1. **Distractor entity in the same article.** The model selects a plausible named entity from the same context, but not the entity asked for.
   - `NEWS_0001_Q2`: "Arrest was the director ?"
   - Gold: `Roman Polanski`
   - Predicted: `Los Angeles Superior Court Judge Peter Espinoza`

2. **Wrong answer type from nearby evidence.** The model finds a relevant topical region but returns the wrong semantic type, such as a smaller dollar amount or a date instead of the requested service/name/estimate.
   - `NEWS_0020_Q2`: "How much is it estimated the industry would have lost if the Oscar's had been canceled?"
   - Gold: `400 million dollar`
   - Predicted: `$1m`

3. **Speaker/source chosen instead of the requested content.** For quote and attribution questions, the model sometimes extracts the person or source around the quote rather than the statement itself.
   - `NEWS_0003_Q5`: "What did the film festival president say?"
   - Gold: `"We stand by and await his release and his next masterwork,"`
   - Predicted: `Debra Winger`

## Domain judgment

I would not ship this model as-is for legal contract QA. The model has no no-answer support, weak calibration, and a high exact-span error rate, which are serious issues when users need faithful clause-level extraction. I would only use it in that domain behind retrieval constraints, confidence thresholds, citation display, and human review for consequential answers.
