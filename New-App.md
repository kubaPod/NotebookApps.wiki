Setting up a new app project is as simple as that:

```Mathematica
Needs @ "NotebookApps`"
SetDirectory @ $TemporaryDirectory

NewNotebookApp["MyFirstApp"]
```

Two files will be created

- **MyFirstApp.nb** will be your project notebook to build app / test etc

- **MyFirstAppSource.wl** will be your main file with gui and other definitions. You can of course use more that that file, bear with me.

### MyFirstApp.nb 

The main part it contains is the command to create a `Notebook` with your app. You can later save it / generate window / deploy cdf, whatever you need.

```Mathematica
AppNotebook[
    "BuildRoot"    -> NotebookDirectory[]  
  , Initialization :> (
        ...
        GetInjected["MyFirstAppSource.wl"] 
          (*parsing of the injected file will take place within notebook's local context*)
        ...
      ; Symbol["AppInitialization"][]
    )
  , WindowSize -> {700, 500}
];
```

The point of `Initialization` option is to set the flow of resources initialization. Any GUI specific configurations should rather be defined in `AppInitialization` procedure which is in `MyFirstAppSource.wl`.

### More complex Initialization

```Mathematica
    Initialization :> (
      SetInjected["$Resource", "*.png", "*", Infinity];       
        (*interpreted as $Resource = <|
           "path1" -> <|"to1" -> <|"fileBaseName1" -> fileContent|>, 
                        "fileBaseName2" -> fileContent2
                      |>
          |> *)

      SetInjected["data", "data/data.m"]  
        (*interpreted as data = fileContent *)
    
      GetInjected["MyPackage`"];
        (*Injects FindFile @ "MyPackage`" and parses it during app initialization*)
        (*Since dependencies are parsed one by one you can expect "MyPackage` 
          to be in $ContextPath/$Packages from now on*)

      GetInjected["MySecondPackage`", "ContextRules" -> Automatic]; (* BETA *)
        (* as above, additionally ContextRules blocks BeginPackage to interpret 
           "MySecondPackage`" as "`MySecondPackage`", effectively pushing 
           package's context down to notebook's context*)

      GetInjected["MyFirstAppSource.wl"] 
        (*Injects FindFile @ "MyPackage`" and parses it during app initialization*)        
        
      ; Symbol["AppInitialization"][]
    )
```

