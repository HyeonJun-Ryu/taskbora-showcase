# Taskbora in the browser

These are actual browser captures of the [verified Cloudflare preview](https://ea65432b.taskbora.pages.dev/), taken with Playwright using sample text. The links below open the same pages used for the captures.

## Format an API payload on desktop

Open [Base64 to JSON](https://ea65432b.taskbora.pages.dev/base64-to-json/) and select **Run example**. The decoded payload contains a boolean field named `ok`. Copy the formatted result to keep the indentation.

![Desktop Base64 to JSON tool showing a validated object with ok set to true](screenshots/json-desktop.jpg)

## Decode Korean on mobile

Open the [Korean decoder](https://ea65432b.taskbora.pages.dev/ko/), paste `7JWI64WV` and tap **Base64 디코딩**. The result is `안녕`.

![Mobile decoder showing Korean UTF-8 text after decoding](screenshots/utf8-mobile.jpg)
