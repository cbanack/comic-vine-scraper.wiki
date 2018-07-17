Does Comic Vine Scraper look smushed together and tiny on your new computer?   

Perhaps the popup dialogs and buttons seem too small for the text, like this?

![Image of GDI window in high-DPI environment.](https://imgur.com/zxc6yu6.png)

If so, odds are good that you are using a high DPI monitor.  In Windows Settings, the **Scale and Layout** of your display may be set to a size value higher than 100% (125% and 150% are common.)

Unfortunately, Comic Vine Scraper was written using an older Windows graphics library that does not always scale properly on modern monitors.  This is what causes the problem that you're seeing.

But all is not lost!  You can fix this problem using a compatibility feature in Windows 10.

## Step 1: Find ComicRack.exe

You'll have to use Windows File Explorer to go to the folder where ComicRack.exe is stored.

Normally, that folder is _C:\Program Files\Comicrack\_

![Image of ComicRack.exe](https://imgur.com/HIJNDyH.png)

## Step 2: Go into the file's Properties

Right-click on ComicRack.exe, and click on _Properties..._

![Picture of right-clicking and clicking on Properties.](https://imgur.com/86o1n3R.png)

## Step 3: Override DPI Scaling

Choose the _Compatibility_ tab, and turn on the setting called _Override high DPI Scaling Behaviour_.

Choose _System (Enhanced)_ in the combo box.

![Picture of selecting the Override DPI Scaling setting](https://imgur.com/zZ1FvPT.png)

![Picture of another thing](https://imgur.com/a/QZoTWJD.png)

Click _OK_, and that's it!  If ComicRack is running, you must close and exit it _completely_, including the taskbar icon.   (If you're not sure how to do this, just reboot your computer.)   

The next time you run ComicRack and Comic Vine Scraper, things should be sized normally.
