# Data Cleaning Report (before annotation)
*Generated 2026-12-03 13:34 | input file: `raw_reviews.csv` | random seed: 42*

## 1. Row accounting
| item | value |
|---|---|
| Rows in raw file | 5294 |
| Completely blank rows ignored | 0 |
| Empty reviews removed | 0 |
| Exact duplicates removed (same product) | 0 |
| Cross-product duplicates removed | 0 |
| Dropped manually by researcher | 0 |
| Removed because empty after cleaning | 0 |
| **Final reviews** | 5294 |

## 2. Personal information (PII)
| item | value |
|---|---|
| Reviews with PII removed | 2 |
| - phone | 1 |
| - email | 1 |
| Reviews flagged for manual privacy reading | 26 |

## 3. Duplicates
| item | value |
|---|---|
| Identical texts shared by several products | 84 |
| Near-duplicate pairs listed for manual check | 4 |

## 4. Final dataset
| item | value |
|---|---|
| Products | 390 |
| Dummy sellers | 108 |
| Reviews per product (min / median / max) | 1 / 10.5 / 43 |
| Mean characters per review | 77.0 |
| Mean words per review | 13.1 |

**Reviews per category**
| category | reviews |
|---|---|
| beauty | 3103 |
| electronic | 2191 |

**Rough script profile of the final cleaned text** (a quick look only, not the text-type label)
| profile | reviews |
|---|---|
| Latin letters only | 3345 |
| Sinhala letters only | 1005 |
| Sinhala + Latin letters | 943 |
| no letters (emoji / digits / symbols) | 1 |

## 5. Dummy information (simulated)
Dummy seller IDs: each product has one seller; a seller has 2-5 products of one category. Dummy dates: random between 2025/11/01 and 2026/10/31. They are for dashboard testing only and are not evidence about real sellers or real review dates.

## 6. Quality checks
| check                                                             | result   | detail                                                         |
|:------------------------------------------------------------------|:---------|:---------------------------------------------------------------|
| Raw file unchanged (SHA-256 identical)                            | PASS     |                                                                |
| No empty cells in any final column                                | PASS     | {}                                                             |
| row_no and review_id are unique                                   | PASS     |                                                                |
| Row accounting: rows read = rows kept + rows removed              | PASS     | 5294 = 5294 + 0                                                |
| No e-mail / URL / phone / NIC / @handle pattern left              | PASS     | {}                                                             |
| original_text identical to raw_text when no PII was removed       | PASS     |                                                                |
| Zero-width joiner (U+200D) kept in cleaned_text                   | PASS     | original 293, cleaned 293                                      |
| cleaned_text: no extra spaces, control characters or non-NFC text | PASS     | 0 reviews                                                      |
| Each product has exactly one seller                               | PASS     |                                                                |
| Each product has exactly one category                             | WARN     | products in 2 categories: 3                                    |
| Each seller sells one category only                               | WARN     |                                                                |
| Dates are YYYY/MM/DD and times are HH:MM:SS                       | PASS     |                                                                |
| Dates are inside DATE_START ... DATE_END                          | PASS     |                                                                |
| No exact duplicates left inside a product                         | PASS     | 0                                                              |
| Near-duplicate pairs reviewed by you                              | WARN     | 4 pairs listed -> add row_no to MANUAL_DROP_ROW_NOS and re-run |
| Privacy-flagged reviews read by you                               | WARN     | 26 flagged -> read pii_manual_review                           |
