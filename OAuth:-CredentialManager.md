# OAuth - Credential Manager

## `Twitch`
Starts the OAuth authorization for Twitch Users.

### Example
```java
twitchClient.getCredentialManager().getOAuthTwitch().requestPermissionsFor("CHANNEL",
	TwitchScopes.USER_READ,
	TwitchScopes.USER_SUBSCRIPTIONS
);
```

### Scopes (Available)
| Scope | Description |
| ------ | ------------- |
| TwitchScopes.USER_READ | Read access to non-public user information, such as email address. |
| TwitchScopes.USER_BLOCKS_EDIT | Ability to ignore or unignore on behalf of a user. |
| TwitchScopes.USER_BLOCKS_READ | Read access to a user's list of ignored users. |
| TwitchScopes.USER_BLOCKS_EDIT | Ability to ignore or unignore on behalf of a user. |
| TwitchScopes.USER_FOLLOWS_EDIT | Access to manage a user's followed channels. |
| TwitchScopes.USER_SUBSCRIPTIONS | Read access to subscriptions of a user. |
| TwitchScopes.CHANNEL_READ | Read access to non-public channel information, including email address and stream key. |
| TwitchScopes.CHANNEL_EDITOR | Write access to channel metadata (game, status, etc). |
| TwitchScopes.CHANNEL_COMMERCIAL | Access to trigger commercials on channel. |
| TwitchScopes.CHANNEL_STREAM | Ability to reset a channel's stream key. |
| TwitchScopes.CHANNEL_SUBSCRIPTIONS | Read access to all subscribers to your channel. |
| TwitchScopes.CHANNEL_CHECK_SUBSCRIPTION | Read access to check if a user is subscribed to your channel. |
| TwitchScopes.CHAT_LOGIN | Ability to log into chat and send messages. |

## `Streamlabs`
Starts the OAuth authorization for Streamlabs Users.

### Example
```java
twitchClient.getCredentialManager().getOAuthStreamlabs().requestPermissionsFor("CHANNEL",
	StreamlabsScopes.DONATION_READ,
	StreamlabsScopes.DONATION_CREATE,
	StreamlabsScopes.ALERT_CREATE
);
```

### Scopes (Available)
| Scope | Description |
| ------ | ------------- |
| StreamlabsScopes.DONATION_READ | Access the donation list |
| StreamlabsScopes.DONATION_CREATE | Create custom donations |
| StreamlabsScopes.ALERT_CREATE | Trigger custom alerts |
