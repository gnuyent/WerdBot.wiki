# Installation

Before running the bot, you must install [NodeJS v10+](https://nodejs.org/en/) and [git](https://git-scm.com/) for your respective operating system.

Then, clone the repository to an easily-accessible directory:

```
cd ~/Desktop # Example location
git clone https://github.com/gnuyent/WerdBot.git
```

Enter the newly-created directory and [configure the bot](https://github.com/gnuyent/WerdBot/wiki/configuration):

```
cd WerdBot
nano config.json
```

Then, install the required dependencies:

```
npm install --production
```

Run the following command to start the bot:

```
node werd.js
```

That's it!

If you want to see all the commands together:

```
cd ~/Desktop
git clone https://github.com/gnuyent/WerdBot.git
cd WerdBot
nano config.json
npm install --production
node werd.js
```