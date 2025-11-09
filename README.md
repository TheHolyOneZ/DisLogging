# DisLogging
A comprehensive logging extension for Discord bots that provides detailed event tracking and audit capabilities for server administrators. This system logs various server activities to designated channels, helping server owners maintain oversight and accountability.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# Discord Advanced Logging System

A comprehensive logging extension for Discord bots that provides detailed event tracking and audit capabilities for server administrators. This system logs various server activities to designated channels, helping server owners maintain oversight and accountability.

## Purpose

The DisLogging extension serves as a complete server monitoring solution that:
- Provides transparency for server administration
- Creates audit trails for moderation actions
- Helps troubleshoot server issues
- Monitors user activity and behavior
- Maintains records of important server changes

## Features

- **Message Logs**: Track message creation, edits, deletions, and bulk deletions
- **Voice Channel Logs**: Monitor voice channel joins, leaves, moves, and state changes
- **Member Logs**: Record member joins, leaves, and profile updates
- **Webhook Logs**: Track webhook creation, deletion, and updates
- **Channel Logs**: Monitor channel creation, deletion, and modifications
- **Role Logs**: Track role creation, deletion, and permission changes
- **Server Logs**: Record server setting changes and updates
- **Moderation Logs**: Track bans, unbans, and other moderation actions

## Commands (all commands are hybrid)

### Admin Configuration Commands
- `/logs` - Shows the main logging menu with all available options
- `/logs setup [channel]` - Interactive setup wizard for all log types with optional default channel
- `/logs status` - View current logging configuration for all log types
- `/logs message` - Configure message logging settings
- `/logs voice` - Configure voice channel logging settings
- `/logs member` - Configure member join/leave logging settings
- `/logs webhook` - Configure webhook logging settings
- `/logs channel` - Configure channel logging settings
- `/logs role` - Configure role logging settings
- `/logs server` - Configure server logging settings
- `/logs moderation` - Configure moderation action logging settings

### Testing Commands
- `!testlogs` - Run a comprehensive test of all enabled logging systems
- `!testvoice` - Create test voice channels to verify voice logging
- `!cleanvoice` - Remove test voice channels after testing
- `!testusermessage` - Instructions for testing message logging with user messages

## Recommended Setup

For optimal server monitoring, we recommend:

1. **Dedicated Logging Category**: Create a category specifically for logs with appropriate permissions
2. **Separate Channels for Critical Logs**: Use separate channels for moderation and message logs
3. **Staff-Only Access**: Restrict access to log channels to server staff only
4. **Regular Verification**: Periodically check that logs are functioning correctly with `!testlogs`
5. **Complete Coverage**: Enable all log types for comprehensive server monitoring

## Best Practices

- **Message Logs**: High-traffic servers may want to use a dedicated channel just for message logs
- **Moderation Logs**: Essential for accountability among staff members
- **Member Logs**: Particularly useful for tracking potential raid activity
- **Role & Channel Logs**: Important for tracking administrative changes
- **Voice Logs**: Helpful for resolving user disputes in voice channels

## Configuration Options

Each log type can be:
- Enabled or disabled independently
- Directed to any text channel
- Configured through an interactive button interface

## Technical Details

- Logs are stored in JSON format in the `data/logging/` directory
- Each guild has its own configuration file
- Debug options can be enabled in the code for troubleshooting
- The extension uses Discord's audit logs for additional context when available

## Debug Options

The extension includes several debug flags that can be enabled for troubleshooting:
- `DEBUG_LOGGING` - General logging operations
- `DEBUG_EVENTS` - Event triggers
- `DEBUG_CONFIG` - Configuration operations
- `DEBUG_SEND` - Log sending operations

## Requirements

- Discord.py 2.0 or higher
- Administrator permissions to configure logging
- Appropriate channel permissions for the bot to send messages
