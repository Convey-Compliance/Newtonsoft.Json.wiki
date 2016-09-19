To include this package in a project, edit the project file and add the following in the ```<ItemGroup>``` where all source files are included:

```xml
<Compile Include="..\__submodules\Newtonsoft.Json\Src\Newtonsoft.Json\**\*.cs" Exclude="..\__submodules\Newtonsoft.Json\Src\Newtonsoft.Json\Properties\*.cs">
  <Link>Refs\Newtonsoft.Json\%(RecursiveDir)%(FileName)</Link>
</Compile>
```

Make sure to disable these warnings:

3014;3001;3003;3021