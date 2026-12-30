# Tokenizer Economics for Indian Languages (MP-07.1)

## Title
Quantifying Tokenisation Fertility and Its Cost Implications Across Indian Languages

## Problem
Bharatiya bhasha vaparnarya users na English chya tulnet eka ch vakyasathi kityek pat jast paise dyave lagtat, karan standard tokenizers Indian scripts sathi inefficient astat. Ya project madhe 12 kinva tyahun adhik Indian languages sathi major open ani hosted tokenizers chi tokenizer fertility mojun, tyacha cost (rupees per million characters) ani effective context length var kay parinam hoto he dakhvayche ahe. Tyachbarobar, swatacha SentencePiece tokenizer train karun context window ani task accuracy madhe honari sudharna quantify karaychi ahe.

## Text
Ha ek L1-L2 level cha NLP ani LLM Optimization mini project ahe, jyala heavy GPU training chi garaj nahi.
- FLORES-200 madhil parallel sentences vaprun vegveglya bhashanmadhil token count compare karne.
- Script effects ani morphology/agglutination (ud. Hindi/Marathi sarkhi eka ch script, pan vegvegle structure; Malayalam sarkhe extreme cases) yamadhil farak abhyasne.
- Fertility numbers na rupees per million characters madhe convert karun practical API cost analysis banavne.
- Indic corpora var custom SentencePiece tokenizer train karun baseline barobar tulna karne.

## Tech Stack
- Python
- Hugging Face tokenizers, SentencePiece, tiktoken
- IndicNLP library (script normalisation)
- pandas, seaborn

## Sources
- IndicCorp v2 (22 Indian languages monolingual text)
- FLORES-200 (parallel evaluation sentences)
- Mini Project Handbook 2026-27 (AI & DS, Sanjivani University) - MP-07.1
