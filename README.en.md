<p align="center"><a href="https://www.localzet.com/" target="_blank">
  <img src="https://static.zorin.space/media/logos/ZorinProjectsSP.svg" alt="Localzet Group">
</a></p>

# Noter

English | [Русский](README.md)

Noter is a command-line client that sends a note to an HTTP(S) receiver configured by the operator.

- PHP 8.4.1 or later
- PHP cURL extension
- HTTPS for remote receivers

## Install

Download and review the installer before running it with elevated privileges:

```sh
curl -fsSLo /tmp/noter-install.sh --proto '=https' --tlsv1.2 https://raw.githubusercontent.com/localzet/Noter/main/install.sh
less /tmp/noter-install.sh
sudo bash /tmp/noter-install.sh -u "https://notes.example.com/api/notes"
```

The installer prompts for the API key without echoing it and writes the configuration under `/usr/local/noter/`. The `-k` option is available, but command-line arguments can be recorded in shell history or process listings.

## Use

```sh
noter "A note from the terminal"
printf '%s' "A note from standard input" | noter
```

On success, Noter prints the HTTP status without displaying the receiver's response body. Response bodies are discarded and limited to 8 KiB; network failures, oversized responses, and non-2xx HTTP responses return a failure exit code.

Connection setup has a 5-second timeout and the entire HTTP request has a 20-second timeout. Note content must be valid UTF-8. Noter cannot independently confirm durable storage.

A non-empty argument takes precedence over standard input, including the string `0`. If the argument is empty or omitted, Noter reads standard input and preserves its newlines.

## Configuration

The installer creates `/usr/local/noter/noter.zconf`:

```ini
NOTER_URL = "https://notes.example.com/api/notes"
NOTER_KEY = "replace-with-your-api-key"
```

Noter also checks for `noter.zconf` next to the executable. Protect the file so only the account running Noter can read it.

Noter sends an HTTP `POST` request with `Content-Type: application/json`, an `X-API-KEY` header and a JSON `content` field. Remote URLs must use HTTPS. Plain HTTP is accepted only for loopback IP addresses such as `127.0.0.1` and `::1`.

Noter sends note text unchanged in the JSON `content` field. The receiving application is responsible for context-appropriate output encoding; HTML-escape the value when rendering it in a page and never insert untrusted note content as raw HTML.

## Receiver contract

Noter is a client: it does not host the receiving API, store notes, or define the receiver's authorization and retention policy. The receiver is a separate application; implement authentication, request-size limits, durable storage and appropriate logging there.

Example request body:

```json
{"content":"Example note"}
```

Noter decides success using the **actual HTTP status**, not a JSON `status` field. The response body is not displayed, so do not rely on it to present a note identifier to the user.

Recommended receiver responses:

| HTTP status | Meaning |
|---|---|
| 200 / 201 / 204 | Note saved |
| 400 | Invalid request or content |
| 401 / 403 | Request not authorized |
| 405 | Method not supported |
| 503 | Storage temporarily unavailable |

Return 2xx only after saving successfully (or explicitly accepting the operation as documented in your own contract), not just after checking the key. A JSON body such as `{"status":403}` returned with HTTP 200 is still a success to Noter. Keep the response body within 8 KiB; a successful response may be empty.

## Development

From the repository root:

```sh
composer validate --strict
composer install --no-interaction --prefer-dist
composer run lint
composer run build:phar
composer run test
```

The tests execute the built PHAR: a CLI smoke test and a temporary loopback HTTP receiver. Integration coverage includes note delivery, `0` and stdin input, HTTP 503 failure, and the 8 KiB response limit. The [test receiver](tests/http_receiver.php) is a temporary local fixture, not a production storage example.

See [contribution guidelines](.github/CONTRIBUTING.md) and the [security policy](.github/SECURITY.md). PhpStorm uses the repository's `.editorconfig`; Visual Studio Code settings and tasks are in `.vscode/`.

Copyright © 2016-2026 [Localzet Group](https://www.localzet.com/). All rights reserved.
