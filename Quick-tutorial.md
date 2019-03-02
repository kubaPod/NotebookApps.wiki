# New app

Setting up a new app project is as simple as that:

```Mathematica
Needs @ "NotebookApps`"
SetDirectory @ $TemporaryDirectory

NewNotebookApp["MyFirstApp"]
```

Two files will be created

**MyFirstApp.nb** will be your project notebook to build app / test etc

**MyFirstAppSource.wl** will be your main file with gui and other definitions. You can of course use more that that file, bear with me.

### MyFirstApp.nb > AppNotebook[...]

The main part it contains is the command to create a `Notebook` with your app. You can later save it / generate window / deploy cdf, whatever you need.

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

`AppNotebook` can take any `Notebook's` option plus:

- `"BuildRoot" :> Directory[]` specifies path which will be set as `Directory[]` during build process 
- `"InitializationEncoding" -> True` makes the source code more compact and not easily readable 
- `"InitializationText" -> "Initialization..."` what message to show to the user during app initialization
- `Initialization :> {}` app initialization procedure 

