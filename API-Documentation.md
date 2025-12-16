## Purpose
This page documents the external Web API and related cloud‑function logic used by DormDeals. The app integrates the Google Gemini API to generate AI‑assisted listing content, specifically a suggested price and description based on the product’s name and image on the Sell page.​


***

### API Endpoints:
External API: Google Gemini generateContent

Base URL: https://generativelanguage.googleapis.com (Google Gemini Developer API).​

Endpoint: POST [/v1beta/models/gemini-1.5-flash-latest:generateContent](https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=AIzaSyCm7d04VUUiSCYA7pCitWhF7FTr2PR9b84)

Request Method: POST.

### Purpose:

Accepts a prompt containing the product name and image. 
Returns AI‑generated text used to suggest:

* A recommended price range.
* A more detailed and appealing product description for the listing.

### Request and Response Formats
Method: POST.​

URL: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=AIzaSyCm7d04VUUiSCYA7pCitWhF7FTr2PR9b84

Headers: 

* Content-Type: application/json

* x-goog-api-key:AIzaSyCm7d04VUUiSCYA7pCitWhF7FTr2PR9b84.​
* Body
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "Guess the price of the item based on the title and image, and ONLY return a simple int or float with NO other text. Title: <title>."
        },
        {
          "inlineData": {
            "mimeType": "image/jpeg",
            "data": "<image>"
          }
        }
      ]
    }
  ]
}
