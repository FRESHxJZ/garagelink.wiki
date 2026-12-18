## Parts search from Home

[Home](https://github.com/FRESHxJZ/garagelink/blob/main/lib/home_page/home_page_widget.dart) calls [SearchAutomotivePartsCall](https://github.com/FRESHxJZ/garagelink/blob/main/lib/backend/api_requests/api_calls.dart). The client sends a JSON POST to the following endpoint.

    https://us-central1-garage-link-m0hmmx.cloudfunctions.net/testSearchAutomotiveParts

### Request

The client sets Content-Type to application/json. It adds no explicit Authorization header or API key here. Check the deployed function for server-side access requirements.

The body contains a data object. The following example shows the fields as serialized by the generated client.

    {"data": {
      "part": "alternator", "year": "2015", "make": "Honda", "model": "Civic",
      "category": "", "subcategory": "", "condition": "", "location": "Kingston, RI",
      "radiusMiles": "25", "latitude": "<latitude>", "longitude": "<longitude>"
    }}

The first eight inputs accept strings or null. The Dart radius argument accepts an integer or null and serializes a supplied number as a string. The two coordinate strings are literal placeholders in this export. Verify them before relying on distance results.

### Response and errors

Home checks the success flag and reads the JSON body. The repository does not define a stable response schema for this endpoint. Capture a successful response and an error from a development deployment before binding new fields.

### Other functions

- The [custom action](https://github.com/FRESHxJZ/garagelink/blob/main/lib/custom_code/actions/call_search_automotive_parts.dart) uses the Firebase callable SDK for searchAutomotiveParts in us-central1 with make, model, year, part and location. It returns result.data and rethrows errors. This is a different entry point from the Home request.
- [index.js](https://github.com/FRESHxJZ/garagelink/blob/main/firebase/functions/index.js) exports onUserDeleted. Deleting an authentication account triggers removal of the matching users document. Neither search implementation appears in that file.