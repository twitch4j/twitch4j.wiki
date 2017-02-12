# Client Builder

## `TwitchClient`
The TwitchClient is the central component of the api, which will be accessible in almost every class.

To use the API you need to get a APPLICATION_ID and a APPLICATION_SECRET.

You can create a new App [here](https://www.twitch.tv/kraken/oauth2/clients/new)!
Here you need to provide the following information:

| Name | Value |
| ---- | --------------- |
| Name | Your application Name |
| Redirect URI (Required for the oauth integration) | http://127.0.0.1:7090/oauth_authorize_twitch |
| Application Category | Application Integration |

**Plase write your secret down immediately.** It will not be shown again, you can only generate new ones on your [`connections page`](https://www.twitch.tv/settings/connections). This is also where you can find all of your apps, or change the configuration/generate a new secret key.

### Example
```java
TwitchClient twitchClient = TwitchClient.builder()
	.clientId("Twitch App Id")
	.clientSecret("Twitch App Secret")
	.configurationAutoSave(true)
	.configurationDirectory(new File("").getAbsolutePath())
	.build();
```

## `Streamlabs Client`
If you want to use the StreamlabsClient, you need to add the following code **before** initializing the TwitchClient.

You will also need a APPLICATION_ID and a APPLICATION_SECRET from Streamlabs.

You can create a new App [here](https://streamlabs.com/oauth/apps/register)!
Here you need to provide the following information:

| Name | Value |
| ---- | --------------- |
| Name | Your application Name |
| Redirect URI (Required for the oauth integration) | http://127.0.0.1:7090/oauth_authorize_streamlabs |

**Plase write your secret down immediately.** It will not be shown again, you can only generate new ones on your [`api settings`](https://streamlabs.com/dashboard/api-settings). This is also where you can find all of your apps, or change the configuration/generate a new secret key.

### Example
```java
StreamlabsClient streamlabsClient = StreamlabsClient.builder()
	.clientId("Streamlabs App Client Id")
	.clientSecret("Streamlabs App Secret")
	.build();
```

You will also need one line to the TwitchClient builder, so your code would look like this:
```java
TwitchClient twitchClient = TwitchClient.builder()
	.clientId("Twitch App Id")
	.clientSecret("Twitch App Secret")
	.configurationAutoSave(true)
	.configurationDirectory(new File("").getAbsolutePath())
	.streamlabsClient(streamlabsClient)
	.build();
```