# Motivation
The main purpose of this component is to make the **sysadmin** do not have to be consulting the **log** and **`.state`** files frequently, in order to ensure that the application components have a *correct behaviour*.
> :warning: This component is also subject to failure, so an *absolute* trust in this component is not recommended.

# Features

## Configurable
The Telegram Configurator component can be configured in two files:
- The [`global_config.config`]() file configures **general/relevant** aspects.
- The [`config.config`]() file, located in the `ClimateChangeApp/telegram_bot/config` package, configures **implementation** aspects.

## Friendly CLI
The Telegram Configurator is a command line tool with a **friendly** interface. It is easy to use (you only have to do one thing), and it will notify you whether or not the configuration has been successful:
- **Successful** configuration:

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/522fd03a44ac1b4eb11ed758883d5a10/Bot1.png" style="max-width: 200px; align:center"/><br><br>

- **Unsuccessful** configuration (conversation not started): 

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/88d7ca3050d7c54dc877b2e8900c72ac/Bot2.png" style="max-width: 200px; align:center"/> <br><br>

- **Unsuccessful** configuration (bot blocked by user): 

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/62a3d3653055e81af3899852b138b011/Bot3.png" style="max-width: 200px; align:center"/> 

## Fast and secure
Learn more about Telegram [speed](https://telegram.org/blog/encrypted-cdns) and [security](https://telegram.org/faq#security).

## Configurable at Subsystem instance level
Each Subsystem instance has its own `global_config.config` file. This file has a `CHAT_ID` key, which must be filled with the numeric value received from the **@ClimateChangeAppBot** when launching the [`install.sh`]() script. <br>
However, this value can be **different** for each deployed component, allowing multiple Telegram users to monitorize the application.
