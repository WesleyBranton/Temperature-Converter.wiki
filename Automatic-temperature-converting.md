Starting in version 2.0, this browser extension now tries to automatically convert the temperatures listed on a website when it loads. This feature eliminates the need for the user to manually highlight and convert the temperature. This core feature has been in the works since day one and I'm proud to say that it's finally here.

As this feature is still new, there may be some issues on certain websites. Some websites will not convert certain temperatures because of how the website was coded. However, the regular process of highlighting the temperature and converting it from the context menu should still work on those temperatures.

Another potential problem on websites could be with websites that already provide a converted number. For example, if a website says " ()" that may be automatically converted to " () ( ())". I'm actively working on an efficient and reliable way to have the extension detect when a conversion was already provided by a website, but since there are a lot of different ways that websites display, it may take some time for an accurate solution to be created.

If you find a website that doesn't display properly, please file a bug report in the issues section of the Github repository with a link to the website so that I can look at it for myself. Thanks.

## Advanced settings
Starting in version 2.1 of the add-on, the automatic conversion feature can now detect temperatures that do not have a degree symbol in them (like 30C or 45f, for example). This option must be manually enabled in the add-on options.