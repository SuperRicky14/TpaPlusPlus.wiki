### How to migrate modloaders without losing your data / Configs

This page of the wiki is dedicated to showing you how to switch between neoforge, forge, fabric or quilt without having to reconfigure the mod.

# How to migrate your config

1. Copy your "tpaplusplus-config.toml" and "tpaplusplus-messages.toml" file from your old server's config directory.
2. Create a new server with your desired modloaders ( google this if you don't know how )
3. Install TPA++ and it's required dependencies ( you can find this on TPA++ modrinth / curseforge )
4. Paste the config into your new servers config folder
Your TPA++ messages should now be migrated to your new server without needing to change a thing!

### How to migrate your player data ( blocked players, tptoggle, etc )

1. Copy the ".tpaplusplus" directory from your old server's "mods" folder.
2. Paste the ".tpaplusplus" directory into your new servers "mods" folder.
Your TPA++ save data should now be migrated to your new server without needing to change a thing!

# So, how does this work?
This works because TPA++ uses the same system no matter what mod loader you are using. So when you copy the files over, TPA++ will still read them in the same way, which means no changes are required to get it working.


