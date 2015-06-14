### The CVINFO file

You can create a special file called **cvinfo** in any folder where you keep your comic book scans.  Whenever you scrape a new comic that's stored in the same folder as a **cvinfo** file, the scraper will use **cvinfo** to automatically determine which series your comic belongs to.

The **cvinfo** file must be a plain text file, like you would create with Notepad, or some other simple text editor.  It should contain exactly one line, and that line should be the web address (URL) for a comic book series at the ComicVine website.

For example, if you have a folder that contains ONLY issues from "Detective Comics", you could add a **cvinfo** file with the following:

```
http://www.comicvine.com/detective-comics/4050-18058/
```

See that number "4050-18058" at the end?  That's the important part.  If that number doesn't start with "4050-", you've got the wrong Comic Vine page, and your **cvinfo** file isn't going to work!

<BR/>
***

### CVDB Tags

Comic Vine Scraper (or you!) can add a special marker called a "CVDB Tag" into the _Tags_ and _Notes_ sections of each of your scraped comics.  If you look in the _Tags_ or _Notes_ of any comic that you've already scraped, you'll find an example of a CVDB tag.  It will look something like "CVDB123456".

The scraper can use these CVDB tags to figure out which Comic Vine entry you chose the last time you scraped each comic.  As long as your comics have their CVDB tags, you won't have to choose Comic Vine entries again when you re-scrape them; the scraper will automatically remember which entry to use.

There is also a special tag called "CVDBSKIP", which causes the scraper to ignore comics.  There are two ways you can add a CVDBSKIP tag to a comic scan:

  1. Using ComicRack, type the word "CVDBSKIP" into the _Tags_ and _Notes_ for that comic. (Replace any previous CVDB tag that might already be there.)
  1. When you are scraping your comics, hold down the "Control" key and click the "Skip" button when the comic you want to CVDBSKIP comes up

If you do this, Comic Vine Scraper will COMPLETELY IGNORE your comic from now on.  In other words, it will never try to scrape that comic ever again, even if you tell it to.  Of course, if you change your mind and decide you don't want this, all you need to do is remove the CVDBSKIP tag.

