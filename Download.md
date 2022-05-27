## The library consists of the following main modules:

- `admiral-resources` - icons and fonts
- `admiral-themes` - theming mechanism based on `Android View` / `XML`
- `admiral-themes-compose` - theming mechanism for `Compose`
- `admiral-uikit` - UI components based on `Android View` / `XML`
- `admiral-uikit-compose` - UI components for `Compose`
- `admiral-uikit-common` - classes and extension methods common to `admiral-uikit` and `admiral-uikit-compose` modules

## There are two ways to add the library:
1) By including the dependency on the `GitHubPackages` repository
2) Locally deploy a repository with artifacts of the desired version

### GitHubPackages
This method is preferred for connecting release versions of the library
<details>
    <summary>Details</summary>

1. Log in to your Github account and generate a token https://github.com/settings/tokens (choose `read:packages` from access)
2. Add the login from Github and the generated token (without quotes) to the `local.properties` file:
```
GITHUB_USERNAME=...
GITHUB_TOKEN=...
```
3. Add repository dependency. For example, this can be done in `settings.gradle` by writing the path to the repository + login and token of the Github user:
```
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()

        repositories {
            maven {
                name = "GitHubPackages"
                url = uri("https://maven.pkg.github.com/admiral-team/admiralui-android")

                credentials {
                    def versionPropsFile = file('local.properties')
                    Properties versionProps = new Properties()
                    
                    if (versionPropsFile.canRead()) {
                        versionProps.load(new FileInputStream(versionPropsFile))
                    }
                    def gitHubUsername = versionProps['GITHUB_USERNAME']
                    def gitHubToken = versionProps['GITHUB_TOKEN']
                    username = gitHubUsername
                    password = gitHubToken
                }
            }
        }
    }
}
```
4. Add required dependencies to `build.gradle`. Release versions can be viewed [here](https://github.com/admiral-team/admiralui-android/releases)
```
dependencies {
    def admiralui_version = "4.1.0"
    implementation "admiralui-android:admiral-uikit:$admiralui_version"
    implementation "admiralui-android:admiral-uikit-compose:$admiralui_version"
 // implementation "admiralui-android:admiral-resources:$admiralui_version"
 // implementation "admiralui-android:admiral-uikit-common:$admiralui_version"
 // implementation "admiralui-android:admiral-themes:$admiralui_version"
 // implementation "admiralui-android:admiral-themes-compose:$admiralui_version"
}

```
</details>

### Connecting with the MavenLocal repository
This method can be used to include develop versions of a library
<details>
    <summary>Details</summary>

1. Download the repository of this project and switch to the `develop` branch
2. Publish artifacts for the local repository. To do this, run the command in the studio terminal
```
./gradlew publishToMavenLocal -PartifactIdSuffix="-develop"
```
3. In the project in which you need to include the library, add a dependency on the local repository `mavenLocal`. `settings.gradle` file:
```
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        mavenLocal()
    }
}
```
4. Add required dependencies. Build dependencies have a `-develop` suffix and the version is always `0.0.0`
```
dependencies {
    def admiralui_develop_version = "0.0.0"
    implementation "admiralui-android:admiral-uikit-develop:$admiralui_develop_version"
    implementation "admiralui-android:admiral-uikit-compose-develop:$admiralui_develop_version"
 // implementation "admiralui-android:admiral-resources-develop:$admiralui_develop_version"
 // implementation "admiralui-android:admiral-uikit-common-develop:$admiralui_develop_version"
 // implementation "admiralui-android:admiral-themes-develop:$admiralui_develop_version"
 // implementation "admiralui-android:admiral-themes-compose-develop:$admiralui_develop_version"
}

```
**NB**: Keep in mind that Gradle caches dependencies and if you rebuild artifacts for devs build, the default will be
cached versions are used. You should run the command `./gradlew build --refresh-dependencies` or delete the folder
with cache for Gradle
</details>
