# 5G CORE SA LAB — Callflow Management Tool

## Application summary

A lightweight, local web application for exploring selected 5G Standalone (5G SA) call flows. It presents reference message sequences and interface mappings, provides a simple sequence validator for observed traces, and can decode supported packet captures with Wireshark `tshark` before comparing their messages with a selected reference flow.

The attach/detach labels are familiar shorthand: 5G Core defines registration and deregistration procedures. The attach reference combines registration with initial PDU session establishment. The application is intended as an engineering and learning aid. Its reference procedures are simplified examples; message ordering and optional exchanges can vary by 3GPP release, deployment, and procedure context. Confirm protocol behavior against the applicable 3GPP specifications and the network implementation.

## Features

- Interactive sequence diagrams and message-by-message views for:
  - Initial UE registration
  - PDU session establishment
  - Xn-based handover
  - 5G attach (registration followed by initial PDU session establishment)
  - 5G detach (UE-initiated deregistration and resource release)
  - Cell-to-RAN access over NR-Uu / RRC
  - RAN-to-mobility-core signaling over N2 / NGAP
  - N3 GTP-U user-plane packet forwarding
  - N4 PFCP association, session establishment, modification, reporting, and deletion
  - Wi-Fi Calling over 5G non-3GPP access through N3IWF and IMS
- Interface labels and short descriptions for each reference step, with a selector to filter the diagram, sequence, simulation, and validation by interface.
- Text trace validation with in-order matching, unexpected-message reporting, missing-step reporting, and a sequence score.
- Optional `.pcap` and `.pcapng` upload and decoding through `tshark` (maximum capture size: 8 MB; decoding timeout: 30 seconds).
- Successful and selected rejection scenario simulations.
- First-run account setup, additional account creation, password hashing, and local session-based access control.
- Responsive browser interface with a dark blue standard theme and a black-and-white theme toggle.

## Requirements

- Python 3. No third-party Python packages are required; the server uses the standard library.
- Wireshark `tshark` is optional and required only for packet-capture validation.

## Run the application

From this directory, run:

```bash
python3 main.py
```

The application binds to `127.0.0.1`, starting at port `8000` and selecting the next available port if needed. It prints the local URL and attempts to open it in your browser. On the first run, create an account in the browser. Use **Create an account** on the sign-in page to add more local accounts.

To stop the server, press `Ctrl+C` in the terminal.

## Data and security notes

- Account records are stored beside `main.py` in `flowlogic_auth.json`; the file is created with owner-only permissions on supported systems. Keep this file private.
- Sessions are held in memory and end when the server process stops. Sign out to clear the current browser session.
- The server listens on localhost and is designed for local use, not as a hardened public-facing service.
- Uploaded captures are decoded from a temporary file and are not retained by the application after processing.

## Validation API

These endpoints are served by the local application. Validation routes require an authenticated session.

- `GET /api/flows` — retrieve the reference flow definitions.
- `POST /api/validate` — validate a JSON body containing `flow` (`registration`, `pdu`, `handover`, `attach`, `detach`, `cell-ran`, `ran-mobility`, `n3`, `n4`, or `wifi-calling`) and a newline-separated `trace`; optional `interface` filters by an exact interface label from the selected flow.
- `POST /api/validate-pcap` — validate a JSON body containing `flow`, a base64-encoded `pcap` capture, and optional exact-label `interface` filter.

The browser interface is available at `/`.

## License

MIT License

Copyright (c) 2026 5G CORE SA LAB

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
