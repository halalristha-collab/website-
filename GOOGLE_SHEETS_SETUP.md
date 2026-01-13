# Google Sheets Integration Setup

Since this is a specific requirement to "Append to Google Sheet/Online Excel", follow these steps to securely set up the backend logic using Google Apps Script.

## 1. Create the Google Sheet
1.  Go to [sheets.google.com](https://sheets.google.com).
2.  Create a new sheet named "HalalRistha Database".
3.  Add the following headers in the first row (A1 to K1):
    `Timestamp`, `Plan`, `Name`, `Age`, `Gender`, `Height`, `MaritalStatus`, `Mobile`, `Email`, `City`, `Education`

## 2. Create the Script
1.  In the Google Sheet, go to **Extensions** > **Apps Script**.
2.  Delete any code in `Code.gs` and paste this:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);
  
  sheet.appendRow([
    new Date(),
    data.plan,
    data.firstName + " " + data.lastName,
    data.age,
    data.gender,
    data.height,
    data.maritalStatus,
    data.mobile,
    data.email,
    data.city,
    data.education
  ]);
  
  return ContentService.createTextOutput(JSON.stringify({result: 'success'}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

## 3. Deploy
1.  Click **Deploy** > **New Deployment**.
2.  Select type: **Web app**.
3.  Description: "Form Handler".
4.  Execute as: **Me**.
5.  Who has access: **Anyone** (Important!).
6.  Click **Deploy**.
7.  Copy the **Web App URL**.

## 4. Connect to Frontend
Open `src/config.js` (or created constant file) and paste the URL:
```javascript
export const GOOGLE_SCRIPT_URL = "YOUR_WEB_APP_URL_HERE";
```
