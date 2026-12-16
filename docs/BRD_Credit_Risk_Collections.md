\# Business Requirements Document (BRD) \& KPI Dictionary



\## A. Business Requirements Document (BRD) Blueprint



\* \*\*Project Title:\*\* Installment Payment Shortfall \& Collections Prioritization Analytics

\* \*\*Primary Stakeholders:\*\* Head of Retail Collections, Portfolio Credit Risk Manager, Underwriting Policy Lead



\### Business Problem

Retail lenders typically treat overdue borrowers uniformly based only on total days past due, ignoring early warning signs such as repeated partial payments (shortfalls) and creeping payment delays. Treating a minor 2-day delay on a small loan the same as chronic underpayment on a high-value loan wastes agent capacity and fails to prevent high-exposure defaults.



\### Business Objectives

1\. Quantify overall portfolio default rate and credit exposure across loan contract types and borrower segments.

2\. Evaluate whether installment payment shortfalls and payment delay trends act as statistically significant Early Warning Indicators (EWIs) of loan default.

3\. Measure delinquency progression across `0`, `1–30`, `31–60`, and `90+` Days Past Due (DPD) states using roll-rate and cure-rate metrics.

4\. Segment borrowers into an actionable 2×2 Collections Prioritization Matrix based on \*\*Repayment Distress\*\* and \*\*Financial Exposure\*\*.



\### Analytical Objectives

Engineer a normalized MySQL relational database and borrower risk mart, validate behavioral predictors using statistical tests in Python, and build a 4-page interactive Power BI dashboard.



\---



\## B. Standardized 10-KPI Formula Dictionary



| # | KPI Name | Plain-English Definition | Exact Formula | Business Use |

| :--- | :--- | :--- | :--- | :--- |

| \*\*1\*\* | \*\*Portfolio Default Rate (PD Proxy)\*\* | Percentage of approved loans that experienced severe repayment failure (`TARGET = 1`). | $$\\frac{\\text{Count of Loans with } \\text{TARGET} = 1}{\\text{Total Approved Loans}} \\times 100$$ | Measures overall portfolio credit quality and baseline risk. |

| \*\*2\*\* | \*\*Credit Exposure \& Exposure at Default (EAD)\*\* | Total credit principal disbursed across loans, and total credit tied to defaulted loans. | $$\\text{Total Exposure} = \\sum \\text{AMT\\\_CREDIT}$$ $$\\text{EAD} = \\sum \\text{AMT\\\_CREDIT}\_{\\text{TARGET}=1}$$ | Identifies where the lender's largest financial capital is at risk. |

| \*\*3\*\* | \*\*Installment Payment Ratio (IPR)\*\* | Share of a scheduled installment actually paid by the borrower ($< 1.0$ indicates shortfall). | $$\\frac{\\text{AMT\\\_PAYMENT}}{\\text{AMT\\\_INSTALMENT}}$$ | Detects partial-payment behavior even before an account reaches 30+ DPD. |

| \*\*4\*\* | \*\*Payment Shortfall Amount\*\* | Exact currency gap left unpaid on an underpaid installment. | $$\\max(0,\\; \\text{AMT\\\_INSTALMENT} - \\text{AMT\\\_PAYMENT})$$ | Quantifies the direct cash-flow shortfall accumulated per borrower. |

| \*\*5\*\* | \*\*Shortfall Frequency Rate\*\* | Percentage of a borrower's scheduled installments that were underpaid. | $$\\frac{\\text{Installments with } \\text{AMT\\\_PAYMENT} < \\text{AMT\\\_INSTALMENT}}{\\text{Total Scheduled Installments}} \\times 100$$ | Separates a one-time payment error from chronic financial distress. |

| \*\*6\*\* | \*\*Payment Delay (Days Late)\*\* | Number of days after the due date that a payment was posted (negative = paid early). | $$\\text{DAYS\\\_ENTRY\\\_PAYMENT} - \\text{DAYS\\\_INSTALMENT}$$ | Measures exact payment discipline on every historical installment. |

| \*\*7\*\* | \*\*Late Payment Rate\*\* | Percentage of a borrower's scheduled installments paid after the due date. | $$\\frac{\\text{Installments with Days Late} > 0}{\\text{Total Scheduled Installments}} \\times 100$$ | Captures habitual late payers vs. punctual borrowers. |

| \*\*8\*\* | \*\*Delinquency Roll-Rate\*\* | Percentage of accounts in a delinquency bucket that worsen into a deeper bucket next month. | $$\\frac{\\text{Accounts Moving from Bucket } t \\text{ to Worse Bucket } t+1}{\\text{Total Accounts in Bucket } t} \\times 100$$ | Shows how fast early delinquency escalates toward 90+ DPD charge-off. |

| \*\*9\*\* | \*\*Delinquency Cure Rate\*\* | Percentage of delinquent accounts (e.g., 1–30 DPD) that return to Current (0 DPD) next month. | $$\\frac{\\text{Accounts Moving from Delinquent Bucket to 0 DPD}}{\\text{Total Accounts in Delinquent Bucket}} \\times 100$$ | Identifies self-curing segments that do not require expensive agent calls. |

| \*\*10\*\* | \*\*Annuity-to-Income Ratio\*\* | Share of a borrower's annual income required to pay annual loan installments. | $$\\frac{\\text{AMT\\\_ANNUITY}}{\\text{AMT\\\_INCOME\\\_TOTAL}} \\times 100$$ | Measures borrower debt-service burden and capacity to absorb shocks. |



\---



\## C. 2×2 Collections Prioritization Matrix Framework



> \*\*Note:\*\* Exact numeric thresholds separating "Low/Moderate Distress" from "High Distress" and "Standard" from "High Exposure" are \*\*TO BE DETERMINED AFTER ANALYSIS\*\* in Phases 4–8 using empirical medians/quartiles.



| Priority Tier | Behavioral Distress Tier | Financial Exposure Tier | Recommended Collections Strategy |

| :--- | :--- | :--- | :--- |

| \*\*Priority 1 (Critical)\*\* | \*\*High Distress\*\* (Frequent shortfalls \& rising delays) | \*\*High Exposure\*\* (Top quartile / above-median loan size) | Immediate outbound specialist call, repayment restructuring options, and relationship manager escalation. |

| \*\*Priority 2 (High — Automated)\*\* | \*\*High Distress\*\* (Frequent shortfalls \& rising delays) | \*\*Standard Exposure\*\* (Smaller loan balance) | Automated multi-channel workflow (SMS, WhatsApp, IVR, self-serve payment links) to maximize recovery without high agent cost. |

| \*\*Priority 3 (Watchlist)\*\* | \*\*Low / Moderate Distress\*\* (Mostly on-time, minor slip) | \*\*High Exposure\*\* (Large loan balance) | Pre-due-date digital reminder (3 days prior) and early soft check-in if any single installment slips $> 5$ days. |

| \*\*Priority 4 (Routine)\*\* | \*\*Low / Moderate Distress\*\* (Punctual, full payments) | \*\*Standard Exposure\*\* (Smaller loan balance) | Standard billing statements only—zero manual collections intervention needed. |



\---



\## D. Key Assumptions, Constraints \& Success Criteria



\### Assumptions

\* Historical installment repayment discipline (`installments\_payments`) and monthly POS/cash loan balances (`POS\_CASH\_balance`) provide reliable behavioral signals for current loan default risk (`TARGET`).

\* Multiple payment rows belonging to the same installment number (`NUM\_INSTALMENT\_NUMBER`) on the same loan (`SK\_ID\_PREV`) must be aggregated first so split payments are not miscounted as partial shortfalls.



\### Constraints

\* All date fields (`DAYS\_INSTALMENT`, `DAYS\_ENTRY\_PAYMENT`, `DAYS\_EMPLOYED`) are anonymized relative day offsets prior to the current application date (`0` = application day, `-30` = 30 days before application), rather than calendar dates (`YYYY-MM-DD`).

\* Real recovery costs per agent call and actual post-default recovery cash flows are not present in the dataset; therefore, we will avoid inventing currency ROI figures and evaluate policy rules using \*\*exposure at risk\*\* and \*\*default capture rates\*\*.



\### Success Criteria

1\. \*\*Zero formula discrepancies\*\* across MySQL queries, Python scripts, and Power BI DAX measures.

2\. \*\*Statistically validated separation\*\* ($p < 0.05$) in shortfall/delay metrics between defaulted and non-defaulted borrowers.

3\. \*\*Clear, evidence-backed operational rules\*\* for all 4 quadrants of the Collections Prioritization Matrix.

