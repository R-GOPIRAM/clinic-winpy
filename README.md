# Clinic patient ID (Windows Python)

Here is a Windows Python project in Python that handles this case. Matches a patient to their record at the front desk of a clinic.

Front desk capture, one lookup, and the record opens on a match.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

I tested this on a couple of devices only. Your results may differ.
