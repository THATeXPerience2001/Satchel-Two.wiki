# Token Setup for SatchelTwo (BETA)

This guide is for advanced users who would like to use some extended features of SatchelTwo by importing their token into the app. It's quite complicated to do, and the instructions are browser specific, so please follow the guide for your respective browser. With that out of the way, let's get right to it!

**Please note that the Student Token and API Token are not the same! You need both for proper communication with the SatchelOne API**

## Firefox

For Firefox, this is pretty simple. Well, to an extent.

1. First, open up Firefox and log into your SatchelOne account
2. Once on the landing page for Satchel (it should be the to-do list page) press:
- Windows and Linux: CTRL + Shift + I or F12
- MacOS: Command + Option + I
3. This should bring you to the web developer page.
4. Next, press "Network" on the toolbar and refresh the SatchelOne webpage. Your developer tools window should now be full of logged network communications!
5. Look for a GET from the domain "api.satchelone.com" and has a JSON file starting with a few numbers followed by a "?". This is where your token is.
6. Do a single left click on that and it should bring up a side panel. Look near the top of it for some text like: https://api.satchelone.com/api/students/...
7. In that URL, there should be some numbers after students, followed by a question mark.
8. Congratulations! This is your student token! Save it somewhere convenient so you can come back to it later!
9. Next, we need to get your authentication. Scroll down the side pane until you see "Request headers" and look for "Authentication:". It should have a value that ends in an equals symbol.
10. Copy that whole value (Including equals!) out of there and save it somewhere safe, preferably with your student token. This is your authentication key and will be necessary to use the SatchelOneAPI.
11. Were all set! You now have the necessary data to use the SatchelOne API!

## Google Chrome / Chromium

Chrome makes this much easier (I use Firefox hence it being at the top here) because it's web developer menu is less cluttered.

1. Open up Chrome and log into SatchelOne.
2. Once on the landing page, press F12 and then F5. This will make sure everything is loaded correctly
3. Find the "Application" Section on the top bar of the Web Developer UI (Nearest to the top of the screen)
4. Now look for "Storage" in the side bar, and find "Local Storage".
5. Click on the arrow before "Local Storage" to open the drop down.
6. Locate the url www.satchelone.com and click on it (For me it's at the bottom of the list in "Local Storage")
7. If you can see a key in the main pane that says "ember_simple_auth-session", click it and some text should appear below.
8. Look below there and there should be some text that says "{authenticated: {authenticator: "authenticator:impersonation",…}}"
9. Click on the arrow before it and also on the arrow that appears for the item you just made visible.
10. If you see "smhw_token" followed by a bunch of letters and ending with an "=", you've found your API key!
11. Copy everything inside the speech marks, including that equals symbol at the very end and save it somewhere memorable to be used in the future!
12. Make sure to also copy the value in the "user_id" as that is your Student Token, save it with your API key.

## Opera, Safari, DuckDuckGo, Edge, and other browsers

Currently, no guides have been written. Very few people actually use these browsers, and I will make guides if requested, but for now, please use either Chrome or Firefox.