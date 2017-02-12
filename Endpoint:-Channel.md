# Endpoint - Channel

| Method | Description |
| ---- | --------------- |
| [getChannel](#getChannel) | Gets a specified channel object. |
| [getEditors](#getEditors) | Gets a list of users who are editors for a specified channel. |
| [getFollowers](#getFollowers) | Gets a list of users who follow a specified channel, sorted by the date when they started following the channel (newest first, unless specified otherwise). |
| [getTeams](#getTeams) | Gets a list of teams to which a specified channel belongs. |
| [getSubscriptions](#getSubscriptions) | Gets a list of users subscribed to a specified channel, sorted by the date when they subscribed. |
| [getSubscriptionByUser](#getSubscriptionByUser) | Checks if a specified channel has a specified user subscribed to it. |
| [getVideos](#getVideos) | Gets a list of videos from a specified channel. |
| [startCommercial](#startCommercial) | Starts a commercial (advertisement) on a specified channel. This is valid only for channels that are Twitch partners. |
| [deleteStreamKey](#deleteStreamKey) | Deletes the stream key for a specified channel. Once it is deleted, the stream key is automatically reset. |
| [setChannelEventListener](#setChannelEventListener) | Starts a listener for this channel, which will get all kind's of event's that can be handled using the EventSubscriber annotation. |

## `Endpoint`
Gets a ChannelEndpoint for a specific channel. All following methods will infer this channel.

### Example
```java
Optional<Long> channelId = twitchClient.getUserEndpoint().getUserIdByUserName("aimbotcalvin");
if(channelId.isPresent()) {
	ChannelEndpoint channelEndpoint = twitchClient.getChannelEndpoint(channelId);
} else {
	System.out.println("Error: Channel does not exist!");
}
```

## `getChannel`
Gets a specified channel object.

### Parameters
None

### Example
```java
// We already made sure the channel exists when getting the channel endpoint, so no more of that.
Channel channel = channelEndpoint.getChannel();
System.out.println("Channel " + channel.getDisplayName() + " registered at " + channel.getCreatedAt().toString() + " and has " + channel.getFollowers() + " Followers!");
```

### Return Object `Channel`
| Method| Type | Description |
| ---- | ---- | --------------- |
| channel.getId() | Long | Gets the channel id |
| channel.getCreatedAt() | Date | Gets the channel's creation date |
| channel.getDisplayName() | String | Gets the channel's display name (casesensitive) |
| channel.getName() | String | Gets the channel's name (all lowercase) |
| channel.getFollowers() | Long | Gets the channel's current followers |
| channel.getViews() | Long | Gets the channel's total views |
| channel.getStatus() | String | Gets the current channel status |
| channel.getGame() | String | Gets the current streamed Game |
| channel.getLogo() | String | Gets the url to the streamer's logo |
| channel.getLanguage() | String | Gets the channel language |
| channel.getMature() | Boolean | Is the channel set to mature only? |
| channel.getPartner() | Boolean | Is the channel twitch partner? |
| channel.getUrl() | String | Gets the url to the channel |
