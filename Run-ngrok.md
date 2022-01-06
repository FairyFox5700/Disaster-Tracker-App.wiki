Install and authenticate in ngrok

https://dashboard.ngrok.com/get-started/setup

Start ngrok

`ngrok http https://localhost:7297 -host-header=localhost`

Send 'watch' request to Google API

`{
  "id": "341a3e29-b86d-49f5-98b8-02e01b3fa44e",
  "token": "test",
  "type": "web_hook",
  "address": "https://20ea-46-219-206-240.ngrok.io/updates"
}`