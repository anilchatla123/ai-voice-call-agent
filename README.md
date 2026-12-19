# AI Voice Call Agent

A Flask-based AI sales and course-booking voice agent that uses Twilio for calls and webhooks. It includes a web dashboard, course and demo-slot selection, student booking storage, and a call-processing flow.

## Features

- Initiates outbound calls through Twilio
- Handles speech through Twilio voice webhooks
- Answers course, fee, placement, and general AI questions
- Guides students through course and demo-slot selection
- Saves confirmed bookings to `student_bookings.json`
- Supports real calls and local simulation mode

## Requirements

- Python 3.10 or newer
- Twilio account and a Twilio voice-capable phone number
- Public HTTPS URL for Twilio webhooks, such as an ngrok URL
- Microphone and browser access are not required for outbound voice calls

## Installation

Open a terminal in the project directory:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell prevents the virtual environment activation script from running, enable activation for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

## Environment Configuration

Copy or edit `.env` in the project root. Do not commit real credentials.

```dotenv
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL_NAME=gemini-1.5-flash

TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_FROM_NUMBER=+1234567890

STUDENT_PHONE_NUMBER=+1234567890

BASE_URL=https://your-ngrok-subdomain.ngrok-free.dev
VOICE_WEBHOOK_URL=https://your-ngrok-subdomain.ngrok-free.dev/voice

SIMULATE_MODE=false
```

Notes:

- Use E.164 phone number format, including the country code, for example `+14155550123`.
- `BASE_URL` must be the public HTTPS address without `/voice`.
- `VOICE_WEBHOOK_URL` must end in `/voice`.
- Replace the placeholder ngrok URL each time it changes.
- Twilio trial accounts can usually call only verified destination numbers.

## Run the Application

Start the Flask server:

```powershell
python app.py
```

The server runs on `http://localhost:5000` by default.

Open:

- Web dashboard: `http://localhost:5000/dashboard`
- Health check: `http://localhost:5000`

## Expose the Webhooks

Twilio cannot reach `localhost` directly. In a second terminal, start ngrok:

```powershell
ngrok http 5000
```

Copy the HTTPS forwarding URL and update `BASE_URL` and `VOICE_WEBHOOK_URL` in `.env`, for example:

```dotenv
BASE_URL=https://example.ngrok-free.dev
VOICE_WEBHOOK_URL=https://example.ngrok-free.dev/voice
```

Restart `python app.py` after changing `.env` so the Flask process reloads the values.

## Start a Call

Enter the destination number when prompted:

```powershell
python call.py
```

Pass the number directly:

```powershell
python call.py +1234567890
```

On PowerShell, quote a phone number if needed:

```powershell
python call.py "+1234567890"
```

You can also enter a number in the web dashboard and select **Call**.

## Simulation Mode

Simulation mode sends a test callback to the voice webhook without placing a real Twilio call.

### From the command line

```powershell
python call.py --simulate +1234567890
```

Or set it in `.env`:

```dotenv
SIMULATE_MODE=true
```

Then run:

```powershell
python call.py +1234567890
```

Set `SIMULATE_MODE=false` for a real call.

## Available Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Application health/status check |
| GET | `/dashboard` | Web call dashboard |
| POST | `/trigger_call` | Starts a call or simulation from the dashboard |
| POST | `/voice` | Initial Twilio voice webhook |
| POST | `/process` | Processes speech results during a call |

## Booking Storage

Confirmed demo bookings are appended to `student_bookings.json` in the project root. The server must have write permission to this directory.

## Troubleshooting

### Missing environment variables

Ensure the required Twilio values and public URL values are set in `.env`. Restart Flask after editing the file.

### Call shows as failed

- Verify the Twilio account SID and auth token.
- Confirm `TWILIO_FROM_NUMBER` belongs to the Twilio account.
- Verify the destination number if the account is on a Twilio trial.
- Check Twilio's call error logs in the Twilio console.

### Twilio cannot reach `/voice`

- Confirm ngrok is running and forwarding to port `5000`.
- Use the HTTPS ngrok address.
- Set `VOICE_WEBHOOK_URL` to `<HTTPS_URL>/voice`.
- Keep Flask and ngrok running while making calls.

### Booking file is not updating

Run the application from the project directory and confirm that `student_bookings.json` is writable.

## Project Files

- `app.py` - Flask server and voice conversation flow
- `call.py` - Outbound Twilio call or simulation launcher
- `knowledge_base.py` - Course and FAQ knowledge
- `question_answerer.py` - Question detection and answer generation
- `sales_intelligence.py` - Sales prompts and conversation responses
- `course_booking.py` - Course selection and demo-slot helpers
- `booking_system.py` - Booking creation and storage
- `student_bookings.json` - Stored confirmed bookings
- `templates/index.html` - Web dashboard markup
- `static/app.js` - Dashboard call controls
