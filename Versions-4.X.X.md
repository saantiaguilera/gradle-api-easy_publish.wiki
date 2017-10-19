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

* It has `apply plugin: 'java|groovy|something_that_applies_JavaPlugin_inside'` -> JAR module
* It has `apply plugin: 'com.android.library` -> AAR module
* It has something else -> Non publishable module

You have global configurations and module specific ones. You can define both, but always a module specific will take preference over the global ones.

#### Defining group/artifactId/version

You should define the group/version/name for each module on the project properties. Of course, you can take advantage of the gradle DSL and if they are all the same, do it once.

_Note that the name is optional, as it will be by default the module directory name_

For example, if they all have the same group and version, and we wish to use as artifactId our module directory name (default):
```
// In the root build.gradle
allprojects {
  group = 'com.my.projects.group'
  version = "1.0.0" 
}
```

If we want a each module to have its own, we simply do it for each of them:
```
// In one of the modules build.gradle
group = 'com.my.module.group'
version = "1.0.0"
name = "artifactId"
```

#### Bintray Global Configurations

You can define a global configuration in the root `build.gradle` like:
```gradle
publishGlobalConfigurations {
    bintrayRepository = 'maven'               // defaults to "maven"if not found

    githubUrl = "http://github.com/user/repo" // Github url

    bintrayApiKey = System.getenv('apikey')   // Api key of bintray
    bintrayUser = System.getenv('user')       // User of bintray

    licenseUrl = 'sourceforge_url'            // License url to find it
    licenseName = 'sourceforge_name'          // License full name

    // And more. Please see PublishGlobalConfigurations.groovy class to see all the available properties
}
```

#### Bintray Local configuration

For every module in their `build.gradle` you can provide a `publishConfigurations`. The extension should look like this:

```gradle
publishConfigurations {
    bintrayRepository = 'maven'

    githubUrl = "https://github.com/saantiaguilera/android-api-SecureKeys"

    bintrayUser = System.getenv('BINTRAY_USER')
    bintrayApiKey = System.getenv('BINTRAY_APIKEY')

    licenseUrl = "http://www.opensource.org/licenses/MIT"
    licenseName = "The MIT License"

    // And more. Please see PublishConfigurations.groovy class to see all the available properties
}
```

If a module has declared X values, they will be used instead of the globals! You can play with both of them, using some in the global configurations and others more specific in each module.

### Run!

We have the following tasks available for us:
- publishModule -> Will run publishModule on all submodules
- \<module>:publishModule -> Will publish the release variant of the module to bintray
- \<module>:publishModule\<Flavor>\<BuildType> -> Will publish the \<flavor> \<buildtype> variant of the module to bintray

eg: `./gradlew module_a:publishModuleFreeDebug module_b:publishModulePaidRelease module_c:publishModule` 

### Notes

- Even this plugin publishes with itself! Dog-fooding at its finest
- If a local dependency is found in another module (`compile project(':other_module')'`) it will be resolved as `groupId:moduleName:version`

### Contributing

Please feel free to fork and do me a PR or file me issues!