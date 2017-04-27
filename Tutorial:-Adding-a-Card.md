Just like we could edit a card through the GitHub online editor, we can also add cards to the project. If you haven't already, please read the [Editing a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial:-Editing-a-Card) and [How to Build a Card](https://github.com/aliemteam/aliemcards/wiki/How-to-Build-an-ALiEM-Card) tutorials. This tutorial will build on them.

This tutorial will walk through the final process of adding your card and making a pull request to get your changes added to the main repository. There are written instructions and brief video walkthroughs if you'd rather see the steps in action.

**Onward!**

## 1. Forking the Repository

Unlike editing a card, adding a card requires that you work in your own fork of the main project repository. A **fork** is your own copy of the project repository. Any changes you make to your fork do not affect the main repository. But you can make a **pull request** requesting that changes in your fork be incorporated into the main repository. Woo hoo!

### Update Your Fork

If you have edited a card before, you will already have a fork of the repository. :thumbsup: Check out the instructions below to make sure your fork is up to date.

*If you have not edited a card before, skip ahead to the instructions for How to Fork the Repository.*

**Video walkthrough on updating your fork**

<a href="https://youtu.be/84fm97wxwLE">![](https://img.youtube.com/vi/84fm97wxwLE/0.jpg)</a>

First, go to your GitHub Profile page. You can get there by clicking your avatar in the upper right hand corner and selecting "Your profile." Click on the **Repositories** tab to see your repositories. You should see something like this:

![](images/add-card1.png)

Look at that! You have your own **aliemcards** repository. Notice that it says *forked from aliemteam/aliemcards* right underneath it. That means just what it sounds like.

Click on the repository title to go that repository page. 

Now, Let's make sure your fork is up to date. The repository page gives you all kinds of information about your repository. Look for a line above the list of files that tells you if you are up to date or not. My demo account is out of date!

![](images/add-card2.png)

Notice that it says **this branch is 5 commits behind master**. That means just what it says. If you recently forked your repository you might be up to date. In which case you are done and can move on to step two. Otherwise, let's continue on.

Click the `Pull Request` button to initiate a pull request to get your fork up to date.

You will see a screen like this:

![](images/add-card3.png)

It says *there isn't anything to compare* because it is trying to create a pull request of changes *from* your repository *to* the main repository. Notice that the `base fork` is **aliemteam/aliemcards** and the `head fork` is your fork. 

We need to reverse those!

Use the little drop down menus to set the `base fork` to your repository, eg **ilovefoamed/aliemcards**, select the appropriate branch, most likely **master**. Then set the `head fork` to **aliemteam/aliemcards**, master branch. You may have to click the `compare across forks` link to see the **aliemteam/aliemcards** show up as an option for the HEAD fork.

Now you should see a button allowing you to make a **pull request**.

![](images/add-card4.png)

The rest of the process is just like the pull request we made in the [Editing a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial:-Editing-a-Card) tutorial.

:tada: That's it! Your fork is now up to date with the main repository. Nice work.

### Create a New Fork

**Video Walkthrough on creating a fork**

<a href="https://youtu.be/bEQgU5fk0Js">![](https://img.youtube.com/vi/bEQgU5fk0Js/0.jpg)</a>

First, login to [GitHub](https://www.github.com). Then go the the [ALiEMCards repository](https://github.com/aliemteam/aliemcards).

In the upper right hand corner, there is a `fork` button/badge.

![](images/add-card5.png)

Click that button and GitHub will make a fork of the ALiEMCards repository in your account! After the :fork_and_knife: fork animation goes away, you will be taken directly to your fork of the ALiEMCards repository. You can be sure by taking a look at the repository title:

![](images/add-card6.png)

Notice that the repo name begins with my user name. And below that, GitHub informs us that this repo was forked from the `aliemteam/aliemcards` repo. 

Nice. Now we all have an up to date fork of the **aliemteam/aliemcards** repo.

## 2. Adding your Card Folder

Forking the repository was the hardest step. To this whole process. So let's get along with the easy stuff!

**Video Walkthrough on adding a card and make a pull request**

<a href="https://youtu.be/sqi63uTA-ac">![](https://img.youtube.com/vi/sqi63uTA-ac/0.jpg)</a>

Click on the `cards` folder in your newly forked or updated repository. In the upper right hand corder there is an `upload files` button. Click that. Now adding your new card folder to the repository is as simple as drag-and-drop.

![](images/add-card8.png)

Drag your new card folder to the designated area in the middle. *I have had trouble with the Safari browser on Mac not working for this function. Chrome works fine.*

![](images/add-card9.png)

Now we are just building a new commit, just like when we editted a card. Write a meaningful commit message. You also have the option to commit to your master branch or a new branch. That is up to you, but generally, commiting to your master branch will be fine. Then click the `Commit Changes` button. 

You will be taken back to the main repo page.

Notice the new meassage:

![](images/add-card10.png)

It shows the commit messge from your last commit. It also states `this branch is one commit ahead of alieamteam:master`. GitHub knows you've made a commit to your fork that puts you ahead of the repo you forked from. Very smart!

Let's incorporate the changes in our fork to the `aliemteam/aliemcards` repo.

## 3. Create a Pull Request

Click the `Pull Request` Tab. Now click the green `New pull request` button.

:octocat: GitHub, again, has a good idea of what we want to do. Let's look at the default pull request it creates:

![](images/add-card11.png)

The default pull request uses the `aliemteam/aliemcards` repo as the base fork, and your repo as the head fork. This screen shows the commits from your repo that will make up the pull request. We only have one commit, the card folder we added, but you could make a series of changes and use the same workflow. This screen also shows you the differences between your fork and the main fork. Very easy to compare changes. Nice. Thank you, :octocat: GitHub.

This screen looks good. It shows the new folder and card.md file that we added. 

Simply click the green `Create pull request` button and you will again create a pull request, just like editing a card in the previous tutorial. However, instead of making a new branch on the main repo and requesting that branch be merged with the main repo, this time, we've made your own fork and the changes are being pulled from your fork!

This is cool.

You can continue to make changes and edits to your own fork of the main repo and use pull requests to get those changes pulled into the main repo.

Look at that. You came to add to this fabulous FOAMED resource and now you're a :octocat: GitHub wizard. :tada:

Well done.









