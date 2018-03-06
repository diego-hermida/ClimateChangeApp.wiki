
# Requirements
The only requirements to install the Telegram Configurator are:
- The **Docker Engine**, release `17.09.0` or higher, which can be installed from [here](https://docs.docker.com/engine/installation/).
- **docker-compose**, latest version. It is available [here](https://github.com/docker/compose/releases).
- [Telegram](https://telegram.org/) (web client, Desktop app or the Android/iOS app).
- A Telegram account.

# Launching the Telegram Configurator

Launching the Configurator is easy if the requirements are satisfied. Please read carefully these steps, since minor errors can bring down all the installation process.

### 1. Get the latest release of the Configurator.
The latest release of the Configurator is available from [here](https://github.com/diego-hermida/ClimateChangeApp/releases/latest).

### 2. Unpack the release content.
- If downloaded as a `.tar.gz` file:
    ```
    $ tar -xzvf ClimateChangeApp-{VERSION}.tar.gz
    ```
- If dowloaded as a `.zip` file:
    ```
    $ unzip ClimateChangeApp-{VERSION}.zip
    ```

### 3. Get into the Configurator root directory.
```
$ cd ClimateChangeApp-{VERSION}/telegram_bot/
``` 


### 4. Make the configuration script runnable.
```
$ chmod +x install.sh
```

### 5. Run the configuration script.
```
$ install.sh [FORCE_BUILD=true] [SKIP_DEPLOY=false] [TELEGRAM_CONFIGURATOR_DEPLOY_ARGS=<args>]
```
#### Common configurations
- Recommended configuration:
```
$ ./install.sh
```
- Developer configuration (executes all deploy steps):
```
$ ./install.sh FORCE_BUILD=true SKIP_DEPLOY=false
```

#### Custom installations
Even though this `install.sh` script also provides an **Expert mode** (passing custom arguments to the script), the only allowed options here are:
- `--skip-all`: Skips all deployment operations.
- `--with-tests`: Executes the Telegram Configurator tests.

Passing one or the other parameter are equivalent to the configurations of the [previous section](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BTelegram-Configurator%5D-Configuration-and-installation#common-configurations). <br><br><br>

At this point, the Configurator will:
- Perform deploy actions (if `SKIP_DEPLOY` is `false`):
    - Run all the tests.
- Generate a Docker image of the Telegram Configurator.
- Run the Configurator inside a Docker container. 
> :point_right: If any of these actions fail, the build process will exit with a non-zero code (and fail).

After all the generated output, we should be seeing something similar to:

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/d6e5b391465284211d750e9e117b6915/Installation.png" style="max-width: 200px; align:center"/>

### 6. Start a conversation with the **@ClimateChangeAppBot**.
To do so, **open Telegram** in your preferred device, and search for `ClimateChangeAppBot`. It should appear a single result, whose **avatar** should be the [University of A Coruña](https://www.udc.es/?language=en) logo: <br>

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/1571989494b207c5250d1db7a8659481/IMG_5270.PNG" style="max-width: 200px; align:center"/><br><br>

### 7. Click on the bot's name, and press the `Start` button.

> :point_right: The `Start` button should be at the bottom of the screen. <br>

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/efb6efc618bb01925663c2b28c83dd65/90a5cbe5-c9d5-477c-b367-d82eb6ff2b60.JPG" style="max-width: 200px; align:center"/><br><br>

After that, a message **should have been sent** to the bot: <br>

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/38cc1c3b53aaceb7a7472573582994bf/IMG_5271.PNG" style="max-width: 200px; align:center"/><br><br>

### 8. Back on the installer, hit `Enter`.
If everything went OK, you should be seeing something similar to:

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/522fd03a44ac1b4eb11ed758883d5a10/Bot1.png" style="max-width: 200px; align:center"/><br><br>

### 9. Revise your device: You should have received a message from the bot.
The bot should have sent you a **numeric value**, your `CHAT_ID`:
> :point_right: You will need the `CHAT_ID` value on the next step. 

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/294acf3f953cc4ca17648ea22423b96b/IMG_5272.PNG" style="max-width: 200px; align:center"/><br><br>

### 10. Back on the Terminal, edit the `global_config.config` file.

```bash
$ cd .. && nano global_config/global_config.config
```

### 11. Edit the `TELEGRAM_CHAT_ID` field with the `CHAT_ID` received from the bot.

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/aaa16ad0c32bcc12a8e125a0e33ff039/Screen_Shot_2018-03-06_at_14.36.07.png" style="max-width: 200px; align:center"/><br>

Now, if you install any component, `CRITICAL` log records will be sent via Telegram to you.
> :warning: IMPORTANT: As the `install.sh` script warned, do **NOT** delete the conversation using the **Delete and Stop** option, but the **Delete** option instead. The **Delete and Stop** option would **block** the bot, and you would be missing **incoming messages**.

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/3bd460075ecbe22a4f277402500c16a6/IMG_5274.jpg" style="max-width: 200px; align:center"/><br><br>

> :point_right: If you ever use the **Delete and Stop** option, by [starting a new chat](https://github.com/diego-hermida/ClimateChangeApp/wiki/%5BTelegram-Configurator%5D-Configuration-and-installation#6-start-a-conversation-with-the-climatechangeappbot) with the bot, you will **unblock** it, and incoming messages will be received again! 

<br><br> This completes the installation process.
