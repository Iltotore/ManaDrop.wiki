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
| commands | Plugin's commands | A list of [commands](https://github.com/Iltotore/ManaDrop/wiki/Spigot#Commands) | absent | false |
| depend | Plugin's required dependencies | String list representing plugins' name | absent | false |
| description | The plugin's description | String | absent | false |
| loadbefore | Plugins needing to be loaded after this plugin | String list representing plugins' name | absent | false |
| main | The plugin's main class | String | null | true |
| name (`named`) | The plugin's name | String | The project's name | true |
| permissions | Plugin's permissions | A list of [permissions](https://github.com/Iltotore/ManaDrop/wiki/Spigot#Permissions
| prefix (`prefixed`) | The plugin's prefix | String | absent (in Spigot the plugin's name is used by default) | false |
| softdepend | Plugin's optional dependencies. Used to load the plugin after them | String list representing plugins' name | absent | false |
| version | The plugin's version | String | The project's version | true |

### Commands
| Name | Description | Type | Default Value | Required |
| ---- | ----------- | ---- | ------------- | -------- |
| aliases | The command's aliases | String list | absent | false |
| description | The command's description | String | absent | false |
| name (`named`) | The command's name | String | null | true |
| permission | The command's required permission | String (`plugin.foo`) | absent | false |
| permissionMessage | The message sent when the player doesn't have permission to execute this commands | String | absent | false |
| usage | The command's usage | String | absent | false |