# EnglishBot Kwork

EnglishBot Kwork is a Telegram bot that helps users practice English via voice messages. It uses OpenAI for generating replies and Google Cloud Text-to-Speech for audio responses.

## Prerequisites

- **.NET 8 SDK** installed on your machine
- A **Telegram bot token**
- **OpenAI API key** for Whisper and ChatGPT
- **Google Cloud Text‑to‑Speech API key and service account JSON**
- An accessible **SQL Server** instance

## Configuration

All settings are stored in `EnglishBot Kwork/appsettings.json`. Replace the placeholders with your own values:

```json
{
  "OpenAI": {
    "ApiKey": "YOUR_OPENAI_KEY"
  },
  "Google": {
    "ApiKey": "YOUR_GOOGLE_TTS_KEY",
    "CredentialFile": "service-account.json"
  },
  "Telegram": {
    "BotToken": "YOUR_TELEGRAM_TOKEN"
  },
  "ConnectionStrings": {
    "DefaultConnection": "YOUR_SQLSERVER_CONNECTION"
  },
  "StartImageFileName": "MARS.png",
  "GeneralAdminUsername": "@your_admin",
  "Payments": {
    "AdminUsername": "@payments_admin",
    "Providers": [
      { "Name": "Provider1", "Token": "token1", "ProPrice": 66500 }
    ]
  }
}
```

- **OpenAI.ApiKey** – key used for STT speech recognition and ChatGPT.
- **Google.ApiKey** – key for Google Text‑to‑Speech.
- **Google.CredentialFile** – path to the service account JSON file (copied next to the executable).
- **Telegram.BotToken** – token from [@BotFather](https://t.me/BotFather).
- **ConnectionStrings.DefaultConnection** – SQL Server connection string for the bot database.
- **StartImageFileName** – picture shown on `/start` (place the file in the working directory).
- **GeneralAdminUsername** – Telegram username allowed to give PRO access via `/Give_Pro`.
- **Payments** – settings for payment providers. Each provider needs a `Name`, `Token` (provider token), and `ProPrice` (price in cents). `AdminUsername` is displayed if users should contact you manually.

## Running the Bot

1. Ensure the models inside `EnglishBot Kwork/models` remain in place—they are required for speech recognition.
2. Restore packages and run the application:

```bash
cd "EnglishBot Kwork"
dotnet run
```

The bot will migrate the database on first launch and start polling Telegram.

## Available Commands

The bot understands several commands typed in chat:

- **/start** – start interaction and select language.
- **/Change_voice** – choose one of the available voices.
  **/Language** – change the menu language at any time.
- **/Level** – set your English proficiency level.
- **/Change_topic** – pick a conversation topic (role play, general, or grammar).
- **/Buy** – show payment options to purchase PRO access.
- **/Give_Pro** – (admin only) grants PRO to another user.

Besides commands, you can send voice or text messages. After each reply you can press the "Translate" button to get the last answer in Russian.

## Building

Use the solution file `EnglishBot Kwork.sln` to build in Visual Studio or execute:

```bash
dotnet build "EnglishBot Kwork.sln"
```

