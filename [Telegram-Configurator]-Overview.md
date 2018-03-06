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

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/e1d295539024dc5cc0712e82a6228dc7/Bot1.png" style="max-width: 200px; align:center; margin-bottom: 20px"/><br><br>

- **Unsuccessful** configuration: 

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/a6c0b0997e2e0ea3f117f48e045b4886/Bot2.png" style="max-width: 200px; align:center"/> <br><br>

