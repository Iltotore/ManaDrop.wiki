ManaDrop provides multiples tasks to setup decompiled Vanilla 1.15 workspace.

# Setup build.gradle
Firstly you need to setup needed properties in your build.gradle:
```gradle
vanilla {
    client {
        mappingHash 'b52d82f713bfa18764b35f26d8fff5dc3d9476cd'
    }

    server {
        mappingHash 'b52d82f713bfa18764b35f26d8fff5dc3d9476cd'
    }
    enigma { ... } //Note all enigma parameters have defaults values so enigma closure is not required.
}
```

## Attributes
Here is a list of possible attributes for VanillaModules (`server` and `client`)

| Name | Description | Type | Default Value | Required |
| ---- | ----------- | ---- | ------------- | -------- |
| dir | The module directory | File | Project child directory depending to the `module` property | false |
| mappingHash | The mapping hashed id used in the default `mappingUrl` | String | absent | true if `mappingUrl is not changed |
| mappingType | The mapping type | String, `client` or `server` for the default URL | `client` | true if `mappingUrl is not changed |
| mappingUrl | The mapping URL | String | The Mojang official URL | true |
| module | The relative location of the Module. Will be used if `dir` is absent. `:` characters will be replaced by `/` | String | "Default" | false |

You can also configure enigma. Enigma is the deobfuscator/decompiler used to decompile Minecraft sources.

| Name | Description | Type | Default Value | Required |
| ---- | ----------- | ---- | ------------- | -------- |
| jarsDir | Client and Server jars location | File | `projectDir/jarsDir` | true |
| workDir | Working directory | File | `projectDir/enigmaWork` | true |