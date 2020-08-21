## How to install Hugo

You can install Hugo using your package manager (e.g. Pacman, Brew, Chocolatey).

If you don't use a package manager, the quickest way to get started is to download the latest release on https://github.com/gohugoio/hugo/releases and put the hugo.exe in the root folder of the project.

The downside to this is that this needs to be done for every Hugo project you have on your computer. If you are working with multiple Hugo projects, it would be better to install Hugo globally.

## How to work with the command line

## How to create a post

This guide assumes you have a hugo.exe in the root of your project. If you installed Hugo globally, simply omit the `.exe` in each hugo command, e.g. `hugo serve` instead of `hugo.exe serve`.

1. Navigate to the project via command line (Eingabeaufforderung) using cd (cd documents -> cd git -> cd all-of-time-and-space)
2. Make sure your repository is up to date by running ```git pull```
3. If project is not running, run ```hugo.exe serve```
4. Create the post with ```hugo.exe new posts/NAME-OF-POST/index.md```
5. Adjust meta-data as needed, add
    * author
    * description (for preview on front page)
    * categories (= country)
6. Add an image named preview.jpg (other endings also possible)
7. Write your text
8. Set draft to false
9. Check your changes under http://localhost:1313/
10. Build the project by running ```hugo.exe``` on the command line
11. Check your changes using ```git status``` or ``git diff```
12. Add your changes using ```git add *```
13. Commit your changes using ```git commit -a -m "YOUR COMMIT MESSAGE"``` (Commit message can be something like "added new article" or "changed about page")
14. Run ```git status``` again to make sure you have no uncommitted changes
15. Push your changes using ```git push```

## How to edit a post

## How to change the configurations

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
