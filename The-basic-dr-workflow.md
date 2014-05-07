## The Basics

The input of `dr` is *code*. It takes the **source packages** that are managed in git repositories, builds them, and makes them available downstream to the people who use your repository. You can submit your package into one of 3 suites, **stable**, **testing**, or **unstable**. Each suite can hold a different version of a package. Your users can select a level of stability they need by switching between them, just as they can in Debian. The relationships are illustrated in the following diagram:

![dr illustrated](http://linuxwell.com/assets/images/posts/dr-basic.png)

The important bit here is that you can build your packages directly from your codebase and deploy them with just a single command, and your users will receive the update. `dr` takes care of the whole process automatically. From pulling the changes, preparing the build environment, installing the dependencies, building, signing, and pushing the packages.

The following sections will explain the different tasks you might want to use **dr** for.

## Adding a package to dr

* A source package managed in git
* A prebuilt deb file

## Building a package

* from the default branch
* topic branches

## Pushing it to different suites

* experimental stuff to unstable
* normally to testing
* if you're feeling adventurous, go for stable

## Inspection!

* inspecting the repository
* listing builds
* what version is in which suite

## Daily suite rebuilds

* the update command
* rebuild happends only if necessary

## Releasing the dragon

* releasing all the packages from testing to stable