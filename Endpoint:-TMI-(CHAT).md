# Endpoint - Twitch Messaging Interface (TMI)
The Twitch IRC Server handles the chat on-stream. This Endpoint provides data from the irc server.

| Method | Description |
| ---- | --------------- |
| [getChatters](#getChatters) | Get information about the channel's current chatters. (Admins, Global Mods, Staff, Moderators, Viewers) |

## `getChatters`
Get information about the channel's current chatters. (Admins, Global Mods, Staff, Moderators, Viewers

### Parameters

| Name | Required | Type | Description |
| ---- | ---- | ---- | --------------- |
| channelName | **required** | String | Twitch Channelname (as in twitch.tv/channel) |

### Example Request

```java
TMIEndpoint tmiEndpoint = twitchClient.getTMIEndpoint();
Chatter chatter = tmiEndpoint.getChatters("kabajisenpai");
for(String user : chatter.getModerators()) {
	System.out.println("Moderator " + user + " is currently present!");
}
```