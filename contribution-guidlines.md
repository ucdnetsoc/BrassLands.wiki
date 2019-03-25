Contributions
=============

Contributions to our BrassLands modules are highly appreciated!


### Step 1: Fork

Click on the **Fork** button on the repository page.

![Fork Repository](http://f.cl.ly/items/1B0e1u3D1M0s393c2z1r/22.10.13_22_39-Bildschirmkopie.jpeg)


### Step 2: Clone the

```shell
git clone git@github.com:YOUR_USERNAME/REPOSITORY_NAME.git
# Clones your fork of the repository into the current directory in terminal on your computer
```

### Step 3: Initialize git-flow
```shell
git flow init
# Initializes git-flow for your repository
```

Make sure that the branch name for production releases is `master` and the branch name for development is `develop`, all other settings can probably be left as default.

### Step 4: Make changes and push code
If you would like to fix issues, please use issue number as feature branch name.

```shell
git flow feature start <feature name>
# add some changes
git add .
git commit -m""
# keep adding changes and committing until the feature is done.
git flow feature finish <feature name>
git push origin develop
```

### Step 5: Create a pull request on Github

This [article](https://help.github.com/articles/using-pull-requests) describes in a very good way how to create a pull request on the Github platform.

Please make sure that you ALWAYS create pull request for the `develop` branch. Pull requests to the `master` branch will be closed.

The only exception are `hotfix` branches which are fixing critical bugs on the existing release.
