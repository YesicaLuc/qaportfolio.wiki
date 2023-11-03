**Description:**

This issue occurs when attempting to make a request to the API using undefined values for the latitude and longitude parameters. The request is made through a client-side JavaScript script. The script attempts to retrieve the latitude and longitude values, but if these values are not properly defined, the request is sent with undefined values.

**Steps:**

1. Fill the required fields in https://www.claro.com.ar/personas/formulario/internet-wifi-telefonia-tv?id=68bLBlfMHmR7Cnswao7iTE&switch=true ([Screenshot1](https://drive.google.com/file/d/1plThwLZqjS-sLkUMe7vyMXrTEppcApB-/view?usp=sharing))
2. Open the Google inspector tool.
3. Tap the “Busca tu dirección” field.
4. Verify responses in Google inspector’s console.

**Expected Result:**

The request should be made successfully, and the API should respond with the requested data. Under normal conditions, a valid response from the API corresponding to the provided latitude and longitude values would be expected.

**Current Result:**

Latitude and longitude values are sent as undefined, causing the API to receive a request with missing or incorrect parameters. Consequently, the API returns an internal server error (status code 500) due to the lack of valid data to process the request. The browser displays the error message in the developer console: "GET https://claroargpre.xygo.com/api/v1/search?lat=undefined&lon=undefined 500 (Internal Server Error)." 

([Screenshot2](https://drive.google.com/file/d/1lesEQvQFG-hItVN10XFRixZj5AmgmHr0/view?usp=sharing))

**Please see the attached screenshots for reference.**

**Environment:**

MacOS Ventura 13.6
Google Chrome Version 117.0.5938.149
