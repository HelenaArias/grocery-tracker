# Grocery Offers Advisor
 
Send a photo of a grocery receipt on WhatsApp. The app learns what your household usually buys and tells you when those products are on offer at the supermarkets in your country.
 
> Status: work in progress (started 30 Nov 2026)
 
## Why I built this
 
I wanted to understand what we actually consume as a household, and use that to make better decisions based on the offers that are out there. Technically, I wanted to learn how to build an app with an LLM integrated into it: one component inside normal code, with structured outputs, validation, and evals to check that it works.
 
## What it does
 
- [ ] Reads a receipt photo and extracts store, date, items and prices
- [ ] Cleans up each product name so the same product is recognised across receipts and stores (e.g. "AH HALFV MELK" becomes "Halfvolle melk 1L")
- [ ] Builds a profile of the products the household buys regularly
- [ ] Collects the weekly offers from supermarkets in the country
- [ ] Matches offers to regular products and sends a weekly tip
- [ ] Works through WhatsApp: every household member can send receipts, and everyone gets the tip
## Where the LLM comes in
 
| Task | Why an LLM |
|---|---|
| Reading receipts | Photos, different layouts per store, abbreviations |
| Cleaning product names | "HALFV MELK", "AH halfvolle melk" and "Halfvolle melk 1L" are the same product, rules can't cover every case |
| Matching offers | Offers are written differently from receipts, and often cover a group of products ("all Unox soups") |
| Writing the tip | Turns matches into a short, useful message |
 
## How it works
 
```
Receipt photo -> WhatsApp -> Webhook (FastAPI) -> LLM: read + clean names -> SQLite
                                                                               |
Weekly offers -> Offers loader -> LLM: clean names --------------------------> SQLite
                                                                               |
Weekly tip <- WhatsApp (to each member) <- LLM: match offers to regular products
```
 
Each household member chats with the app one-to-one. The app links their phone numbers to the same household, so all receipts end up in one shared profile.
 
## Data model
 
**households**
 
| Field | Type | Notes |
|---|---|---|
| id | integer | primary key |
| name | text | |
| country | text | decides which supermarkets are checked |
 
**members**
 
| Field | Type | Notes |
|---|---|---|
| id | integer | primary key |
| household_id | integer | links to households |
| name | text | |
| phone_number | text | WhatsApp number, used to recognise who sent a receipt |
 
**receipts**
 
| Field | Type | Notes |
|---|---|---|
| id | integer | primary key |
| household_id | integer | links to households |
| member_id | integer | who sent it |
| store | text | |
| purchase_date | date | |
| total | decimal | as printed on the receipt |
| currency | text | e.g. EUR |
| created_at | datetime | when it was saved |
 
**items**
 
| Field | Type | Notes |
|---|---|---|
| id | integer | primary key |
| receipt_id | integer | links to receipts |
| raw_name | text | as printed on the receipt |
| product_name | text | cleaned-up name, used for matching |
| category | text | e.g. dairy, vegetables |
| quantity | decimal | |
| unit_price | decimal | |
| total_price | decimal | |
 
**offers**
 
| Field | Type | Notes |
|---|---|---|
| id | integer | primary key |
| supermarket | text | |
| country | text | |
| raw_text | text | offer as published |
| product_name | text | cleaned-up name, same format as items |
| offer_text | text | e.g. "2e halve prijs" |
| offer_price | decimal | if known |
| valid_from | date | |
| valid_to | date | |
 
"Regular products" is a query, not a table: products the household bought at least 2 times in the last month.
 
## Offers data
 
Offers are loaded from the supermarkets' unofficial app APIs, starting with Albert Heijn and Jumbo. These APIs are not public or documented, so they can change without notice. This project uses them for personal, non-commercial use only.
 
## Tech stack
 
- Python, managed with uv
- FastAPI for the webhook
- LLMs through OpenRouter, so models can be swapped and compared with one config change (starting with Claude Haiku)
- Pydantic for validating the LLM output
- SQLite for storage
- WhatsApp through the Twilio sandbox
- Docker for running it
- pytest for tests and evals
## Evals
 
Each LLM task has its own test set with hand-checked answers, so I can measure quality and compare models.
 
| Task | Test set | What is measured |
|---|---|---|
| Reading receipts | Receipt photos with the correct items and prices | Items found and missed, prices correct, items add up to the receipt total |
| Cleaning product names | Raw receipt names with the correct cleaned name | Correct cleaned name, same input gives the same output every time |
| Matching offers | Product and offer pairs labelled match or no match | Share of tips that are correct, share of real offers that are found |
| Writing the tip | Generated tips | Only mentions real matches, prices correct, short and clear |
 
### Model comparison
 
<!-- Fill in once the evals run: accuracy, cost per receipt and speed per model. -->
 
| Model | Receipts | Names | Matching | Cost per receipt | Speed |
|---|---|---|---|---|---|
| | | | | | |
 
## Running it locally
 
<!-- Fill in once the first step works. -->
 
## What I learned
 
<!-- Fill in as you go. -->
 
## Data and privacy
 
Uses only my own household's receipts. No API keys, phone numbers or personal data are committed to this repo.