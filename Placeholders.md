Almsot all placeholder are built around the concept of object.  
Each placeholder can contain a property, for example a player contains property such as `name, hp, x, y, z`.  
We references these properties with `{player.name}, {player.hp}, {player.x}, {player.y}, {player.z}`.  

A property may also have another object, for example:  
A `member` refers to a **Guild Member**, inside member will have a `user` property that contains `name, tag, id, avatarURL`.  
We can reference them with `{member.user.name}, {member.user.tag}, {member.user.id}, {member.user.avatarURL}`.  

## Discord
### Guild
- `name` - Name of the guild
- `memberCount` - Member count of the server
- `iconURL` - Guild Icon URL
- `owner` - A **Guild Member** object of the server owner
- `bannerURL` - Banner URL of the server, if any

### Channel
- `name` - Channel name
- `id` - Channel ID
- `mention` - Mention tag of the channel, e.g. <@#ID>
- `topic` - Topic of the channel

### Guild Member
- `nickOrUsername` - Nickname or member's username if no nickname  
- `user` - **User** object of this member

### User
- `username` - Username of the Discord User  
- `tag` - Username + discriminator (Name#0000)  
- `id` - ID of the user  
- `avatarURL` - Avatar URL of the user

### File Attachment
- `name` - File name of the attachment
- `ext` - File extension of the attachment
- `url` - Download URL of the file
- `size` - File size of the file, formatted as `X.XMB`

### Message
- `content` - The text content of the message
- `jumpURL` - The URL of this message, when clicked in a Discord Client it will jump to that message
- `author` - The **Guild Member** object of the author of this message

## Minecraft
WIP.