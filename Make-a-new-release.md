Once the development of a R&D feature is done on a branch, the project has to be merged with the main branch and release under a new TAG on Github.

# Checklist
- [] Clean the code
- [] Complete the README.md, with the following template:

```
![screenshot](/screenshots/binaural_sound_screenshot.jpg)

## Why this baseapp?

## Features

## What does it do?

## Packages and libraries used with version

## Dependencies
See [Licenses\external_dependencies](Licenses/external_licenses)

## Modifications from the original codes hello_ar_java<br>app from ARCore SDK for Android 1.41.0
The logs of differences are here:
Licenses\log_git_diff
```

- [] Test the app
- [] Actualize the sdk in ```/sdk``` if you changed the mobilevr package ```/sdk/mobilevr```, if you created new shaders ```/sdk/shaders```, if you implemented a new cpp library with a JNI ```/sdk/cpp``` or other valuable new ressources.
- [] Actualize the README.md of the repository by adding "implemented" in front of the new feature in section "Features".
- [] Merge the development branch with the main branch with a message indicating the implemented features.
- [] Create the release and increment the minor version number. Complete the description with the following template:
```
# New features

# New sample apps

# New shaders

# Other relevant section

```