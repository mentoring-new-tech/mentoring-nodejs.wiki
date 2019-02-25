In order to start to contribute with our project, you must set it in your local machine.

### Getting started

1 ) Go to our repos [home page](https://github.com/mentoring-new-tech/mentoring-nodejs) and clone it, using the SSH or HTTPS - if you want to use a ssh key, click [here](https://help.github.com/en/articles/connecting-to-github-with-ssh) for more information. 

2 ) In the folder where you want to develop this project in your local environment clone it:

```
git clone git@github.com:mentoring-new-tech/mentoring-nodejs.git
Cloning into 'mentoring-nodejs'...
Enter passphrase for key '/Users/gportog@br.ibm.com/.ssh/id_rsa':
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (5/5), 5.11 KiB | 1.70 MiB/s, done.
```
*In this example I'm using the SSH way.*

3 ) To check if your `remote` is configured properly, go to your project's folder and run:

```
git remote -v
origin  git@github.com:mentoring-new-tech/mentoring-nodejs.git (fetch)
origin  git@github.com:mentoring-new-tech/mentoring-nodejs.git (push)
```

4 ) The next step is optional. I generally change the name `origin` to `official` but it is up to you. In order to change your remote name run in your project's root folder:

```
git remote rename origin official
git remote -v
official        git@github.com:mentoring-new-tech/mentoring-nodejs.git (fetch)
official        git@github.com:mentoring-new-tech/mentoring-nodejs.git (push) 
```

5 ) In order to push your local branches to your Remote's fork, you must configure it too. It's almost the same thing that we did in the previous steps. Go to your Remote's fork and clone it.

6 ) In your project's root folder run:

```
git remote add gportog_fork git@github.com:gportog/mentoring-nodejs.git
git remote -v
gportog_fork    git@github.com:gportog/mentoring-nodejs.git (fetch)
gportog_fork    git@github.com:gportog/mentoring-nodejs.git (push)
official        git@github.com:mentoring-new-tech/mentoring-nodejs.git (fetch)
official        git@github.com:mentoring-new-tech/mentoring-nodejs.git (push)
```
*To add a new fork - for testing purposes - you just need to repeat the same step.*

Now that we're all set! Have a good coding!!