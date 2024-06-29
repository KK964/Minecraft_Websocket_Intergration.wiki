# Using the Plugin in [Streamer.bot](https://streamer.bot/)

For setting up the Minecraft server, please see the [Getting Started](https://github.com/KK964/Minecraft_Websocket_Intergration/wiki/GettingStarted) page.

## Make sure that you have [Streamer.bot](https://streamer.bot/) installed before following guide!

---

# Video Guide:
[![Video Guide](./images//MCWSThumbnail.png)](https://youtu.be/UHFVpDVwuIw)

<sup>
  <sub>Click me ^</sub>
</sup>


## 1. Connecting to the WebSocket Server

1. Inside Streamer.bot, navigate to the `Servers/Clients` tab.
2. Click the sub-tab `Websocket Clients`.
3. Inside the window, add a new Host, by right-clicking and pressing `Add`.
4. Inside the popup window, set the `Name` to `Minecraft WebSocket Server`.
5. Inside the popup window, set the `Host` to `ws://`{localhost}`:`{8887}. (please replace `{localhost}` with your host, and `{8887}` with your port number)
9. Click `Ok`.
> You will be changing message actions later. Don't worry!

## 2. Setting up Actions

In this guide, you will be setting up the 'basics' of connecting to the WebSocket server, listening to events, and sending commands.
> If this sounds like a lot, don't worry! 99% of this is already done for you!

---

[Actions Download](https://discord.com/channels/834650675224248362/947786720458465320/1015974197811478599) (Requires being in the [streamer.bot](https://streamer.bot/) discord to navigate to the message).

1. Import the actions above.
2. Navigate to the `MC WS Message` action, you should see the following:

![Sub Actions](./images/SubActions.png)

3. If you have a authentication token on the server, you need to change the %authenticationBearerToken% to the token.

![Auth Bearer Token](./images/AuthBearerToken.PNG)

4. Go back to the `Websocket Clients` tab, and edit the `Minecraft WebSocket Server` client. Change the `Message` to the `MC WS Message` action.

![Websocket Client Message](./images/WSMessage.PNG)

5. Connect the websocket client to the server.

## 3. Setting up events

1. Create a new action named `MC WS Event-{event name}`. [Events List](https://github.com/KK964/Minecraft_Websocket_Intergration/wiki/Events)
2. Add any sub-actions you want to the action.

## 4. Sending Commands

You have 2 ways to send commands to the server.

C#:
  
  ```c#
  CPH.WebsocketSend("Command {command}");
  ```

Sub-Actions:

1. Define a variable named `cmd` and set it to the command you want to send.
2. Add a C# Method subaction, and call `MC WS Message Handler`, and set the method to `SendCommand`.


# More Information coming soon!
