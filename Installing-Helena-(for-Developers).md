First, grab your copy of the repository using the command below.  Remember to include the `--recursive` flag, because the core Helena language is available as a library for easy inclusion in multiple tools, so it's included as a submodule.

`git clone --recursive https://github.com/schasins/helena.git`

If you already cloned the extension and you forgot to include the `--recursive` flag, just use:

`git submodule update --init --recursive`

Now we'll tell Chrome where to find the extension.  Follow these instructions to load the extension: [https://developer.chrome.com/extensions/getstarted#unpacked](https://developer.chrome.com/extensions/getstarted#unpacked).  When it comes time to pick a directory, use Helena's `src` directory.

You should be all set!