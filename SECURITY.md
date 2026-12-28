# Security — Blood Tap

The spell declares one capability: standard input and output. It reads no file, reads no environment value, and opens no network connection. Feed it a form, it hands back another, and it can do nothing else.

Encoding is not encryption. Base64 and hex make bytes portable, not private: anything you encode with this spell can be decoded by anyone. Never present an encoded secret as a protected one.

Blood is an early pre-alpha language. The upstream project states that the ownership checker has known defects and that the cryptographic and TLS code is unaudited. This spell uses no cryptographic function. It holds no keys, signs nothing, and moves no money.
