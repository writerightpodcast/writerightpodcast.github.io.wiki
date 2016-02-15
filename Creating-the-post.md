Posts on the Write Right site are written in Markdown, a formatting language used ubiquitously by people who need to put text on the internet. You'll want to edit these posts in a plain text editor like [Sublime Text](https://www.sublimetext.com/). Do not use Microsoft Word or Pages.

The site runs on something called "Jekyll," a static-site generator used by a lot of bloggers and computer-people. If you want to learn more about it, take a Google. Knowing Jekyll is not necessary to post a podcast episode. 

In order for the site to properly generate the XML feed, you'll need to give specific tags to these posts. Below is an example of the channel trailer's post:

![](http://i.imgur.com/38d1q7N.png)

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

Once you've filled out this file, __you must save it under a very specific filename__. 

Markdown posts are formatted as such: the date you post the episode, followed by a unique set of characters (commonly the title). For example, when posting the trailer to this podcast, we used the file name "2016-02-16-Write-Right-comming-soon.md" Posts must end in ".md" in order for the site to read them as markdown.

Follow this template for your post filename:

    YYYY-MM-DD-identifier.md

After you've saved the file, it's time to put it on the website.