# Configuration options

## Auth
### require-registration

Default value: `true`\
Type: `boolean`\
When set to `false`, players do not need to register to play. If they are registered, they are stil prompted for authentication when joining.

***

### optional-mojang-login

Default value: `true`\
Type: `boolean`\
When enabled, attempts to first authenticate the player with mojang authentication. If an account with that name doesn't exist, the player is authenticated normally.

***

### require-password-to-register
Default value: `false`\
Type: `boolean`\
If enabled, players must use a master password to register.

***

### forced-offline-names
Default value: `[""]`\
Type: `String array`\
Names listed in this array won't use mojang authentication.

***

### session-time
Default value: `60`\
Type: `int`\
When a player leaves, it may for some time log back in without authenticating. This value defines this time in seconds.

***

### authentication-time
Default value: `20`\
Type: `int`\
Time the player has to authenticate/register.


## Database
### address
Default value: `"localhost"`\
Type: `String`\
Database address.

***

### username
Default value: `""`\
Type: `String`\
Database username.

***

### user-source-database
Default value: `""`\
Type: `String`\
Database used to authenticate the user.

***

### password
Default value: `""`\
Type: `String`\
Database user password.

***

### database
Default value: `"MinecraftAuth"`\
Type: `String`\
Database used to store all data.

***

### server-id
Default value: `"server"`\
Type: `String`\
Server name. Must be unique among all servers using the same database.


## PlayerActions
### allow-chatting
Default value: `false`\
Type: `boolean`\
When disabled, players cannot use chat when unauthenticated.


## Privacy
## announce-authentication
Default value: `false`\
Type: `boolean`\
**Curently unimplemented.** Announce when a player is authenticated.

***

### hide-inventory
Default value: `true`\
Type: `boolean`\
If enabled, unathenticated players can't see their inventory.

***

### hide-position
Default value: `true`\
Type: `boolean`\
If enabled, the player is teleported to 0, 0 when authenticating.

***

### hidden-y-level
Default value: `-55`\
Type: `int`\
Y level to wich the player is teleported when authenticating if `hide-position` is enabled. Suggested is below bedrock.

***

### show-in-player-list
Default value: `false`\
Type: `boolean`\
**Currently slightly broken.** Sets if players should be visible in player list during authentication.

***

### player-list-color
Default value: `reset`\
Type: `Formatting`\
This formatting is applied to player list names of unauthenticated players.


## Debug
### announce-auth-console
Default value: `false`\
Type: `boolean`\
When enabled, player authentication is announced to console.

***

### announce-log-in-attempt
Default value: `false`\
Type: `boolean`\
When enabled, players joining will be anounced to console, if they require authentication.

***

### log-mojang-account
Default value: `false`\
Type: `boolean`\
When enabled, players mojang account status is announced to console.