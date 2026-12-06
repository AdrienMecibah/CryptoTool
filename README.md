# Crypto Toolkit

A single-page, static browser application for encrypting and decrypting
files or arbitrary binary data with AES-256-GCM.

The application is implemented in `index.html` and uses the browser's
Web Crypto API. It does not require a backend or a JavaScript package
manager.

## Features

-   AES-256-GCM authenticated encryption.
-   Password-based keys using PBKDF2-HMAC-SHA256.
-   Raw 32-byte AES keys supplied as hexadecimal text or a file.
-   Input data supplied as hexadecimal text or a file.
-   Binary encrypted-record format with encryption metadata.
-   Optional original-filename metadata for file encryption.
-   HEX output that can be copied, plus binary download.
-   Password visibility toggle.
-   Decryption reads the KDF parameters stored in the encrypted record,
    so records created with different supported PBKDF2 iteration counts
    can still be decrypted.

## Getting started

1.  Open `index.html` in a modern browser from `https://` or
    `http://localhost`.
2.  Choose **Encrypt** or **Decrypt**.
3.  Select the key input method and provide the matching key or
    password.
4.  Select **Paste HEX** or **Load file** for the content.
5.  Run the operation.
6.  Use **Download** to save the resulting binary data, or **Copy
    output** to copy its HEX representation.

### Secure-context requirement

The Web Crypto API's `crypto.subtle` interface is generally available
only in a secure context. Serve the page over HTTPS, or run it from
localhost. Opening it directly as a `file://` URL may not work in every
browser.

No build step or server-side application logic is required. A static
host is sufficient.

## Encryption

### Password mode

When the key method is **Text**, the application derives a 256-bit key
using:

-   KDF: PBKDF2
-   PRF/hash: HMAC-SHA-256
-   Iterations for new encryptions: 1,000,000
-   Salt: 16 cryptographically random bytes
-   Derived key length: 32 bytes

The salt and KDF parameters are stored in the encrypted record's
metadata. During decryption, the application reads those parameters from
the record rather than assuming the current default iteration count.

### Raw-key mode

When using **Paste HEX** or **Load file** for the key, provide exactly
32 bytes (64 hexadecimal characters for HEX input). The raw key is used
directly for AES-256-GCM; no KDF metadata is included.

Keep the key or password safe. The encrypted record does not contain the
secret needed to decrypt it.

### Content input

-   **Paste HEX** accepts hexadecimal bytes. Whitespace is ignored.
-   **Load file** reads the selected file as binary data.

## Original filename and privacy

When encrypting from **Load file**, the **Include original filename in
encrypted record** checkbox is enabled by default.

If enabled, the original filename is added to the record as metadata.
After successful decryption, the browser uses that stored name for the
downloaded plaintext file. If the record has no filename metadata, the
download name defaults to `decrypted-data.bin`.

**Important: the filename is not encrypted.** It is stored as readable,
unencrypted metadata inside the record. Anyone who can inspect the
record can read it. Renaming the encrypted file does not change or
conceal the original filename stored inside it. Uncheck the option if
the filename itself is sensitive.

The file contents remain encrypted; this warning concerns only the
filename metadata.

## Decryption and compatibility

For password-protected records, choose **Text** and enter the password
used at encryption time. The application obtains the PBKDF2 salt, hash,
and iteration count from the record metadata.

For records encrypted with a raw AES key, choose **Paste HEX** or **Load
file** and provide the same 32-byte key.

Records without filename metadata remain decryptable; they are
downloaded as `decrypted-data.bin`. The application also supports
records that do not use a KDF, provided the correct raw key is supplied.

Decryption will fail if the password/key is wrong, the record is
damaged, or its encryption metadata is unsupported.

## Output format

The application produces a binary record containing:

-   `data`: AES-GCM ciphertext, including the authentication tag.
-   `encryption`: algorithm metadata (`AES256`) and the 12-byte nonce;
    password-based records also contain the PBKDF2 KDF name and
    parameters.
-   `filename` (optional): original filename as unencrypted metadata.

The record is displayed in the output field as HEX. **Download** saves
the underlying binary record, not a text file containing the HEX
characters. When decrypting, paste the HEX representation into the
content field or load the downloaded binary record.

The record serialization uses the application's custom byte-record
format (`dumpRecord` / `loadRecord`).

## Security notes

-   AES-GCM provides authenticated encryption. Do not reuse a nonce with
    the same AES key. This application generates a fresh random 12-byte
    nonce for each encryption.
-   Password mode uses a fresh random 16-byte salt for each encryption.
-   A raw AES key must be kept secret and should contain exactly 32
    bytes.
-   The filename option stores the filename in plaintext metadata. Do
    not enable it when the filename is confidential.
-   Anyone who obtains the encrypted record still needs the password or
    raw key to decrypt the file, but metadata such as the optional
    filename is visible.
-   Use a trusted HTTPS host, keep your browser updated, and avoid
    entering secrets on a page whose source or hosting you do not trust.

This README describes the implementation and defaults in the
accompanying `index.html`; it is not an independent security audit.

## Project files

-   `index.html` --- complete application, including the cryptographic
    implementation and interface.
-   `README.md` --- this documentation.
