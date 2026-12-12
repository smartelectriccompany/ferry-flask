# Linux Flask — Ferry boarding check

A small Linux Flask project (Python) for this. Matches passengers to their booking at the gangway.

A quick capture at boarding, matched to the ticket photo, with a crew override for failures.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Lift whatever's useful here into your own project.
