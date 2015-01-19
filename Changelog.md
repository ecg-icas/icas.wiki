# Release 20150119-f8060a49a9

    Sandbox:    Mon, 19 Jan 2015
    Production: Thu, 22 Jan 2015 (planned)

* Sellside provides image src in "GET /ad" calls for images uploaded via the frontend
* Sellside documentation has moved to github.com, added "scope" info
* Sellside should not throw 500 on "POST|PUT ad" calls without "allowContactByEmail" field
* Sellside does not download EPS images
* Sellside does not re-download images which have not expired (based on Last-Modified and ETag headers)
* Sellside returns "406 Not Acceptable" response when content-negotiation fails
* Sellside NPE fix for "GET /report" requests without "date" param (correctly returns 400 instead of 500)
