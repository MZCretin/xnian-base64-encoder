# Base64 Encoder and Decoder

Encode UTF-8 text as Base64 or decode a Base64 string back to readable text in your browser.

**[Try the live online demo](https://xnian.app/text/base64-encoder/?utm_source=github&utm_medium=referral&utm_campaign=base64_encoder)**

## Run locally

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:4321/. Use `npm run build` to generate a static site in `dist/`.

## How to use this tool

1. **Try it.** Choose encode or decode before pasting. Use standard Base64 and UTF-8 text, up to 50000 input characters.

## Frequently asked questions

### What is the Base64 encoding of Hello?

Encode the word with a capital H and no trailing newline. Even a single extra space changes the encoded string. Example — Hello → SGVsbG8=

## License

[MIT](LICENSE). Third-party npm packages retain their own licenses.
