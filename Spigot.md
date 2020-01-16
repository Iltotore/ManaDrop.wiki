ManaDrop provides Spigot tasks and extension to easily setup a Spigot workspace.

# plugin.yml generation
The Spigot extension provides [plugin.yml (description)](https://www.spigotmc.org/wiki/plugin-yml/) generation feature:
```gradle
spigot {
    desc {
        named 'TestPlugin' //Default: the project name
        version project.version //Default: the project version
        authors 'Il_totore'
        main 'fr.il_totore.entitymetadata.plugin.Main'
    }
}
```

## Attributes

| Name | Description | Type | Default Value | Required |
| ---- | ----------- | ---- | ------------- | -------- |
| apiVersion | The plugin's api version | String, use the used Spigot version or `legacy` if under 1.13 | absent | false |
| authors | Plugin's author(s) | String | absent | false |
| command | Add a command | A new [command](https://github.com/Iltotore/ManaDrop/wiki/Spigot#Commands) as Closure | absent | false |
| depend | Plugin's required dependencies | String list representing plugins' name | absent | false |
| description | The plugin's description | String | absent | false |
| loadbefore | Plugins needing to be loaded after this plugin | String list representing plugins' name | absent | false |
| main | The plugin's main class | String | null | true |
| name (`named`) | The plugin's name | String | The project's name | true |
| permissions | Plugin's permissions | A new [permission](https://github.com/Iltotore/ManaDrop/wiki/Spigot#Permissions) as Clojure | absent | false |
| prefix (`prefixed`) | The plugin's prefix | String | absent (in Spigot the plugin's name is used by default) | false |
| softdepend | Plugin's optional dependencies. Used to load the plugin after them | String list representing plugins' name | absent | false |
| version | The plugin's version | String | The project's version | true |

### Commands
You can register new command using the `command` method requiring a Clojure.

| Name | Description | Type | Default Value | Required |
| ---- | ----------- | ---- | ------------- | -------- |
| aliases | The command's aliases | String list | absent | false |
| description | The command's description | String | absent | false |
| name (`named`) | The command's name | String | null | true |
| permission | The command's required permission | String (`plugin.foo`) | absent | false |
| permissionMessage | The message sent when the player doesn't have permission to execute this commands | String | absent | false |
| usage | The command's usage | String | absent | false |

Here is an example of plugin description with commands:
```gradle
spigot {
    desc {
        named 'TestPlugin' //Default: the project name
        version project.version //Default: the project version
        authors 'Il_totore'
        main 'fr.il_totore.entitymetadata.plugin.Main'

        command {
            named 'test'
            description 'A test command'
            aliases 'tst', 'thisisanalias'
        }
    }
}
```

### Permissions
You can register new permission using the `permission` method requiring a Clojure.

| Name | Description | Type | Default Value | Required |
| ---- | ----------- | ---- | ------------- | -------- |
| child | Add new child | String, child permission's name | absent | false |
| defaultType | The default value of the permission | String, `grant_player`, `deny_player`, `grant_op`, `deny_op`| absent (Spigot default is `op`) | false
| description | The permission's description | String | absent | false |
| name (`named`) | The permission's name | String | null | true |

Here is an example of plugin description with permissions:
```gradle
spigot {
    desc {
        named 'TestPlugin' //Default: the project name
        version project.version //Default: the project version
        authors 'Il_totore'
        main 'fr.il_totore.entitymetadata.plugin.Main'

        permission {
            named 'perm.*'
            description 'All perms'
            defaultType 'grant_op'
            child {
                named 'perm.firstChild'
                inherit true
            }

            child {
                named 'perm.secondChild'
                inherit false
            }
        }

        permission {
            named 'perm.firstChild'
            description 'The first one'
            defaultType 'grant_player'
        }

        permission {
            named 'perm.secondChild'
            description 'Luigi'
            defaultType 'deny_player'
        }
    }
}
```

### Description example
```gradle
spigot {
    desc {
        named 'TestPlugin' //Default: the project name
        version project.version //Default: the project version
        authors 'Il_totore'
        main 'fr.il_totore.entitymetadata.plugin.Main'

        command {
            named 'test'
            description 'A test command'
            aliases 'tst', 'thisisanalias'
        }

        permission {
            named 'perm.*'
            description 'All perms'
            defaultType 'grant_op'
            child {
                named 'perm.firstChild'
                inherit true
            }

            child {
                named 'perm.secondChild'
                inherit false
            }
        }

        permission {
            named 'perm.firstChild'
            description 'The first one'
            defaultType 'grant_player'
        }

        permission {
            named 'perm.secondChild'
            description 'Luigi'
            defaultType 'deny_player'
        }
    }
}
```