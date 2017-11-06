### Get started

Apply in your root `build.gradle`:

```gradle
apply plugin: 'saantiaguilera.bintray.publish'

buildscript {
    // ...
    dependencies {
        classpath "com.saantiaguilera.gradle.publish.helper:core:4.X.X"
        
        // We also need the bintray and maven plugins!
        classpath("com.jfrog.bintray.gradle:gradle-bintray-plugin:1.7.3")
        classpath("com.github.dcendents:android-maven-gradle-plugin:1.5")
    }
}
```

### Configure

This plugin detects automatically a publishable module based on:

* It has `apply plugin: 'java|groovy|X_of_java'` -> JAR module
* It has `apply plugin: 'com.android.library` -> AAR module, supports kotlin!
* It has something else -> Non publishable module

You have global configurations and module specific ones. You can define both, but always a module specific will take preference over the global one.

#### Defining group/artifactId/version

You should define the group/name/version for each module on the project properties. Of course, you can take advantage of the gradle DSL and if they are all the same, do it once.

_The name is optional, it will be by default the module directory name_

For example, if they all have the same group and version, and we wish to use as artifactId our module directory name (the default):
```gradle
// In the root build.gradle
allprojects {
  group = 'com.my.projects.group'
  version = "1.0.0" 
}
```


If we want each module to have its own, we simply set it in their build.gradle:
```gradle
// In one of the modules build.gradle
group = 'com.my.module.group'
name = "artifactId"
version = "1.0.0"
```

#### Bintray Global Configurations

You can define a global configuration in the root `build.gradle` like:
```gradle
publishGlobalConfigurations {
    bintrayRepository = 'maven'

    githubUrl = "http://github.com/user/repo"

    bintrayUser = System.getenv('MY_BINTRAY_USER')
    bintrayApiKey = System.getenv('MY_BINTRAY_API_KEY')

    licenseUrl = 'sourceforge_url'
    licenseName = 'sourceforge_name'

    ..
}
```

You can see all the configurable properties [here](https://github.com/saantiaguilera/gradle-api-easy_publish/blob/master/core/src/main/groovy/com/saantiaguilera/gradle/publish/helper/extension/PublishGlobalConfigurations.groovy)

#### Bintray Local configuration

For every module in their `build.gradle` you can provide a `publishConfigurations`. The extension should look like this:

```gradle
publishConfigurations {
    bintrayRepository = 'maven'

    githubUrl = "https://github.com/saantiaguilera/android-api-SecureKeys"

    bintrayUser = System.getenv('MY_BINTRAY_USER')
    bintrayApiKey = System.getenv('MY_BINTRAY_API_KEY')

    licenseUrl = "http://www.opensource.org/licenses/MIT"
    licenseName = "The MIT License"

    ..
}
```
You can see all the configurable properties [here](https://github.com/saantiaguilera/gradle-api-easy_publish/blob/master/core/src/main/groovy/com/saantiaguilera/gradle/publish/helper/extension/PublishConfigurations.groovy)

If a module defines values in its `publishConfigurations`, those values will override the ones setted in the `globalPublishConfigurations`.

### Run!

We have the following tasks available for us:
- publishModule -> Will run `publishModule` on all submodules (submodule:publishModule)
- \<module>:publishModule -> Will publish the release variant of the module to bintray
- \<module>:publishModule\<Flavor>\<BuildType> -> Will publish the \<flavor> \<buildtype> variant of the module to bintray

eg: `./gradlew module_a:publishModuleFreeDebug module_b:publishModulePaidRelease module_c:publishModule` 

### Notes

- Even this plugin publishes with itself! Dog-fooding at its finest 😝 
- If a local dependency is found in a module (`compile project(':other_module')'`) it will be resolved as how that module would be released (its `groupId:artifactId:version`)

### Contributing

Please feel free to fork and do me a PR or file me issues!