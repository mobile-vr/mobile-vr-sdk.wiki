Once the development of a R&D feature is done on a branch, the project has to be merged with the main branch and released under a new TAG on Github.

# Checklist
- Clean the code
- Complete the README.md, with the following template:

```
![screenshot](/screenshots/<new_project>_screenshot.jpg)

## Why this baseapp?

## Features

## What does it do?

## Packages and libraries used with version

## Modifications from the original codes hello_ar_java<br>app from ARCore SDK for Android 1.41.0
The logs of differences are here:
Licenses\log_git_diff
```
- Change your app name in /src/main/res/values
- Test the app
- Actualize the sdk in ```/sdk``` if you changed the mobilevr package ```/sdk/mobilevr```, if you created new shaders ```/sdk/shaders```, if you implemented a new cpp library with a JNI ```/sdk/cpp``` or other valuable new ressources.
- Actualize the README.md of the repository by adding "Developped" in front of the new feature in section "Features", or by adding the new prototype / demo in the "What can we make?" section.
- Merge the development branch with the main branch with a message indicating the implemented features.
- Create the release: 
  - increment the minor version number.
  - give the release title the name ```mobile-vr-sdk vX.X.X```
  - Complete the description with the following template:
```
# New features

# New sample apps

# New shaders

# Modifications or new files and folders in ```/sdk```

# New dependency

# <Other relevant section>
```

- Delete the dev branch

Checklist template in markdown for your task:
```
- [ ] Clean the code
- [ ] Complete the README.md, with the template
- [ ] Change your app name in /src/main/res/values
- [ ] Test the app
- [ ] Actualize the sdk in ```/sdk``` if you changed the mobilevr package ```/sdk/mobilevr```, if you created new shaders ```/sdk/shaders```, if you implemented a new cpp library with a JNI ```/sdk/cpp``` or other valuable new ressources.
- [ ] Actualize the README.md of the repository by adding "Developped" in front of the new feature in section "Features", or by adding the new prototype / demo in the "What can we make?" section.
- [ ] Merge the development branch with the main branch with a message indicating the implemented features.
- [ ] Create the release: increment the minor version number ; give the release title the name ```mobile-vr-sdk vX.X.X``` ; complete the description with the template.
- [ ] Delete the dev branch
```