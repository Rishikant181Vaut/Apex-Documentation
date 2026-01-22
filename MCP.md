# Apex MCP Server Documentation

## Overview

The Apex MCP Server enables AI assistants to interact with social media platforms and perform automated operations through a standardized Model Context Protocol (MCP) interface.

MCP is a standardized protocol for communication between AI models and external tools/services. The Apex MCP Server provides comprehensive social media automation capabilities including:

- User operations and profile management
- Content posting, searching, and engagement
- List management and organization
- Direct messaging and communication
- Advanced search and analytics

---

## Setup and Installation

### Prerequisites

Before setting up the Apex MCP Server, you'll need:
- An Apex platform account with API access
- API credentials (API key from your Apex dashboard)

The Apex MCP Server is hosted at `https://api.apexagents.ai/mcp/sse` - no local installation required.

### Configuration via JSON (Claude Desktop)

To configure the Apex MCP Server in Claude Desktop or other MCP-compatible clients, add the following to your MCP settings configuration file:

**Location of config file:**
- **MacOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%/Claude/claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

**Configuration:**

```json
{
  "mcpServers": {
    "apex": {
      "url": "https://api.apexagents.ai/mcp/sse",
      "transport": {
        "type": "sse"
      },
      "headers": {
        "Authorization": "Bearer your_apex_api_key_here"
      }
    }
  }
}
```

Replace `your_apex_api_key_here` with your actual API key from the Apex platform dashboard.

### Configuration via Command Line (Claude CLI)

If you're using the Claude CLI, you can add the Apex MCP Server with the following command:

```bash
claude mcp add -t sse -H "Authorization: Bearer <api_key>" -- apex https://api.apexagents.ai/mcp/sse
```

Replace `<api_key>` with your actual API key from the Apex platform dashboard.

**Command breakdown:**
- `-t sse` - Specifies Server-Sent Events transport
- `-H "Authorization: Bearer <api_key>"` - Adds authentication header
- `-- apex` - Names the MCP server "apex"
- `https://api.apexagents.ai/mcp/sse` - Server endpoint URL

### Verifying Connection

After adding the configuration:
1. Restart Claude Desktop (or your MCP client)
2. The Apex MCP Server tools should now be available
3. You can verify by asking Claude to list available tools or by attempting to use any of the social media tools documented below

---

## Social Media Tools

### User Operations

#### `twitter_get_user`
Get detailed information about a Twitter user.

**Credit Cost:** Free

**Parameters:**
- `id` (optional): Twitter user ID or username

**Returns:**
User object containing profile information, follower counts, verification status, and account metadata.

---

#### `twitter_follow_user`
Follow a Twitter user.

**Credit Cost:** 1 credit

**Parameters:**
- `id` (required): Twitter ID of the user to follow

**Returns:**
Confirmation of follow action.

---

#### `twitter_unfollow_user`
Unfollow a Twitter user.

**Credit Cost:** 1 credit

**Parameters:**
- `id` (required): Twitter ID of the user to unfollow

**Returns:**
Confirmation of unfollow action.

---

#### `twitter_get_followers`
Retrieve a user's followers list.

**Credit Cost:** Free

**Parameters:**
- `id` (required): Twitter ID of the user
- `cursor` (optional): Pagination cursor for next batch of results
- `maxResults` (optional): Maximum number of results (1-100)

**Returns:**
Array of follower user objects with pagination cursor for next page.

---

#### `twitter_get_following`
Retrieve a user's following list.

**Credit Cost:** Free

**Parameters:**
- `id` (required): Twitter ID of the user
- `cursor` (optional): Pagination cursor for next batch of results
- `maxResults` (optional): Maximum number of results (1-100)

**Returns:**
Array of followed user objects with pagination cursor for next page.

---

#### `twitter_search_users`
Search for Twitter users by username.

**Credit Cost:** Free

**Parameters:**
- `userName` (required): Username to search for
- `count` (optional): Number of results (1-20, default: 20)
- `cursor` (optional): Pagination cursor

**Returns:**
Array of matching user objects with pagination cursor.

---

### Tweet Operations

#### `twitter_get_tweet`
Get details of a specific tweet.

**Credit Cost:** Free

**Parameters:**
- `id` (required): Tweet ID

**Returns:**
Complete tweet object including text, media, metrics (likes, retweets, replies), author info, and timestamps.

---

#### `twitter_post_tweet`
Post a new tweet.

**Credit Cost:** 1 credit

**Parameters:**
- `text` (required): Tweet text content

**Returns:**
Created tweet object with ID and confirmation.

---

#### `twitter_post_reply`
Reply to a tweet.

**Credit Cost:** 1 credit

**Parameters:**
- `id` (required): ID of tweet to reply to
- `text` (required): Reply text content

**Returns:**
Created reply tweet object.

---

#### `twitter_like_tweet`
Like a tweet.

**Credit Cost:** 1 credit

**Parameters:**
- `id` (required): Tweet ID to like

**Returns:**
Confirmation of like action.

---

#### `twitter_unlike_tweet`
Remove like from a tweet.

**Credit Cost:** 1 credit

**Parameters:**
- `id` (required): Tweet ID to unlike

**Returns:**
Confirmation of unlike action.

---

#### `twitter_search_tweets`
Search for tweets matching criteria.

**Credit Cost:** Free

**Parameters:**
- `includeWords` (optional): Array of words to include
- `excludeWords` (optional): Array of words to exclude
- `includePhrase` (optional): Exact phrase to search for
- `optionalWords` (optional): Array of optional words
- `hashtags` (optional): Array of hashtags to search
- `fromUsers` (optional): Array of usernames to search from (no @ needed)
- `toUsers` (optional): Array of usernames tweets are addressed to
- `mentions` (optional): Array of mentioned usernames
- `minLikes` (optional): Minimum like count
- `minRetweets` (optional): Minimum retweet count
- `minReplies` (optional): Minimum reply count
- `startDate` (optional): Start date (ISO 8601 format)
- `endDate` (optional): End date (ISO 8601 format)
- `language` (optional): Language code (ISO 639-1)
- `onlyOriginal` (optional): Only original tweets (boolean)
- `onlyReplies` (optional): Only replies (boolean)
- `onlyLinks` (optional): Only tweets with links (boolean)
- `onlyText` (optional): Only text tweets (boolean)
- `top` (optional): Search top tweets (boolean)
- `sinceId` (optional): Return tweets after this ID
- `maxId` (optional): Return tweets before this ID
- `list` (optional): List ID to search within
- `quoted` (optional): ID of quoted tweet
- `count` (optional): Number of results (default: 10)
- `cursor` (optional): Pagination cursor

**Returns:**
Array of matching tweet objects with pagination cursor.

---

#### `twitter_get_user_timeline`
Get a user's tweet timeline.

**Credit Cost:** Free

**Parameters:**
- `id` (required): Twitter user ID
- `cursor` (optional): Pagination cursor
- `count` (optional): Number of results (1-100, first batch always max 100)

**Returns:**
Array of tweet objects from user's timeline with pagination cursor.

---

### List Operations

#### `twitter_get_user_lists`
Get user's Twitter lists.

**Credit Cost:** 1 credit

**Parameters:**
- `cursor` (optional): Pagination cursor
- `maxResults` (optional): Max results per response (1-100)

**Returns:**
Array of list objects with metadata (name, description, member count, privacy).

---

#### `twitter_get_list`
Get specific Twitter list details.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID

**Returns:**
List object with full metadata.

---

#### `twitter_create_list`
Create a new Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `name` (required): List name (1-25 characters)
- `description` (optional): List description (max 100 characters)
- `private` (optional): Make list private (boolean, default: false)

**Returns:**
Created list object with ID.

---

#### `twitter_update_list`
Update an existing Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID to update
- `name` (optional): New list name (1-25 characters)
- `description` (optional): New description (max 100 characters)
- `private` (optional): Privacy setting (boolean)

**Returns:**
Updated list object.

---

#### `twitter_delete_list`
Delete a Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID to delete

**Returns:**
Confirmation of deletion.

---

#### `twitter_get_list_members`
Get members of a Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID
- `cursor` (optional): Pagination cursor
- `maxResults` (optional): Max results (1-100)

**Returns:**
Array of user objects with pagination cursor.

---

#### `twitter_add_list_members`
Add member to a Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID
- `userId` (required): User ID to add

**Returns:**
Confirmation of addition.

---

#### `twitter_remove_list_member`
Remove member from a Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID
- `userId` (required): User ID to remove

**Returns:**
Confirmation of removal.

---

#### `twitter_get_list_tweets`
Get tweets from a Twitter list.

**Credit Cost:** 1 credit

**Parameters:**
- `listId` (required): List ID
- `cursor` (optional): Pagination cursor
- `maxResults` (optional): Max results (1-100)
- `sinceId` (optional): Return posts after this ID
- `untilId` (optional): Return posts before this ID

**Returns:**
Array of tweet objects with pagination cursor.

---

### Direct Message Operations

#### `twitter_get_conversation`
Get DM conversation with a user.

**Credit Cost:** 3 credits

**Parameters:**
- `withId` (required): Twitter user ID of conversation partner
- `cursor` (optional): Pagination cursor
- `maxResults` (optional): Max results (1-100)

**Returns:**
Array of message objects with timestamps and pagination cursor.

---

#### `twitter_send_message`
Send a direct message.

**Credit Cost:** 3 credits

**Parameters:**
- `to` (required): Twitter user ID to send message to
- `text` (required): Message text

**Returns:**
Sent message object with confirmation.

---

## Usage Tips

### Credit Costs

Most MCP tools consume credits from your Apex account balance. Here's a quick reference:

**High-cost operations (3 credits):**
- Getting DM conversations
- Sending direct messages

**Standard operations (1 credit):**
- Following/unfollowing users
- Posting tweets and replies
- Liking/unliking tweets
- Getting user lists
- Getting/creating/updating/deleting lists
- Managing list members (view, add, remove)
- Getting list tweets

**Free operations:**
- Getting user details
- Getting tweet details
- Getting followers/following lists
- Getting user timelines
- Searching tweets and users

### Pagination
Most list operations support pagination using cursor-based pagination:
```json
{
  "cursor": "next_page_token_from_previous_response",
  "maxResults": 50
}
```

### Error Handling
All tools return structured error responses:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {}
  }
}
```

### Rate Limiting
Be mindful of API rate limits for underlying services. The Apex platform manages rate limiting but excessive requests may result in temporary throttling.

### Authentication
The Apex MCP Server requires appropriate credentials configured in the Apex platform. Authentication is handled automatically by the platform.

---

## Common Use Cases

### Social Media Automation
1. **Search for relevant tweets**: Use `twitter_search_tweets` with filters for keywords, hashtags, or users
2. **Analyze user profiles**: Get user details with `twitter_get_user` and their follower/following lists
3. **Engage with content**: Like tweets with `twitter_like_tweet` and post replies with `twitter_post_reply`
4. **Build audiences**: Follow relevant users with `twitter_follow_user`
5. **Organize content**: Create lists with `twitter_create_list` and manage members
6. **Monitor conversations**: Track user timelines with `twitter_get_user_timeline`
7. **Direct messaging**: Send personalized messages with `twitter_send_message`

### Content Strategy
1. **Research trending topics**: Search tweets by hashtags and engagement metrics
2. **Competitive analysis**: Monitor competitor timelines and engagement
3. **Audience building**: Identify and follow users in target demographics
4. **Community management**: Track mentions and respond to DMs
