# WhatsApp Messaging API with NestJS and Twilio

A simple REST API for sending WhatsApp template messages through Twilio.

The project demonstrates how to integrate a NestJS backend with the Twilio
Node.js SDK, accept message parameters through an HTTP endpoint, and send
personalized WhatsApp messages using Twilio Content Templates.

## Features

- Send WhatsApp messages through a REST endpoint.
- Use Twilio Content Templates.
- Pass dynamic variables to personalize messages.
- Configure Twilio credentials through environment variables.
- Return the Twilio Message SID after a successful API request.

## Technology Stack

- Node.js
- TypeScript
- NestJS
- Twilio Node.js SDK

## How It Works

1. A client sends a `POST` request to the API.
2. The controller receives the destination number, template SID, and variables.
3. The service sends the request to Twilio.
4. Twilio returns a Message SID, which the API returns to the client.

A successful response means Twilio accepted the API request. It does not
guarantee that the message was delivered or read.

## Requirements

- Node.js and npm.
- A Twilio account with WhatsApp messaging configured.
- A WhatsApp-enabled sender or a configured Twilio Sandbox for WhatsApp.
- A Twilio Content Template SID and any variables required by that template.
- A destination number eligible to receive the message. Sandbox or account
  restrictions may apply.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/nicolasmaurizi/nest-twillo.git
cd nest-twillo
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory:

```env
ACCOUNTSID=your_twilio_account_sid
AUTHTOKEN=your_twilio_auth_token
FROM=whatsapp:+1234567890
```

| Variable | Description |
| --- | --- |
| `ACCOUNTSID` | Your Twilio Account SID. |
| `AUTHTOKEN` | Your Twilio Auth Token. |
| `FROM` | Your WhatsApp-enabled Twilio sender, including the `whatsapp:` prefix. |

Use your own credentials and sender number. Keep the `.env` file private and
never commit real credentials to the repository.

### 4. Start the application

```bash
npm run start:dev
```

The API listens on port `3000`:

```text
http://localhost:3000
```

## API Endpoint

### Send a WhatsApp template message

```http
POST /messages/send
```

**Request body:**

```json
{
  "to": "whatsapp:+5491112345678",
  "contentSid": "HXxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "variables": {
    "1": "Nicolas",
    "2": "12345"
  }
}
```

| Field | Description |
| --- | --- |
| `to` | Recipient's WhatsApp number in international format, prefixed with `whatsapp:`. |
| `contentSid` | SID of the Twilio Content Template to send. |
| `variables` | Object containing the template variables and their values. |

The template variables must match the placeholders configured in your Twilio
Content Template. The phone number and template SID above are examples.

**Example request:**

```bash
curl -X POST http://localhost:3000/messages/send \
  -H "Content-Type: application/json" \
  -d '{
    "to": "whatsapp:+5491112345678",
    "contentSid": "HXxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "variables": {
      "1": "Nicolas",
      "2": "12345"
    }
  }'
```

On success, the endpoint returns the Message SID received from Twilio.

## Available Scripts

```bash
# Start the application
npm run start

# Start in development mode with file watching
npm run start:dev

# Build the application
npm run build

# Run the compiled application
npm run start:prod

# Run unit tests
npm run test

# Run end-to-end tests
npm run test:e2e
```

Run `npm run build` before `npm run start:prod`.

## Project Structure

```text
src/
├── app.controller.ts
├── app.module.ts
├── app.service.ts
├── main.ts
└── whatsapp/
    ├── whatsapp.controller.ts
    ├── whatsapp.module.ts
    └── whatsapp.service.ts
```

## Current Scope

This repository is a focused integration example. Before using it in a
production environment, consider adding:

- Authentication and authorization for the API.
- Request validation and rate limiting.
- Structured logging and monitoring.
- Delivery status callbacks.
- Retry and idempotency mechanisms.
- More extensive automated tests and error handling.

## Author

**Nicolás Maurizi**

[GitHub](https://github.com/nicolasmaurizi)
