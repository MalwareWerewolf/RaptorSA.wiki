Before posting any issue, you need to follow one of these rules or the issue **will be considered invalid and will be closed**:

* if you found a bug, describe what kind of bug you found and if possible, attach some screens to the comment with some examples;
* if you propose a solution to fix buggy code, open a pull request so I can see the complete code and approve the solution. If you do not open a pull request the solution will not be considered;
* if you clone this repo and you change the code and it's not working as it should (because you made some changes which are not working with the current code on Github), do not open an issue where you ask me to correct the code. [See this is issue as an example](https://github.com/Cramenorn/RaptorSA/issues/15);
* do not open an issue about a simple question when you can google it and find the answer in a matter of seconds. For example [What is CX ?](https://github.com/Cramenorn/RaptorSA/issues/2);

Here are some common issues and workarounds:

# Google command

The google command is not 100% correct, if you do a search query the first result will be correct, but from second above the googleResults.json will corrupt itself. This simply means you will get a wrong query.

# Why the bot does not play music in a voice channel ?

First of all, check if you have installed FFmpeg and the node modules. If everything is correct but the bot is still not playing the music, open the cmd or terminal and navigate to the root of your repository and type `npm update ytdl-core`, which is the only package that needs to be updated regularly.

# Why the music quality is bad ?

There is a Bitrate setting on each voice channel which is defaulted to 64kbps. Click the gear sign next to the voice channel to go to the channel settings and make sure your Bitrate is as high as it will allow. According to GitHub issues on other repositories, Discord channels can reach 96kbps and partnered discord servers can be set up to 128kbps. The music quality also depends from the connection.
