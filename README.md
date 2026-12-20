# Intelligent Invoice Parser

A Streamlit tool that extracts three fields from text-based invoice PDFs. PyMuPDF reads the text layer and Python rules turn the matches into JSON.

| Output field | Extraction rule |
| --- | --- |
| Invoice Number | Finds the token after the `Invoice No` label |
| Date | Parses a day, German month name and four-digit year after `Date` |
| Total Amount | Selects the last matched euro amount and normalises its decimal separator |

## Run locally

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Upload a **text-based PDF** with matching labels. [app.py](app.py) reads PDF pages and displays structured output. [utils.py](utils.py) contains the date and amount parsing rules.

## Limitations

The parser uses the PDF's text layer. Scanned PDFs require OCR before use. Its last-amount rule can select the wrong value when totals appear earlier in the text, and missing matches appear as `Not Found`. Use non-sensitive samples for demonstrations. The upload handler creates a temporary local copy of the PDF.
