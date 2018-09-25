We welcome contributions from everyone, whether you're a professional designer or someone just making an icon for the first time.

## Basic Workflow
The steps vary depending on what type of contribution you want to make but there are some basics that are the same for everyone.

1. Fork our GitHub repository.
2. Make the changes.
3. Push it to your forked repository. Remember to write a proper commit message ([example guide](https://gist.github.com/josh/539516)). If you are working on an open issue you can automatically close it using some keywords and the issue number ([more info here](https://help.github.com/articles/closing-issues-via-commit-messages/)).
4. Create a new pull request to the [numix-core](https://github.com/numixproject/numix-core) repo.
5. When the pull request is accepted you can delete your fork or [sync it](https://help.github.com/articles/syncing-a-fork/). Now, you are ready to create new one!

You can get fancier this using branches to work on multiple changes at once, but this is sufficient if you're new to the process.


### Adding Symlinks
Due to the build process we use adding a symlink to the icon theme doesn't involve actually making the symlink locally and then pushing it. Instead it's done through a JSON list [as here](https://github.com/numixproject/numix-core/blob/master/data.json#L50-L59). 


### Making Icons
Here are some extra points if you want to contribute a new icon:

1. Create the new icon using [Inkscape](https://inkscape.org/) (free and open source).
2. Follow our [design guidelines](https://github.com/numixproject/numix-core/wiki/Guidelines).
3. Add the filename data to the [data.json file](https://github.com/numixproject/numix-core/blob/master/data.json).
4. Include a preview of your icon in the pull request ([example](https://github.com/numixproject/numix-core/pull/1422)).
5. Remember to create a different pull request for each icon you want to submit.


### Script Development
If you're wanting to work on developing the script that's also fine, just bare in mind the following:

1. Ensure your code is PEP8 compliant using [pycodestyle](http://pycodestyle.pycqa.org). 
2. Justify in your pull request why the change made is needed.
3. If your change invalidates the [README](https://github.com/numixproject/numix-core/blob/master/README.md) in any way make sure that is update too.