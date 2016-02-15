Posts on the Write Right site are written in Markdown, a formatting language used ubiquitously by people who need to put text on the internet. The site runs on something called "Jekyll," a static-site generator used by a lot of bloggers and computer-people. If you want to learn more about it, take a Google. Knowing Jekyll is not necessary to post a podcast episode. 

As we talked about previously, the website generates the XML file based off of your post and this is how the world knows that the podcast is ready. At this point you've uploaded the audio file, copied the link, and you're ready to release the episode. This is how to do that.

This is maybe the easiest, yet a little more clunky, way of creating the post. If you know how to use git in the command line, I recommend hosting a local repository and updating from that. If you don't know what those words I just wrote mean, navigate in your browser to the Write Right repo on GitHub and open the "_posts" folder. Click "New File" in the upper right of the screen.

![](http://i.imgur.com/DgzulgA.png)

In order for the site to work properly, __you must save it under a very specific filename__. 

Markdown post files are formatted as such: the date you post the episode, followed by a unique set of characters (commonly the title). For example, when posting the trailer to this podcast, we used the file name "2016-02-16-trailer.md" Posts must end in ".md" in order for the site to read them as markdown.

Follow this template for your post filename:

    YYYY-MM-DD-identifier.md

Add your title in the filename like so:

![](http://i.imgur.com/JB5Cdiz.png)

In order for the site to properly generate the XML feed, you'll need to give specific tags to these posts. Below is an example of the channel trailer's post:

![](http://i.imgur.com/vQif3pn.png)

Here is a template for you to replace with your own metadata pertaining to the episode:

    ---
    layout: post
    title: Title Of The Episode
    enclosure: http://URL_of_the_hosted_file.com/file.mp3
    type: audio/mpeg
    length: 0000000
    author: Your Name
    summary: Summary of the podcast to be included in the metadata for download.
    ---
    Summary of the podcast to be included in the metadata for download.

Some of these fields are self-explanatory, others not so. 

* __layout__ - pertains to the page type that the site will generate once the post is added. You don't need to worry about his unless you're editing the site in a major way. If you're doing that you already know how to use Jekyll and don't need this. 
* __title__ - the title of the episode
* __enclosure__ - the link to the hosted MP3 file on Archive.org
* __type__ - let's iTunes know what type of file to expect
* __length__ - the length of the file in bytes. This can be found by right-clicking the file in your Finder and choosing "Get Info." Copy and paste the "Size" field without commas or other characters (only paste numbers)
* __author__ - the name of the main producer of this episode 
* __summary__ - the summary of this episode

You'll see below the tags (sectioned off with the '---' delimiters) that the summary is repeated. This is so the summary will show up on the site when someone clicks on a blog post.

Once you're done, scroll to the bottom and click "Commit new file." The episode has been posted!