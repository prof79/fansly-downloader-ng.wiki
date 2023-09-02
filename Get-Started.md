Hey if you landed here, you'll unfortunately have to spend a handful of minutes on configuring Fansly Scraper manually. This process is only required to be done once, at the very first before the first boot up of fansly downloader! So don't worry!

[Click me if you want to know why this is required!](https://github.com/Avnsx/fansly-downloader/wiki/Explanation-of-provided-programs-&-their-functionality#fansly-downloader)

# Manual Set Up
➡️ **Make sure you have registered an account on fansly and are currently logged into it with your webbrowser**❗

### Option 1: Console Tab [Effortless & Recommended]
1. Open the [fansly website](https://fansly.com/home) and your browsers [developer console](https://developer.chrome.com/docs/devtools/open/) (Most often Key: F12)
2. If your browsers DevTools have not opened on the **Console Tab**, navigate to it
3. Paste the following code in there & press Enter:
   ```javascript
   console.clear(); // cleanup console
   const activeSession = localStorage.getItem("session_active_session"); // get required key
   const { token } = JSON.parse(activeSession); // parse the json data
   console.log('%c➡️ Authorization_Token =', 'font-size: 12px; color: limegreen; font-weight: bold;', token); // show token
   console.log('%c➡️ User_Agent =', 'font-size: 12px; color: yellow; font-weight: bold;', navigator.userAgent); // show user-agent

1. The code should now visually display you the required authorization token & your browsers user-agent, inside the browser console
1. Open fansly scrapers _config.ini_ file with any text editor and paste both values, into their respective fields inside the config file & save it
1. Congratulations 🎉 Now just type in a name for ``[TargetedCreator]`` > ``Username=`` and you're good to go!


### Option 2: Network Tab [A little more advanced]
1. Go to whatever fansly creators account page and open your browsers [developer console](https://developer.chrome.com/docs/devtools/open/) (Most often Key: F12)
2. Click on the "Network" tab in your developer console and reload the website by using the rotating arrow symbol to the left of your browsers address bar(Key: F5), while having the developer console open. Now do the steps on the following picture:
3. [![Developer Tools Instruction](https://i.imgur.com/jzmZZyB.png)](https://camo.githubusercontent.com/116936537c4c1addf8410d9b0a67bedb27e814afc42f336be1ea085d422ab737/68747470733a2f2f692e696d6775722e636f6d2f6a7a6d5a5a79422e706e67)
4. Now paste both of the strings - that were on the right side of ``authorization:`` & ``User-Agent:`` - which you just copied, as shown in the picture above. Into the configuration file (config.ini) and replace the two strings with their corresponding values. (1. ``[MyAccount]`` > ``Authorization_Token=`` paste the value for ``authorization:``; 2. ``[MyAccount]`` > ``User_Agent=`` paste the value for ``User-Agent:``.
5. Replace the value for ``[TargetedCreator]`` > ``Username=`` with whatever content creator you wish to download content from.
6. Save the ``config.ini`` file(into the same directory as fansly scraper) with the changes you've done to it, close it & then start up fansly scraper.

***

After completing any of the configuration tutorials [Quick Start](https://github.com/Avnsx/fansly#-quick-start) / [Get Started](https://github.com/Avnsx/fansly/wiki/Get-Started); in the future you'll only need to change the creator name for Targeted Creator > Username in ``config.ini`` for every further use case on other creators.
