# Environmental Variables

> **Important:** The values in the `.env` must be kept safe as anyone with those values could cause harm. If these values get leaked, please reset/disable them as soon as possible. Treat this file like a place where you keep all your important passwords & only let people you trust permission to view this file.

## Application (`required`)

### Step 1: Creating a Discord Bot

1. **Go to the Discord Developer Portal**
   - Visit [Discord Developer Portal](https://discord.com/developers/applications).
   
2. **Create a New Application**
   - Click on "New Application".
   - Provide a name for your application and click "Create".

### Step 2: Configuring the Bot

1. **Navigate to the "Bot" Section**
   - In your application settings, go to the "Bot" tab.
   - Click on "Add Bot" and confirm by clicking "Yes, do it!".

2. **Disable the "Public Bot" Option**
   - In the "Bot" section, scroll down to the "Public Bot" option.
   - Toggle it off to make the bot private.

3. **Enable "Presence Intent", "Server Members Intent", and "Message Content Intent"**
   - In the "Privileged Gateway Intents" section, enable the "Presence Intent", "Server Members Intent", and "Message Content Intent".

### Step 3: Obtaining the Bot Token

1. **Copy the Bot Token**
   - In the "Bot" section, click on "Reset Token" under the "Token" section & copy the new token. 

### Step 4: Assigning Admin Permissions

1. **Generate OAuth2 URL for Bot**
   - In your application settings, go to the "OAuth2" tab.
   - Under "OAuth2 URL Generator", select the "applications.commands" & "bot" scope.
   - Scroll down and select "Administrator" under "Bot Permissions".

2. **Add the Bot to Your Server**
   - Copy the generated URL and paste it into your browser.
   - Select the server you want to add the bot to and click "Authorize".

## Database (`required`)

> **Note:** If your using [MSCT](https://dash.mc-servers.tech/affiliate/0mioHEZa) as your hosting provider you're in luck because they offer a free MySQL database for all their discord bot plans. So, no need to follow the bellow guild just head to your server's `Databases` tab & create a new database.

#### Using a MySQL Database Server

1. **Sign Up for a MySQL Database Service**
   - Choose a provider like [Heroku](https://www.heroku.com), [Freemysqlhosting.net](https://www.freemysqlhosting.net), or [Freesqldatabase.com](https://www.freesqldatabase.com).
   - Sign up and log in to the provider's platform.

2. **Create a New Database**
   - Follow the provider's instructions to create a new MySQL database instance.
   - Note down the database credentials (hostname, username, password & port).

3. **Connect to the Database**
   - Use a MySQL client like [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) or command-line tools.
   - Connect to the database using the credentials provided.

#### Manually Creating or Hosting a MySQL Database

1. **Install MySQL Server**
   - Download and install MySQL from [the official website](https://dev.mysql.com/downloads/mysql/).
   - Follow the installation instructions for your operating system.

2. **Start the MySQL Server**
   - Start the MySQL server service. This can typically be done via command line or through a service manager.

3. **Secure the MySQL Installation**
   - Run `mysql_secure_installation` to configure security settings for your MySQL installation.

4. **Create a New Database**
   - Log in to the MySQL server using the root account.
     ```sh
     mysql -u root -p
     ```
   - Create a new database:
     ```sql
     CREATE DATABASE mydatabase;
     ```

5. **Create a New User and Grant Permissions**
   - Create a new user and grant necessary permissions:
     ```sql
     CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
     GRANT ALL PRIVILEGES ON mydatabase.* TO 'newuser'@'localhost';
     FLUSH PRIVILEGES;
     ```

6. **Connect to the Database**
   - Use a MySQL client or command-line tools to connect to the database:
     ```sh
     mysql -u newuser -p mydatabase
     ```

## Cashing (`required`)

### Step 1: Sign Up and Log in to Redis Cloud
   - Go to [Redis Cloud](https://cloud.redis.io/).
   - Sign up for an account or log in if you already have one.

### Step 2: Create a Redis Database
   - In the Redis Cloud console, click on "Create Database".
   - Select "Cache".
   - Choose a subscription plan. You can start with a free tier.
   - Configure your database:
     - Set a name for your database.
     - Select the cloud provider and region closest to your application server.
     - Configure memory limits and other settings according to your needs.

## NamelessMC (`optional`)

### Step 1: Log into the StaffCP of your website
   - Click on the gear icon next to your profile. (the location can change if your using a template)
   - You might be asked to enter your password for a security check.
   
### Step 2: Getting API URL & Key
   - Head over to `Configuration > API`.
   - Toggle the `Enabled API` option to on.
   - Your website's API URL & KEY should now be visible.

## MCStatistics (`optional`)

### Step 1: Log into MCStatistics
   - Head over to [MCStatistics](https://mcstatistics.org).
   - Click on "Login" at the top right.
   
### Step 2: Getting Secret Key
   - Head over to your [dashboard](https://mcstatistics.org/dashboard).
   - Click on the server/group you want to link BotBuilder with.
   - Then head over to the `settings` option on the left of your server/group.
   - You should be able to see your server/group secret key.

## AI (`optional`)

### Step 1: Creating a cloud project
   - Head over to [Google Docs](https://cloud.google.com/resource-manager/docs/creating-managing-projects#console) where they have a good guild to how you can create a project.

### Step 2: Creating your API Key
   - Head over to [Google AI Studio](https://aistudio.google.com/apikey).
   - Login to your Google account if asked.
   - Select your project & click "Create API Key in existing project"

# Configuration Variables

## productionGuildID 

This is your public discord server ID.

Eg: `"productionGuildID": "1055384504841285682"`

## developmentGuildID

This is your development discord server ID. This can be same as your `productionGuildID` but your bot will then treat every member on your server as a developer, allowing any member on your server to use `dev only` actions. When an action is marked as `dev only` that action can only be runed on this server.

Eg: `"developmentGuildID": "1220680255078010901"`

## isMaintenanceEnabled

The default value is set to false. If it was set to true, your bot will be in maintenance mode & all actions will be blocked but for members in your development server will still be able to perform these actions.

Eg: `"isMaintenanceEnabled": false`

## minecraftServerIP

This is your Minecraft server IP.

Eg: `"minecraftServerIP": "hypixel.net"`

## isMinecraftServerBedrock

Set this to true if your Minecraft server IP you provided is Bedrock.

Eg: `"isMinecraftServerBedrock": false`

## geminiModel

This is the [Gemini Model](https://ai.google.dev/gemini-api/docs#meet-the-models) you want to use.

Eg: `"geminiModel": "gemini-1.5-flash"`

## disabledCategories

A list of all the action category names you want to disable.

Eg: `"disabledCategories": ["categoryOne", "categoryTwo"]`

## webServerIP

This is your server IP for the API.

Eg: `"webServerIP": "localhost"`

## webServerPort

This is the extra port for the API. Setting it to `0` will get your bot to use any aviable port.

Eg: `"webServerPort": 3000`

## appMotto

This is the text you want to add to the footer section of every embed. If set your bot's logo will also be displayed.

Eg: `"appMotto": "Your Free, Open-Source, All-In-One Discord Companion"`

## appActivity

This is your bot's activity status.

Eg: `"appActivity": "🤖 Powered by BotBuilder!"`

## punishmentAppealLink

This is for your punishment appleal link. This is so that member who get's punished can appeal using this link.

Eg: `"punishmentAppealLink": "N/A"`

## autoModEnvProtection

Enabling this will create a new rule for your AutoMod in your production server that will block & timeout members who send messages that have send messages that contain values from your `.env` file.

> **Important:** Enabling this is not recommended because then members that have permission to view your AutoMod rules or your server's Audit Logs can see your values in your `.env` file. If you do want to enable this feature make sure that only your trusted staff members can view your server's Audit Logs & AutoMod rules. Keep in mind that some bots log changes to AutoMod's Rules so, disabling these logs would also be a good idea.

Eg: `"autoModEnvProtection": false`