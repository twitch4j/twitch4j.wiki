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

### Example

```java
TMIEndpoint tmiEndpoint = twitchClient.getTMIEndpoint();
Chatter chatter = tmiEndpoint.getChatters("kabajisenpai");
for(String user : chatter.getModerators()) {
	System.out.println("Moderator " + user + " is currently present!");
}
```

### Return Object `Chatter`
| Method| Type | Description |
| ---- | ---- | --------------- |
| chatter.getModerators() | `List<String>` | Gets the usernames of all present moderators |
| chatter.getStaff() | `List<String>` | Gets the usernames of all present twitch staff |
| chatter.getAdmins() | `List<String>` | Gets the usernames of all present twitch admins |
| chatter.getGlobalMods() | `List<String>` | Gets the usernames of all present global moderators |
| chatter.getViewers() | `List<String>` | Gets the usernames of all present viewers |
