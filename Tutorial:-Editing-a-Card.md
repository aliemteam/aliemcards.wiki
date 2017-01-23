:octocat: GitHub's online editor can manage *branching* a card, *committing* a change , and creating a *pull request* to get those changes added to the main repository. This is the easiest, and most user-friendly, method of editing cards. :bowtie:

Detailing a full git workflow using a desktop client or command line tool is beyond the scope of this tutorial.

## 1. Navigate to the file you want to change.
The file lists you see on the [GitHub ALiEM Cards repository page](https://github.com/aliemteam/aliemcards) are all hyperlinks you can use to traverse the files within the project. 

Click on the `cards` folder. You can scroll through the list of cards. We are going to be editing the `diabetic-ulcer` card. Find that folder and click on it.

![](images/image-1.png)

Within the `diabetic-ulcer` folder you can see the files that make up the card. The card content is in the `card.md` file. Surprising, right? Click on that file.

![](images/image-2.png)

## 2. Begin editing the file you want to change

This is a markdown file, which is a file type that GitHub can display, so you will see a properly formatted version of the card displayed.

In the upper right hand corner you will notice some tools. Right now we want to focus on the `Edit` tool, the little pencil in the right upper corner.

Hovering over that icon gives you a tool tip:

![](images/image-3.png)

### :zap: What the fork?

This includes a new piece of vocabulary: `fork.` Think of the Git repository as a road of one commit after another. A `fork` is breaking the project off into something new, a fork in the road if you will.

It provides this tip because you are not an owner or administrator of the ALiEM Cards repository. So rather than commiting your changes to the main repository, it will create *your own copy* of the repository in your GitHub account. You are free to edit this forked version at will. Any changes you make will be applied to your copy only and will not affect the primary ALiEM Cards repository!

You will need a `pull request` to get your changes incorporated into the primary ALiEM Cards repository. Which is what we are learning to do! :bowtie:

## 3. Actually edit the file you want to change

So click that `Edit` button and make your new fork. Notice at the top that GitHub is letting you know, this is your own fork. 

![](images/image-4.png)

You are now in a simple text-editor. This should look familiar to anyone who has used the internet. If you have not used the internet, this tutorial is not for you. :wink: 

Scroll through. There is the content of the card. You can edit it as you please. You can even click the `Preview changes` link at the top and see your markdown beautifully rendered.

For this demonstration, let's edit the first line:

```
# Diabetic Leg Ulcer and Osteomyelitis

-   Most common cause of nontraumatic amputations = diabetic foot problems

**Osteomyelitis:**
```

That `=` is not totally consistent with the other cards. Let's edit it. Change it to something like this:

```
# Diabetic Leg Ulcer and Osteomyelitis

-   **Diabetic foot problems** are the most common cause of nontraumatic amputations

**Osteomyelitis:**
```

That bold bit of text is probably unnecessary. But we're just learning. It's alright. Click on the `Preview changes` tab and see that the markdown is rendering properly.

:tada: You edited your first ALiEM Card! But it's just in your fork, no one else knows. :disappointed:


Don't get discouraged yet! You're almost there. Scroll down to the bottom of the editor. There is a little form to `Propose file change`. Fill that out, something like this:

![](images/image-5.png)

Clicking the big green button will create a `commit` or save point, of the changes you made and then help you create a `pull request` to get those changes added to the main repository. Let's do that.

## 4. Create a pull request

Hang on, some git vocabulary is coming up next.

Along the top of the screen GitHub is providing information about the branches involved in the `pull request`.

![](images/image-6.png)

You can see the `base fork` listed. That is the repository you are trying to merge your changes to. It lists the repository name first, in this case `aliemteam/aliemcards` followed by that repository's branch that you are trying to merge to, in this case `master`. You will almost always be submitting changes to the `master` branch.

On the right, you see the `head fork` listed. This is the commit you want to merge in to the `base fork`. Notice that the head fork in this case is coming from ilovefoamed's aliemcards repository. That's the new repo that was made when ilovefoamed clicked `Edit the file in your fork of this project`. That new fork was made. 

Look at the branch name that follows, in this case `patch-3`. That is the commit, or save point, that GitHub automatically created when we clicked that big green button one step back.

OK. That's the trickiest bit to understand.

Underneath that line it gives a big green check mark saying :white_check_mark: `Able to merge`. This means there are no conflicts. Generally there will not be when simply changing the text of a card.

The big green `Create pull request` button does just that. But don't click it yet!

You can also see below there that GitHub is showing the changes that were made.

![](images/image-7.png)

The red highlight marks deletions in the file, the green highlight marks additions. So this little tool is showing us the old line 19 that was deleted, and the new line 19 that was added.

OK. Those are the basics of this screen. Let's click that big green button now. We get one more chance to add some text explaining our changes. GitHub also wants to make sure we've read the contribution guidelines before pestering the team with changes that don't conform.

Click the green `Create pull request` button. Again.

## 5. Collaborate via the pull request

### Pull Request Basics

A pull request, is a notification to the administrators of the project that you have made changes you want incorporated into the main repo. On GitHub it does a few other great things. 

Mainly, it creates a new thread in the [`Pull requests` tab](https://github.com/aliemteam/aliemcards/pulls) for the main project. Within that thread, team members can see the proposed changes. They can comment on those changes. Additional commits can be added to those changes. And then those changes can be merge, or pulled, in to the main repo.

### Our Pull Request

Now we have a pull request going and you can see some of those collaborative features.

![](images/image-8.png)

In the `Conversation` tab the team can, um, have a conversation about the proposed changes.

In the `Files changed` tab, the team can, well, see the files that were changed. 

Along the right side are some project management tools.

You can select a reviewer from the ALiEM Cards team to approve your changes. Or you can assign changes to another team member. You will generally list yourself here, as this is a change you are proposing. But a team leader could assign additional changes/tasks to another team member.

:balloon: :tada: :confetti_ball: You did it! You edited a file and made a pull request to get that edit incorporated into the master repo. Well done.

## Conclusion

These are just the basics of a GitHub workflow. But hopefully it demystifies the process and introduces some of the powerful team-based collaboration that it enables.

In addition to making things open and easy for the team to collaborate, this workflow also makes the peer-review process transparent as well. A big improvement over traditional publication methods.






