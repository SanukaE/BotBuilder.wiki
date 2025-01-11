## Installing On A Server

1. **Creating a server**

- Pick a good hosting provider that supports hosting a Discord bot on NodeJS.
- Some good providers are [Bot-Hosting.net](https://bot-hosting.net/?aff=729925442324398160) & [MCST](https://dash.mc-servers.tech/affiliate/0mioHEZa) as they are free, 24/7 online & have a relative good uptime.
- Most providers have different ways of creating a server therefore I can't help you here. But most providers follow the same steps, creating an account, picking a hosting plan, and then making the purchase.

> **Note:** BotBuilder requires a MySQL database and an additional port, so it is highly recommended that you try hosting on [MCST](https://dash.mc-servers.tech/affiliate/0mioHEZa).

2. **Setting up the server**

- Download the latest version of BotBuilder from [here](https://github.com/SanukaE/BotBuilder/releases). This is the file with the name `BotBuilder-v1.x.x.zip`.
- Once the file is downloaded to your computer, upload it into your server file manager.
- Once the upload is complete, unarchive/unzip the file. In most servers, this is done by clicking on the three dots on the right side of the file & then clicking on "unarchive".
- You should see all the zip file contents being extracted into your root directory. Once this is done you can delete the `BotBuilder-v1.x.x.zip` file as it is no longer needed.

3. **Adding the necessary files**

- Download the [config.json](https://github.com/user-attachments/files/18385383/config.json) file.
- Create a file named `.env` & copy the contents below to that file.
 
```env
#Application
APP_TOKEN = "YOUR_APP_TOKEN"

#Database
MYSQL_HOST = "YOUR_MYSQL_HOSTNAME"
MYSQL_PORT = "YOUR_MYSQL_PORT"
MYSQL_USER = "YOUR_MYSQL_USERNAME"
MYSQL_PASSWORD = "YOUR_MYSQL_PASSWORD"

#Cashing
REDIS_HOST = "YOUR_REDIS_HOSTNAME"
REDIS_PORT = "YOUR_REDIS_PORT"
REDIS_USERNAME = "YOUR_REDIS_USERNAME"
REDIS_PASSWORD = "YOUR_REDIS_PASSWORD"

#NamelessMC
NAMELESSMC_API_URL = "YOUR_NAMELESSMC_API_URL"
NAMELESSMC_API_KEY = "YOUR_NAMELESSMC_API_KEY"

#MCStatistics
MCSTATISTICS_SECRET = "YOUR_MCSTATISTICS_SECRET"

#AI
GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
```

- Once done upload both files to your server.

> **Important:** The values in the `.env` must be kept safe as anyone with those values could cause harm. If these values get leaked please reset/disable them as soon as possible. Treat this file like a place where you keep all your important passwords & only let people you trust permission to view this file.

4. **Setup your bot**

- Now that with all the necessary files added it's time to move on to setting up your bot.
- This is done by changing those values in the `config.json` & `.env` files.
- Head over to the [Variables](https://github.com/SanukaE/BotBuilder/wiki/Variables) section of this wiki to find out what each value does & change them to your liking.

5. **Start your bot**

- Once you have set up your bot to your liking it's time to get your bot online.
- First, make sure your bot is already on your production & development servers with administrative permission. If not invite the bot to those servers & give it `Administory` permission.
- Second, on both your servers (production & development) move the role with your bot's name to the top of all your member roles & below your moderation roles.
- Now start your server. In most hosting providers you can do this by heading over to your server's console and clicking the start button.
- You should see a message on the console saying `[Systeum] Logged in as {your bot tag}!`.
- You're all done! Your bot is now powered by BotBuilder & thank you for choosing us.

6. **What's Next?**

- Join our [Discord server](https://discord.gg/fpkASGjwYT) to get the latest updates on my projects, make suggestions, or get help. Anyone is welcome to join!
- This project is free & I would like to keep working on projects like these so it would mean a lot if you could make a generous contribution to the project by making a one-time donation of any amount [here](https://buy.stripe.com/28oeVWcQX6881Hi6oo).


## Installing In An IDE

1. **Install Required Software**

- Ensure you have Node.js installed. Download and install it from [nodejs.org](https://nodejs.org/).
- Install Visual Studio Code (or your preferred IDE) from [code.visualstudio.com](https://code.visualstudio.com/).
- For the sake of this guild I will be using Visual Studio Code.

2. **Clone the Repository**

- Open Visual Studio Code.
- Open the terminal in Visual Studio Code by selecting `View > Terminal` from the top menu.
- Clone the repository using the following command:

```sh
git clone https://github.com/SanukaE/BotBuilder.git
```

- Navigate to the cloned repository:

```sh
cd BotBuilder
```

3. **Install Dependencies**
   
- In the terminal, run the following command to install the necessary dependencies:

```sh
npm install
```

or

```sh
pnpm install
```

3. **Adding the necessary files**

- Download the [config.json](https://github.com/user-attachments/files/18385383/config.json) file.
- Create a file named `.env` & copy the contents below to that file.
 
```env
#Application
APP_TOKEN = "YOUR_APP_TOKEN"

#Database
MYSQL_HOST = "YOUR_MYSQL_HOSTNAME"
MYSQL_PORT = "YOUR_MYSQL_PORT"
MYSQL_USER = "YOUR_MYSQL_USERNAME"
MYSQL_PASSWORD = "YOUR_MYSQL_PASSWORD"

#Cashing
REDIS_HOST = "YOUR_REDIS_HOSTNAME"
REDIS_PORT = "YOUR_REDIS_PORT"
REDIS_USERNAME = "YOUR_REDIS_USERNAME"
REDIS_PASSWORD = "YOUR_REDIS_PASSWORD"

#NamelessMC
NAMELESSMC_API_URL = "YOUR_NAMELESSMC_API_URL"
NAMELESSMC_API_KEY = "YOUR_NAMELESSMC_API_KEY"

#MCStatistics
MCSTATISTICS_SECRET = "YOUR_MCSTATISTICS_SECRET"

#AI
GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
```

> **Important:** The values in the `.env` must be kept safe as anyone with those values could cause harm. If these values get leaked please reset/disable them as soon as possible. Treat this file like a place where you keep all your important passwords & only let people you trust permission to view this file.

4. **Setup your bot**

- Now that with all the necessary files added it's time to move on to setting up your bot.
- This is done by changing those values in the `config.json` & `.env` files.
- Head over to the [Variables](https://github.com/SanukaE/BotBuilder/wiki/Variables) section of this wiki to find out what each value does & change them to your liking.
- Once done, run the build command in the terminal:

```sh
npm run build
```

or

```sh
pnpm build
```

5. **Run the Bot**
   
- In the terminal, start the bot using the following command:

```sh
npm start
```

or

```sh
pnpm start
```

- This will display run the bot in production mode. If your looking to run the application in developer mode run the following command:

```sh
npm run dev
```

or 

```sh
pnpm dev
```

> **Note:** The only difference between developer mode & production mode is that in developer mode changes you make gets automatically gets registered to the bot without haveing to restart the program. But this is only limited to certain features thats support this.

- You should see a message indicating that the bot has logged in successfully.

6. **What's Next?**

- Join our [Discord server](https://discord.gg/fpkASGjwYT) to get the latest updates on my projects, make suggestions, or get help. Anyone is welcome to join!
- This project is free & I would like to keep working on projects like these so it would mean a lot if you could make a generous contribution to the project by making a one-time donation of any amount [here](https://buy.stripe.com/28oeVWcQX6881Hi6oo).