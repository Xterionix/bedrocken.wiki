# Snippets

## Format

| Name        | Type        | Description                                                                                              |
|-------------|-------------|----------------------------------------------------------------------------------------------------------|
| name        | string      | The snippet's name.                                                                                      |
| description | string      | The snippet's description.                                                                               |
| packType    | string      | Either "bp" or "rp".                                                                                     |
| fileType    | string      | "json" is the only accepted value. Exists incase more file type support is added in the future ie; lang. |
| folder      | string      | The name of the folder.                                                                                  |
| insertions  | Insertion[] | Array of insertions.                                                                                     |

## Insertion

| Name | Type     | Description         |
|------|----------|---------------------|
| path | string[] | The JSON path.      |
| data | Object   | The JSON to insert. |


## Examples

- [`data/snippets`](https://github.com/Xterionix/bedrocken/tree/master/data/snippets)