# Week 2: Fundamental Analyst

## 1. Chunking Observations

The BSE FY2025-26 annual report was successfully converted into smaller text chunks. Most of the text and financial information were extracted properly. However, some tables lost their original formatting, and a few sentences were split between chunks. Some repeated headers and footers were also present.

## 2. Retrieval Evaluation

I tested BM25 and Dense Retrieval using 10 questions from the BSE annual report.

| Metric |  BM25 | Dense |
| ------ | ----: | ----: |
| Hit@5  |   50% |   70% |
| MRR    | 0.325 | 0.445 |

Dense Retrieval performed better than BM25. It found the correct page in the top five results for 7 questions, while BM25 did so for 5 questions. So, I used Dense Retrieval for the fundamental analyst.

## 3. Manual Verification

I checked five claims from the analyst's output against the annual report.

The revenue, PBT and PAT figures were correct. The operating expense figures were also correct, but the analyst mixed up two different margin improvements. The closing cash balance figures and cybersecurity information were also correct.

However, the cash balance figures alone do not prove that operating cash flow was strong.

## 4. Example of an Error

The analyst said that BSE depends on debt because a large amount of debt was raised through its platform. This is not correct. The amount refers to debt raised through BSE's platform, not debt borrowed by BSE itself.

## 5. Possible Improvement

I can improve retrieval by combining BM25 and Dense Retrieval. This may help find relevant information using both exact keywords and similar meanings. I can also improve the analyst's instructions so that it checks the figures and clearly identifies whether they are standalone or consolidated.
