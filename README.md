# LLM Label Checker

A small tool that uses an LLM to find wrong labels in a labelled dataset, and measures how well it works.

Built with Python, pandas, the Groq API and Google Colab.

## What it does

1. Reads a CSV of support emails with a given label.
2. Asks the LLM if each label is correct.
3. If not, the LLM suggests a better label and gives a short reason.
4. Compares the LLM flags with known correct labels and scores the result.

## Data

- 30 support emails, written as fake data (no real or company data).
- 5 classes: billing, delivery, refund, technical, other.
- 9 labels are wrong on purpose, so I know the right answers.
- Columns: `id, text, given_label, correct_label`

## Results

| Prompt | Caught | Missed | False alarms | Precision | Recall |
|--------|--------|--------|--------------|-----------|--------|
| v1: class names only | 8 | 1 | 2 | 80% | 89% |
| v2: class names + meanings | 8 | 1 | 1 | 89% | 89% |

- Caught: wrong labels the LLM found.
- Missed: wrong labels the LLM called correct.
- False alarms: correct labels the LLM flagged.
- Precision: of all flags, how many were truly wrong.
- Recall: of all wrong labels, how many were found.

## What I noticed

- Adding class meanings removed 1 false alarm.
- The remaining errors are on unclear emails. For example, "I was charged after I cancelled" fits both billing and refund.
- The test set is small (30 rows), so I treat the improvement as small, not proven.
- My first comparison hid API errors and gave wrong scores. I fixed it by adding retries and counting errors.

## How to run

1. Upload `email-Sheet1.csv` to Google Drive (My Drive).
2. Open the notebook in Google Colab.
3. Get a free key from [Groq](https://console.groq.com) and add it in Colab Secrets as `GROQ_API_KEY`.
4. Set `MODEL` to a chat model available on your Groq account: `openai/gpt-oss-20b`.
5. Run all cells from top to bottom.

Note: Groq has daily request limits. Each full run uses about 30 requests.

## Files

- `checker_code.ipynb`: the code
- `email-Sheet1.csv`: the fake dataset
- `checker_results.csv`: LLM results for each row
- `README.md`

## Use with other data

## Use with other data

Any CSV with the columns `text`, `given_label` and `correct_label` works. Change the file path in the `read_csv` line and the classes in `PROMPT`.

## Author

Vaishali
