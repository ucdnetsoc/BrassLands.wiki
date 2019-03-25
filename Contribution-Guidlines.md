Contributions to our BrassLands modules are highly appreciated!


### Step 1: Fork

Click on the **Fork** button on the repository page.

![Fork Repository](http://f.cl.ly/items/1B0e1u3D1M0s393c2z1r/22.10.13_22_39-Bildschirmkopie.jpeg)


### Step 2: Clone the

```shell
git clone git@github.com:YOUR_USERNAME/REPOSITORY_NAME.git
# Clones your fork of the repository into the current directory in terminal on your computer
```

### Step 3: Create a new branch
```shell
git checkout -b branch-name
# Creates a new local branch called branch-name
```

Make sure that the branch name for production releases is `master` and the branch name for development is `develop`, all other settings can probably be left as default.

### Step 4: Make changes and push code

```shell
# add some changes
git add .
git commit -m""
# keep adding changes and committing until the feature is done.
git push origin branch-name
```

### Step 5: Create a pull request on Github

This [article](https://help.github.com/articles/using-pull-requests) describes in a very good way how to create a pull request on the Github platform.

