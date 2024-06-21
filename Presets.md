## Format
### Manifest
| Name        | Type             | Description                                                          |
|-------------|------------------|----------------------------------------------------------------------|
| name        | string           | The name of the preset.                                              |
| description | string           | The description of the preset.                                       |
| packTypes   | string[]         | Accepts "bp" and/or "rp". Denotes the packTypes the preset requires. |
| form        | presetQuestion[] | Array of questions to ask the user.                                  |
| createFiles | fileCreator[]    | Array of file creators.                                              |
| expandFiles | fileExpander[]   | Array of file expanders.                                             |
| copyFiles   | fileCopier[]     | Array of file copiers.                                               |

### fileCreator and fileCopier
| Name     | Type   | Description                  |
|----------|--------|------------------------------|
| packType | string | Accepts "bp" or "rp".        |
| path     | string | Path to create the files in. |
| files    | file[] | Array of files.              |

### fileExpander

| Name     | Type   | Description                      |
|----------|--------|----------------------------------|
| type     | string | Accepts "json" and "text".       |
| packType | string | Accepts "bp" or "rp".            |
| path     | string | Path of the file to expand.      |
| file     | string | Path of the file to expand from. |

The file at `file` is essentially pasted into the file at `path.

### file 

| Name | Type   | Description                        |
|------|--------|------------------------------------|
| name | string | Name of the file                   |
| path | string | Path of the file this is based on. |

### presetQuestion

| Name        | Type   | Description                                                |
|-------------|--------|------------------------------------------------------------|
| id          | string | Id of the variable.                                        |
| label       | string | The text that is displayed when asking the user for input. |
| description | string | The question's description.                                |
| type        | string | Currently only supports "text".                            |

## Variables

All instances of a variable's id are replaced with its value in the file paths and file content. For example `{{PROJ_PREFIX}} -> minecraft`

### Built-In Variables

| Name                      | Description                                        |
|---------------------------|----------------------------------------------------|
| {{IDENTIFIER_CAPITALIZE}} | Turns something like "entity_42" into "Entity 42". |
| {{PROJ_PREFIX}}           | The project's prefix.                              |

## Examples

- [`data/presets`](https://github.com/Xterionix/bedrocken/tree/master/data/presets/)