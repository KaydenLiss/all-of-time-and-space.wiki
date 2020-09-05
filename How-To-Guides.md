## How to install Hugo

You can install Hugo using your package manager (e.g. Pacman, Brew, Chocolatey).

If you don't use a package manager, the quickest way to get started is to download the latest release on https://github.com/gohugoio/hugo/releases and put the hugo.exe in the root folder of the project.

The downside to this is that this needs to be done for every Hugo project you have on your computer. If you are working with multiple Hugo projects, it would be better to install Hugo globally.

## How to work with the command line

Open your command line tool, e.g. cmd ("Eingabeaufforderung") on Windows, iTerm on Mac, Konsole on Linux.

* To see the files and directories in your current location, use `ls` (Unix) or `dir` (Windows).
* To change directories, use `cd` (e.g. `cd Documents`). This is the equivalent of going inside the Documents folder in your file-manager.
* To change multiple directories, you can either use `cd` several times (e.g. `cd Documents` -> `cd Git` -> `cd all-of-time-and-space`), or you can do it in one command (e.g. `cd Documents/Git/all-of-time-and-space`).
* To change directories more quickly (and to avoid typos), you can enter just the beginning of the directory name and then press tab. Your tool should then automatically complete the name for you. Depending on your command line tool, you may need to enter several letters to avoid ambiguity (e.g. `cd Doc` and then press tab, because `cd Do` could be either Documents or Downloads).
* To change to the directory above the one you are in, use `cd ..`.

## How to work with Git

Git is a version control system. We use it to maintain our code base because the history makes it possible to access previous versions of the project. It also makes it relatively easy for several people to work on the same project, because it can help resolve conflicts if several people change the same file - and you can do a lot of work offline!

In the case of `All of Time and Space`, the Git project (also called repository) is hosted on Github, but each team member also has a copy (or clone) of the repository on their computer.

When we make changes to the project, we usually change the files on our computer. Then we save (commit) our changes in our local repository and upload (push) these changes to the remote repository (Github).

Each commit contains information:
* Which files were changed?
* Who changed them and when?
* Why were they changed?

Github also takes care of updating the website for us: The content of the `docs` folder on the `master` branch is deployed via Github Pages.

Here are some common commands for the Git command line interface:

* `git clone <url>` -> create a local copy of a remote repository
* `git status` -> see which files have changed (red = unstaged, green = staged for commit)
* `git add <file/folder>` -> stage a certain file or folder for commit. To stage all files, use `git add *`.
* `git reset` -> unstage all files (this is a soft reset; to revert all changes, use `git reset --hard`)
* `git commit -m <commit message>` -> save all your changes into a single commit (and write a meaningful commit message!)
* `git pull` -> update your local repository by pulling commits from Github
* `git push` -> update the remote repository by pushing commits to Github

There are also graphical user interfaces for Git (e.g. GitKraken, Sourcetree). You may find it easier to work with one of these than with the command line interface.

### Branching

One important aspect of Git is branching. If you are the only person working on a project, you can skip this, as you should be able to push straight to `master` without conflicts. However, if multiple people are using the repository, I would definitely recommend looking into this.

#### What are branches?

// To-Do

#### How to switch between branches

* Change to an existing branch: `git checkout <branch-name>`
* Change to a new branch: `git checkout -b <branch-name>`
* List all branches: `git branch` (Your current branch will be displayed with a star beside it)
* Delete a branch locally: `git branch -D <branch-name>`

Once you have created a new branch and committed your changes, you will probably want to push them to git. To do this, first enter `git push`. This will produce an error, as your local branch does not yet have an upstream, but git will also provide you with the command to create an upstream for your branch: `git push --set-upstream origin <branch-name>`. Copy this command and execute it.

For a more in-depth introduction, check out [this interactive tutorial](https://learngitbranching.js.org/) or [this handbook](https://guides.github.com/introduction/git-handbook/).

## How to work with Hugo

This guide assumes you have a hugo.exe in the root of your project. If you installed Hugo globally, simply omit the `.exe` in each hugo command, e.g. `hugo serve` instead of `hugo.exe serve`.

The posts themeselves are written using markdown (check out [this cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) if you need help).

The [meta data](https://gohugo.io/content-management/front-matter/) is usually [YAML](https://en.wikipedia.org/wiki/YAML) by default, but you can use [TOML](https://en.wikipedia.org/wiki/TOML) or [JSON](https://en.wikipedia.org/wiki/JSON) if you prefer.

### How to create a post

1. Navigate to the project via command line.
2. Make sure your repository is up to date by running ```git pull```
3. If the project is not running, run ```hugo.exe serve``` (in a separate terminal window)
4. Create the post with ```hugo.exe new posts/NAME-OF-POST/index.md```
5. Open the project in your IDE and find the post you want to edit in `content/posts/<name-of-post>`
6. Adjust meta-data as needed, add
    * author
    * description (for preview on front page)
    * categories (= country)
7. Add an image named preview.jpg (other endings also possible)
8. Write your text
9. Set draft to false
10. Check your changes under http://localhost:1313/
11. Build the project by running ```hugo.exe``` on the command line
12. Check your changes using ```git status```
13. Add your changes using ```git add *```
14. Commit your changes using ```git commit -m "YOUR COMMIT MESSAGE"``` (Commit message can be something like "added new article" or "changed about page")
15. Push your changes using ```git push```

### How to edit a post

1. Navigate to the project via command line.
2. Make sure your repository is up to date by running ```git pull```
3. If the project is not running, run ```hugo.exe serve``` (in a separate terminal window)
4. Open the project in your IDE and find the post you want to edit in `content/posts/<name-of-post>`
5. Check your changes under http://localhost:1313/
6. Build the project by running ```hugo.exe``` on the command line
7. Check your changes using ```git status```
8. Add your changes using ```git add *```
9. Commit your changes using ```git commit -m "YOUR COMMIT MESSAGE"``` (Commit message can be something like "added new article" or "changed about page")
10. Push your changes using ```git push```

### How to change the configurations

A lot of parts of the blog can be configured. For example, countries can be enabled for the interactive map and category groups for the Categories page can be added.

The way you change these is similar to how you would edit a post, except that instead of adjusting files for a post, you need to change the `config.toml`, which you can find in the root folder of the project.

To find out how specific properties of the theme can be configured, check out the [Theme Configuration page](https://github.com/kayliz/all-of-time-and-space/wiki/Theme-Configuration).

If the syntax of TOML files is new to you, you may also want to have a look at the [Wiki article](https://en.wikipedia.org/wiki/TOML).

Non theme-specific Hugo configurations can be found [here](https://gohugo.io/getting-started/configuration/#all-configuration-settings), but you shouldn't need to change these much after the initial setup.

## How to send an E-Mail with Mailchimp

1. Log in to [Mailchimp](https://mailchimp.com/) and click on "Create Campaign" in the top right corner.
2. Select the campaign type "E-Mail"
3. Give your campaign a name (e.g. the name of the post you just published) and click on "Begin".
4. Use the defaults for "To" and "From"
5. Add a subject and, optionally, a preview text
6. Then, under content, click on "Design E-Mail"
7. Choose a mail template, ideally a relatively simple one (e.g. "Simple Text" under "Basic") - or, if you already have a custom mail template, you can select it under "Saved Templates".
8. Edit the text (and images) and then click on "Continue" in the top right corner.
9. Send yourself a test e-mail
10. Click "send"
