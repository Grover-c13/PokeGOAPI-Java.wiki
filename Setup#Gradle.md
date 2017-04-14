## Setting up with Gradle  

### Import from Maven  
The PokeGOAPI-Java API is hosted on the `jcenter()` maven repository. To import you will first need to add that to your repositories.
```gradle
repositories {
    jcenter()
}
```
Next, you will need to add the library to your `dependencies` block.
```gradle
dependencies {
    compile 'com.pokegoapi:PokeGOAPI-library:x.x.x'
}
```
`x.x.x` refers to the current version, when adding this to your buildscript you should replace this with the latest version of the API.
[![Download](https://api.bintray.com/packages/grover-c13/maven/PokeGOAPI/images/download.svg) ](https://bintray.com/grover-c13/maven/PokeGOAPI/_latestVersion)

❗️ The API on maven may not be up to date with the latest Pokemon GO version, to ensure you have the latest version of this library, you should build from source and add the built JAR as explained below.

### Import from local jar  
There are multiple ways you can import a jar into your Gradle project, and the ones listed here are not the only ways you can use to import a local jar.

You can import from the file path:
```gradle
dependencies {
    compile files('relative/path/to/file.jar')
}
```

You can add a 'libs' directory as a repository:
```gradle
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile name: 'PokeGOAPI-library-all-x.x.x.jar'
}
```
Once again, `x.x.x` can be replaced by the version of your built jar.
For this to work, your built jar file would need to be in `project_root/libs/`