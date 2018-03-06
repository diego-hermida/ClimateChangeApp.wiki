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

## Descriptive messages
When the bot sends an `ERROR` or `CRITICAL` message via Telegram, a lot of details are provided:
- **Component info**: This can either be `DCS` (for the Data Conversion Subsystem), `API` (for the Data Gathering Subsystem API component) or `DGS` (for the Data Gathering Subsystem).
- **Error level**: This can be `ERROR` or `CRITICAL`. This parameter can be configured at the [`global_config.config`] file.
- **Logger name**: By default, the logger name has the following structure: `<ModuleName>Logger`, so finding out the application the failed module given a logger name is trivial.
- **Subsystem ID**: The ID of the Subsystem instance, if available. Otherwise, `N/A` will be printed.
- **Execution ID**: The current execution ID, if available. Otherwise, `N/A` will be printed.
- **Timestamp**: Time instant in which the error was produced.
- **Caller**: This field will include info about the **file**, **line**, **module** and **thread** in which the error was produced.
- **Message**: The log record's message.
- **Stack trace**: If the error was produced by an exception, its stack trace will appear here. Otherwise `N/A` will be printed.

An example of a **generated message** looks like:

<img src="https://trello-attachments.s3.amazonaws.com/5a7c30130308ec4d4bd23095/5a882edca8669b018896d57b/043b06c2ca963a5949ac6af5d5f87a79/BotMessage.jpg" style="max-width: 200px; align:center"/> <br><br>

### What happens if Telegram is down, or the Telegram component is misconfigured?
In this case, the Telegram component will attempt to emit a `WARNING` log record:
```
[INFO] [DCS] [ID:1] [EXEC:2] 06-03-2018 03:42:32.654 {main.py:88 (main) @ MainThread}: 
    Determining if the Data Gathering Subsystem API is up.
[CRITICAL] [DCS] [ID:1] [EXEC:2] 06-03-2018 03:42:37.674 {main.py:93 (main) @ MainThread}: 
    An HTTP error occurred. The Subsystem will exit now, since the Data Gathering Subsystem API is unreachable.
[WARNING] [DCS] [ID:1] [EXEC:N/A] 06-03-2018 03:42:37.674 {log_util.py:55 (emit) @ MainThread}: 
    Error message could not be sent via Telegram. Cause: TELEGRAM_CHAT_ID is None (global_config.config).

```