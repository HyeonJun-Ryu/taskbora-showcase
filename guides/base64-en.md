# Reading Korean text and JSON in a Base64 API field

Suppose a response includes a field whose value is `7JWI64WV`. Paste it into the [UTF-8 decoder](https://taskbora.com/) and select **Decode Base64**. The six decoded bytes represent the Korean greeting **안녕**. To check the round trip, paste the greeting into the [encoder](https://taskbora.com/base64-encode/) and compare the result with the original field.

Structured payloads require one more step. Open the [Base64 to JSON preview](https://ea65432b.taskbora.pages.dev/base64-to-json/) and select **Run example**. The sample `eyJvayI6dHJ1ZX0=` decodes to an object with a boolean field. Copy the indented result:

```json
{
  "ok": true
}
```

Three errors have different fixes. An unexpected character such as a percent sign points to invalid Base64. A dash or underscore may instead indicate the URL-safe alphabet; enable that option. The valid Base64 input `/w==` yields a byte that cannot stand alone in UTF-8. Finally, `SGVsbG8gV29ybGQ=` decodes cleanly to Hello World, but plain words are not a JSON document. Open that last value in the text decoder to inspect it.
