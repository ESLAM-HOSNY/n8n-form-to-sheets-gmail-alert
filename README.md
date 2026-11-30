# Form to Google Sheets + Gmail alert (demo)

**Flow:** Webhook (form POST) > check email and message are present > append a row to Google Sheets > send a Gmail alert > reply to the form. Invalid input gets a 400 reply and nothing is saved.

**Setup**
1. Import `workflow.json`.
2. Connect Google Sheets and Gmail credentials.
3. Replace `YOUR_SHEET_ID` and `YOUR_ALERT_EMAIL`. The sheet needs a tab named `Submissions` with columns Name, Email, Message, Received.
4. Point your form at the webhook URL.

**Test**
```
curl -X POST <webhook-url> -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","message":"Hello"}'
```
