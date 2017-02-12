# Endpoint - Channel

| Method | Description |
| ---- | --------------- |
| [getChannel](#getChannel) | Gets a specified channel object. |

## `Endpoint`
Gets a ChannelEndpoint for a specific channel. All following methods will infer this channel.

### Example
```java
Long channelId = twitchClient.getUserEndpoint().getUserIdByUserName("aimbotcalvin").get();
ChannelEndpoint channelEndpoint = twitchClient.getChannelEndpoint(channelId);
```

## `getChannel`
Gets a specified channel object.

### Parameters

| Name | Required | Type | Description |
| ---- | ---- | ---- | --------------- |

### Example Request

```java
TMIEndpoint tmiEndpoint = twitchClient.getTMIEndpoint();
Chatter chatter = tmiEndpoint.getChatters("kabajisenpai");
for(String user : chatter.getModerators()) {
	System.out.println("Moderator " + user + " is currently present!");
}
```