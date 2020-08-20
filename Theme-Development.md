For now, the custom theme is in the same repository as the blog. I may move it into its own repository at some point in the future and I also intend to make it more configuŕable than it is at present, so that it can be re-used for other travel blogs.

For building CSS, sassc needs to be installed globally: ```sassc src/scss/main.scss static/css/styles.css```

This setup was chosen under the assumption that I will not often need to adjust the styling. If this assumption proves to be false I will most likely automate this (e.g. using https://da-14.com/blog/gulp-vs-grunt-vs-webpack-comparison-build-tools-task-runners)