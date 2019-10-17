Too much of a hassle to copy links into myTube! all the time? No worries some third-party developers got you covered with their tools and addons, we listed some here for you:

## Browser extensions

### Google Chrome / Opera

- [myTube-Companion](https://chrome.google.com/webstore/detail/mytube-companion/cgapamkaldokecljkpcfcchlpclmokmc) by [Arlodotexe](https://github.com/Arlodotexe)
- [UWP-Companion](https://chrome.google.com/webstore/detail/uwp-companion/egfgdliklfgpmdjfofbmhmoejdhehani) by [Arlodotexe](https://github.com/UWPCommunity/UWP-Companion) (Successor of "myTube-Companion")

### Mozilla Firefox

- [myTube-Companion](https://addons.mozilla.org/en-US/firefox/addon/mytube-companion/) by [Arlodotexe](https://github.com/Arlodotexe/mytube-companion)

### Microsoft Edge

- [myTube-Companion](https://www.microsoft.com/en-us/p/mytube-companion/9p8jg4zs3pw2) by [Arlodotexe](https://github.com/Arlodotexe/mytube-companion)

<!-- ## Userscripts -->

## System-wide

### Browser Selector

With the app [Browser Selector](https://github.com/DanTup/BrowserSelector) by [DanTup](https://github.com/DanTup) you can make almost every app on your Windows system open YouTube URLs in myTube without going the extra mile through a web browser with a companion app. Just install it with the help of the [instructions on github](https://github.com/DanTup/BrowserSelector#setting-up) and add the following stuff to your `BrowserSelector.ini`:
```ini
[browsers]
mytube = mytube:link={url}
[urls]
/^.*(youtube\.[a-z]{0,4})|^.*(youtu\.be)/ = mytube
```