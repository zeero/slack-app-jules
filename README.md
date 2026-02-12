# Slack Bolt Getting Started App

This is a basic Slack Bolt application implemented based on the [official guide](https://docs.slack.dev/tools/bolt-js/ja-jp/getting-started/).

## Features

- Uses Socket Mode
- Listens for "hello" messages and responds with a greeting

## Slack App Configuration

To run this app, your Slack App must be configured with the following:

- **Bot Token Scopes**
  - `chat:write`: Required to send messages.
- **Event Subscriptions**
  - `message.channels`: Required to listen for messages in public channels.
- **App-Level Token Scopes**
  - `connections:write`: Required to use Socket Mode.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure environment variables:
   Copy `.env.example` to `.env` (or set them in your environment):
   ```bash
   cp .env.example .env
   ```
   Fill in the following values from your Slack App settings:
   - `SLACK_BOT_TOKEN`: OAuth & Permissions -> Bot User OAuth Token
   - `SLACK_SIGNING_SECRET`: Basic Information -> App Credentials -> Signing Secret
   - `SLACK_APP_TOKEN`: Basic Information -> App-Level Tokens -> connections:write scope

3. Run the app:
   Using Node.js 20.6.0+ (native environment file support):
   ```bash
   node --env-file=.env app.js
   ```
   Or manually exporting:
   ```bash
   source .env
   node app.js
   ```

## Development

- `app.js`: Main application file
- `.env.example`: Template for environment variables
