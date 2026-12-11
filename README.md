# Event gate check in Linux Flask

Matches ticket holders to their photo at the entrance. I put this together in Python for Linux Flask.

Fast capture at the gate. Staff get a manual fallback when the match fails.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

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

The engine docs are in the linked SDK repo. Start there if the output looks odd.
