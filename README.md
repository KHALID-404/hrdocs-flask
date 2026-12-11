# Onboarding identity check, Linux Flask version

Matches a new hire to the ID they uploaded during onboarding. This is the Linux Flask version, written in Python.

HR runs the check once, during the first week, and files the result.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Quick start

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

I tested this on a couple of devices only. Your results may differ.
