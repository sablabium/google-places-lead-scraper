# Offline Leads Extractor (Google Places API)

## Why I did this
* Automated extraction of over **10,000 records**
* Reduced manual processing time by approximately **99%**
* **Simple** code and very **flexible**

I needed to gather information (names, phone numbers, and addresses) from thousands of businesses across the UAE as quickly as possible. Doing this by hand on maps would take days, but with this tool I can do it in minutes.

## What is it
A Python automation tool that queries the modern Google Places API (New) to identify targeted businesses that do not have a registered website. It extracts clean, deduplicated contact information directly into an Excel spreadsheet.

Originally designed to locate offline restaurants across the UAE for digital marketing outreach, but configurable for any industry or global region.

## Features
* **Zero-Dependency Networking:** Built entirely on Python's native `urllib` and `json` libraries—no external HTTP packages required.
* **Smart Filtering:** Only extracts and saves businesses that **do not** have a website listed.
* **Automated Pagination:** Bypasses standard 20-result page limits by automatically handling Google's `nextPageToken` delays.
* **Cross-Region Deduplication:** Tracks `place_id` globally to prevent overlapping leads when searching bordering neighborhoods.
* **Cost-Optimized Field Masking:** Restricts API payloads to only request Name, Phone, and Address, strictly keeping billing inside the lowest tier.

## Prerequisites
* Python 3.8+
* `pandas` and `openpyxl` (for Excel generation)
* A valid Google Cloud API Key with the **Places API (New)** enabled.


