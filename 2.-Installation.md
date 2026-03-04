ArcLib is lightweight and easy to install - requiring only a few things to insert into your build.gradle file.

For now project don't have own hosting, so use CurseMaven or Modrinth Slug

For CurseForge: 
```gradle
repositories {
    maven {
        name = 'CurseMaven'
        url "https://beta.cursemaven.com"
    }
}

dependencies {
    // Example: minecraft: 26.1, arclib: 1.0.1
    // Visit https://curseforge.com/minecraft/mod/arcib/versions to get the latest version
    implementation "curse.maven:arclib:${minecraft_version}:${arclib_version}"
}
```

For Modrinth:
```gradle
repositories {
   maven { 
       url = "https://api.modrinth.com/maven" 
   }
}


dependencies {
  // Example: minecraft: 26.1, arclib: 1.0.1
  // Visit https://modrinth.com/mod/arcib/versions to get the latest version
  implementation "maven.modrinth:arclib:${minecraft_version}:${arclib_version}"
}
```

Then refresh gradle and you should be good to go!