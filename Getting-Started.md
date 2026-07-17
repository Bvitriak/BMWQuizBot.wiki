# Getting Started

This page walks you through installing, configuring, and running the BMW Quiz Telegram Bot locally.

## Requirements

- Node.js version 18 or newer
- A Telegram account
- A bot token from [@BotFather](https://t.me/BotFather)

## 1. Clone the repository

```
git clone https://github.com/Bvitriak/BMWQuizBot.git
cd BMWQuizBot
```

## 2. Install dependencies

```
npm install
```

## 3. Configure the bot token

Create a `.env` file from the provided example and paste your token from @BotFather:

```
cp .env.example .env
```

Then edit `.env` and set:

```
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
```

> Never commit your `.env` file or a real bot token. Both `.env` and `users.json` are already listed in `.gitignore`.

## 4. Run the bot

```
node index.js
```

or

```
npm start
```

## Next steps

- See [Bot Commands](Bot-Commands) for the list of available commands.
- See [Contributing & Support](Contributing-and-Support) if you want to contribute or report an issue.