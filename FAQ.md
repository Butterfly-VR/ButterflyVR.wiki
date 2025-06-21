> [!IMPORTANT] 
> FAQ currently in progress. If you have a question not answered here, consider asking in [discussions](https://github.com/Butterfly-VR/ButterflyVR/discussions/categories/q-a) or the [discord](https://discord.gg/vHdewgkj3e). If you see a commonly asked question in either of those places consider adding it here.

table of content:

[How do I join a server?](#how-do-i-join-a-server)

[How do I host a server?](#how-do-i-host-a-server)

[How do I port forward a server?](#how-do-i-port-forward-a-server)

[How do i add avatars / user generated content?](#how-do-i-add-avatars--user-generated-content)

[Why do I see 'missing avatar' when joining a server?](#why-do-i-see-missing-avatar-when-joining-a-server)

[How do I enable scripts for avatars? / I get a warning in the console when trying to load a custom avatar](#how-do-i-enable-scripts-for-avatars--i-get-a-warning-in-the-console-when-trying-to-load-a-custom-avatar)

## How do I join a server?

To join a server you need a 'connect token'. This is a feature provided by [netcode](https://github.com/benny-n/netcode), that encodes all the information a client needs to join a server into a single token. Once you have your connect token, just start your client and paste it in to connect

## How do I host a server?

1. Download a copy of the dedicated server or desktop client for your OS

2. (if you intend to host a public server) Ensure you have forwarded the port you intend to use. [Instructions](#how-do-i-port-forward-a-server)

3. Start the server from a terminal with the following arguments and replace the values after = (--server can be omitted for dedicated servers):
```bash 
path/to/ButterflyVR --server bind_ip=127.0.0.1 bind_port=21442 token_count=1
```

4. To join the server use one of the connect tokens printed in the console.

## How do I port forward a server?

The exact method for port forwarding are specific to your router but the general process is this:

* Get your server/device's private IP
* Navigate to your router's admin page
* Find an option for port forwarding
* Create a new rule forwarding UDP traffic from the server port to your private IP

If you need more specific instructions there are plenty of tutorials online for specific vendors

## How do i add avatars / user generated content?
See [adding user generated content](https://github.com/Butterfly-VR/ButterflyVR/wiki/Adding-And-Creating-User-Created-Content#adding-user-generated-content).

## Why do I see 'missing avatar' when joining a server?

There are two possible causes for this:
1. You do not have the avatar a player uses installed, try downloading the avatar and following the instructions in [adding user generated content](https://github.com/Butterfly-VR/ButterflyVR/wiki/Adding-And-Creating-User-Created-Content#adding-user-generated-content).

2. That avatar attempts to load scripts (see [How do I enable scripts for avatars?](#how-do-i-enable-scripts-for-avatars)). Note that enabling scripts is very dangerous if you do not trust the creator of the avatar.

## How do I enable scripts for avatars? / I get a warning in the console when trying to load a custom avatar

> [!CAUTION] 
> Enabling scripts on avatar effectively allows remote code execution! There is no limits on what someone can do in a GDScript attached to an avatar. DO NOT ENABLE SCRIPTS UNLESS YOU PERSONALLY TRUST THE CREATOR OF THE AVATAR! once official scripting support is implemented this workaround will be disabled

If you are ABSOLUTELY SURE you want to enable scripts, pass the command line argument "--unsafe-load". You do this at your own risk.