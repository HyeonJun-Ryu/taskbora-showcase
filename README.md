# Taskbora — Online Developer Tools

[**Open Taskbora →**](https://taskbora.com/)

Taskbora is a personal web project for everyday developer and document-conversion tasks. This repository contains examples and usage notes for the website.

## Base64 encoding and decoding

Base64 represents binary data using printable characters. It is useful for API payloads, data exchange and debugging. Base64 is not encryption.

1. Open [Taskbora](https://taskbora.com/) and choose the Base64 tool.
2. Paste the text or encoded string you want to convert.
3. Select encoding or decoding and review the result.

### UTF-8 examples

| Original text | Base64 |
| --- | --- |
| Hello World | `SGVsbG8gV29ybGQ=` |
| 안녕 | `7JWI64WV` |
| {"ok":true} | `eyJvayI6dHJ1ZX0=` |

When decoding Korean text, Japanese text, or emoji, interpret the decoded bytes as UTF-8. For API debugging, decode the Base64 payload first, then parse the resulting text as JSON if applicable.

## Document utilities

Use [Merge PDF](https://taskbora.com/merge-pdf/) to arrange documents before combining them, or [DOCX to PDF](https://taskbora.com/docx-to-pdf/) to convert a Word file.

## Screenshots

[Desktop and mobile walkthrough](SCREENSHOTS.md) · [English tutorial](guides/base64-en.md) · [한국어 사용법](guides/base64-ko.md)

![Base64 JSON formatting in the verified Taskbora preview](screenshots/json-desktop.jpg)

## Feedback

If you encounter a conversion issue or have a suggestion, open an issue in this repository. Please use sample data rather than sensitive information.

---

## 한국어 소개

Taskbora는 Base64 인코딩·디코딩 및 문서 관련 작업에 사용할 수 있는 웹 도구 프로젝트입니다. 한글 Base64 변환 시 UTF-8 문자 인코딩을 확인하세요.

[Taskbora 바로가기](https://taskbora.com/)
