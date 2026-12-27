# womp

To add `womp` to a robot project:
1. In the `build.gradle` file, add this `repositories` section *after* the plugins section:
```groovy
repositories {
    maven { url "https://frc10101.github.io/womp/" }
}
```
2. In the `dependencies` section, add this `implementation` line:
```groovy
    implementation 'org.frc10101:womp:TAG'
```
Where `TAG` is the version of the library to include in your project.

Make sure the vendor dependency versions in your project match those in the version you're trying to use. For this version of the library, those are:
- WPILib 2027.1-1.0-beta
- REVLib 2027.0.0-beta-1
