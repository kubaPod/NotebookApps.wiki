## Details and Options

`AppNotebook` can take any `Notebook's` option plus:

- `"BuildRoot" :> Directory[]` specifies path which will be set as `Directory[]` during build process 
- `"InitializationEncoding" -> True` makes the source code more compact and not easily readable 
- `"InitializationText" -> "Initialization..."` what message to show to the user during app initialization
- `Initialization :> {}` app initialization procedure 

## Example

```Mathematica
AppNotebook[
    "BuildRoot"    -> NotebookDirectory[]  
  , Initialization :> (
        GetInjected["MyFirstAppSource.wl"]
      ; Symbol["AppInitialization"][]
    )
  , WindowSize -> {700, 500}
];
```
