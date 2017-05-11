The ALiEM Cards project, including the cards and their website, are managed using a typical GitHub workflow. If you are familiar with this process, you can fork the repository, commit changes, and submit a pull request as usual.

If that was a meaningless foreign language to you, the following crash course might help. [A list of tutorials](#tutorials) follows.

## Git & GitHub

[Git](https://git-scm.com/) is a [version control system](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control), a way to track changes to a set of files over times. Git is now the most popular tool for version control. 

[GitHub](https://www.github.com) is a different service. It is a web platform that is a version control repository. Distributed teams with lots of contributors can use Git to store their projects on GitHub. It includes various features to help track contributions, issues, and other things teams need.

> Nearly all the features of Git, and GitHub, including directly editing files, are available via the GitHub website. This is a convenient and easy way to contritube.

To contribute to ALiEM Cards you will need a GitHub account. [Please register](https://github.com) if you have not done so already.

## Some Vocabulary

There are some important terms to understand when working with Git. Some terms may seem unclear, but like learning a new game, once you start using them, it will be second nature.

**Commit**. A `commit` is like saving a file. It marks a point in the version of the project that can be returned to. You might change a single file, or multiple files, and then `commit` a snapshot of your project afterward. 

**Branch**. Versions of the project can be split into branches. If a developer wants to try some new feature, he can create a new branch of the code, eg `new-feature`, without affecting the `master` branch. He can add, delete or change files. This branch can have multiple `commits`. Then, when satisfied with his new feature or changes, that branch can be `merged` into the `master` branch.

**Merge**. A `merge` is the term for pulling one branch into another.

**Pull Request**. A `pull request` is a mechanism for notifying a team that you want one of your `branches` pulled into one of the project `branches`. 

## An Example

With that vocabulary in mind, here is an generic example scenario for working with the cards. 

1. I notice an error in a card, eg a medication dose that needs to be changed.
2. I create a new branch: `medication-patch`.
3. I edit the card, fixing the dose error, save the file and create a new `commit`.
4. I make a `pull request` notifying the team that I want my `medication-patch` pulled into the `master` branch of the project.
5. The team can make comments on the changes. Additional changes and commits can be made to the `medication-patch`.
6. Once the changes are approved they can be `merged` into the master branch.

We cover the specifics of how to do this in the [Editing a Card tutorial](https://github.com/aliemteam/aliemcards/wiki/Tutorial:-Editing-a-Card).

If you want to learn more, :octocat: GitHub has [a tutorial on this workflow](https://guides.github.com/introduction/flow/) as well.

# Tutorials

- [Editing an Existing Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial\:-Editing-a-Card)
- [Building a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial\:-Building-a-Card)
- [Adding a Card](https://github.com/aliemteam/aliemcards/wiki/Tutorial\:-Adding-a-Card)
- [Updating Your Pull Request](https://github.com/aliemteam/aliemcards/wiki/Tutorial\:-Updating-Your-Pull-Request)
