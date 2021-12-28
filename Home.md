Welcome to the dword4.github.io wiki!

# Update or Add New Content (because I can never remember this stuff)

### generate content after editing markdown or config
```$ pelican content/ -o output/ -s pelicanconf.conf```

### commit the files/changes
```$ git add * && git commit -am "some commit messsage"```

### push commits to main/master
```$ git push```

### use ghp-import to pull to gh-pages branch
```$ ghp-import output/ -b gh-pages```

### switch to branch gh-pages
```$ git checkout gh-pages```

### push local changes performed by ghp-import
```$ git push```


##

# installing a pelican theme
pelican-theme i path/to/theme
