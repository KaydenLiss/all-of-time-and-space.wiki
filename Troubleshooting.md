## Problems with Git

### I ran git pull and it showed me an error:

#### "You have unstaged changes"

Run `git status` to see which files were changed.

If you want to keep your changes:

* `git add *` (or `git add <file-path>` if you only want to keep certain changes)
* `git commit -m "<commit-message>"`

If you don't want to keep your changes:

`git reset --hard`

If you're not sure:

`git stash` (your changes will be gone but you can restore them using `git stash apply`

Run `git status` again to make sure your changes are really gone. If so, run `git pull` again.

## Problems with Hugo

### I created a post and it isn't showing up!

If it's not showing up locally:

* Is the folder for your post within `content/posts`?
* Is `draft` set to `false`in the front matter?
* Is the `type` set to `post` in the front matter?
* Did you save your changes?
* Are there any errors when you run `hugo.exe serve`?

If it's showing up locally but not on the website:

* Did you run `hugo.exe` before committing?
* Were there any errors when you ran `hugo.exe`?