# Week 2 – Fundamental Analyst

## 1. Chunking Observations

I downloaded the BSE FY2025-26 annual report and converted it into smaller chunks. Most of the text was extracted properly. I did notice that some tables lost their formatting, and a few sentences were split across different chunks. There were also some repeated headers and footers.

## 2. Retrieval Evaluation

I tested both BM25 and Dense Retrieval with 10 questions from the annual report.

| Metric |  BM25 | Dense |
| ------ | ----: | ----: |
| Hit@5  |   50% |   70% |
| MRR    | 0.325 | 0.445 |

Dense Retrieval gave better results. It found the expected page in the top five results for 7 questions, while BM25 found it for 5. So I went ahead with Dense Retrieval for the analyst.

## 3. Manual Verification

I picked five claims from the analyst's output and checked them against the annual report.

Most of the figures were correct. The revenue, PBT and PAT numbers matched the report. The operating expense figures were also right, but the analyst mixed up the improvement in operating expenses with the improvement in PBT margin.

The cash balance figures and cybersecurity information were correct too. However, the cash balance alone does not tell us whether operating cash flow was strong.

## 4. Error I Found

One thing I noticed was that the analyst misunderstood the debt-related information. It said BSE depends on debt because a large amount of debt was raised through its platform. But that amount refers to debt raised through BSE's platform, not money borrowed by BSE itself.

## 5. What Can Be Improved

One improvement would be to combine BM25 and Dense Retrieval so that the system can use both keyword matching and meaning-based search. The analyst should also be more careful when interpreting financial figures and should clearly mention whether the numbers are standalone or consolidated.
