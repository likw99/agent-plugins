# Hook & Cliff

<img src="./assets/logo.png" width="64" alt="Hook & Cliff">

Plan an AI short drama before spending video credits. Compare recent story patterns, estimate what an episode will cost and keep character details consistent across writing sessions.

[Connector guide](https://www.hookandcliff.com/connector) · [Privacy](https://www.hookandcliff.com/privacy) · [Terms](https://www.hookandcliff.com/terms)

## Connect

In Grok Build, load this plugin directory from the [agent-plugins repository](https://github.com/likw99/agent-plugins). The marketplace entry points to `plugins/hook-and-cliff`. The plugin loads its remote server from `mcp.json`.

In [Grok Connect Apps](https://grok.com/connectors), you can also select **Add a custom connector**, name it **Hook & Cliff** and paste this public Streamable HTTP URL.

```text
https://www.hookandcliff.com/api/app/mcp
```

Sign in to your own Hook & Cliff account and authorize the connection. No video provider credentials are needed. Never paste access tokens into chat. If the client cannot complete sign-in, contact support@hookandcliff.com with the client name and error message, omitting secrets.

## Try it

- “Use Hook & Cliff to check a story about a hotel cleaner who secretly owns the hotel. Which patterns are gaining share of uploads?”
- “Estimate a 90-second episode on Seedance 2.5 at 720p with 10-second shots and three takes per shot. Show the rate date.” Expect nine shots and 27 generations.
- “Create a private series called Night Shift Heir. Save that the manager found the deed in episode one.” In a new chat, ask “Open Night Shift Heir. Who found the deed?”

## Tools and permissions

| Tool | Effect |
| --- | --- |
| find_lanes | Read recent publishing patterns. Upload counts do not predict views. |
| check_premise | Compare a logline with observed patterns. |
| season_formulas | Retrieve season structures and cliffhangers. |
| estimate_cost | Compare dated vendor estimates without rendering video or spending credits. |
| list_series | List your own saved projects. |
| get_series | Retrieve a project's story bible, notes and version. |
| start_series | Create a private project. Repeating the request can create duplicates. |
| save_continuity | Replace an episode's notes with a version check. Review the existing notes before saving. |

Tool arguments go to Hook & Cliff. Account limits apply. Disconnect in your client to stop using the integration. Disconnecting leaves saved work in your account.

The MIT license covers the plugin configuration and documentation. The hosted service, data and brand assets are excluded.
