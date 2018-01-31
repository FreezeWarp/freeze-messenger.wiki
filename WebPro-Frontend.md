![](https://raw.githubusercontent.com/FreezeWarp/freeze-messenger/master/artifacts/screenshot1.png)
The WebPro frontend is packaged with FreezeMessenger, and used by default.

# Browser Support
Primary WebPro functionality should support the latest Firefox, Chrome, Safari, and Edge releases. It should also be compatible with Internet Explorer 11.

Secondary functionality support may vary by browser. Current limitations include:
* Push messaging is only supported by Chrome and Firefox.
* Copy/paste uploads are only supported by Chrome and Firefox.
* Popup notifications on new messages are not supported by IE11.
* Audio notifications on new messages are not supported by IE11.

# Formatting
## Markdown
WebPro automatically formats a small subset of [Markdown](https://en.wikipedia.org/wiki/Markdown). This includes the following:
* `` `[text]` `` - This formats `[text]` as inline code. Links will automatically be formatted inside of code.
* `` ```[text]``` `` - This formats `[text]` as multiline code. Links will automatically be formatted inside of code.
* ` *[text]* ` - This formats `[text]` as bold.
* ` _[text]_ ` - This formats `[text]` as italics.

## Embeds
WebPro automatically formats four special types of links. All of these can be individually disabled in the user settings panel:
* **Image Links** will automatically be formatted as inline images.
* **Audio Links** will automatically be formatted as inline audio. (Autoplay is disabled.)
* **Video Links** will automatically be formatted as inline video. (Autoplay is disabled.)
* A variety of **Social Links** will automatically be formatted as social embeds. These include:
    * DailyMotion Videos
    * DeviantArt Images
    * Facebook Videos and Posts
    * Flickr Images
    * Instagram Posts
    * Twitch.tv Videos
    * Twitter Posts
    * Soundcloud Posts
    * Vimeo Videos

Regular links will be formatted as such.