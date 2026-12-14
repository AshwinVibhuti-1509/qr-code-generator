# QR Code Generator

![Decorative project illustration](docs/media/banner.svg)

**Create a customizable, downloadable QR code in a browser.**

Python · Streamlit · qrcode · Pillow

[Open the hosted demo](https://aevum-qr-generator-1509.streamlit.app)

## Create a code

Enter a URL or other text, choose a filename, select the foreground and background colours, and pick a size. Generate a preview and download it as a PNG. Dark foregrounds on light backgrounds are generally easier to scan; verify the result with a scanner before sharing.

## Run locally

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the address displayed in the terminal.

| File | Purpose |
|---|---|
| `app.py` | Streamlit interface and PNG generation |
| `main.py` | Original Python entry point |
| `requirements.txt` | Required libraries |

The app uses `qrcode` for encoding and Pillow for the generated image. It presents three size presets and named colour palettes.

## Scope

The current UI checks that the input and filename are nonempty. It does not verify a URL's destination or safety, and no scan-compatibility test suite is claimed. Hosting availability and version parity should be verified before release. This repository documents a small, early Python web application.
