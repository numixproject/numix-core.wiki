So you're seeing icons which aren't themed on your desktop? There are 3 reasons why this isn't the case.


## Hardcoded Icons

We all make mistakes and developers are no exception. Sometimes they write programs in such a way that the icon cannot be themed even if an icon theme has the relevant icon; this is called hardcoding the icon. To deal with hardcoded application icons Numix uses the [hardcode-fixer](https://github.com/Foggalong/hardcode-fixer) script. A list of the applications supported by the script can be found [here](https://github.com/Foggalong/hardcode-fixer/wiki/App-Support).


## Invalid Icon Names

Another mistake developers sometimes make is creating an icon with an invalid name. When picking a name for an icon you cannot use non-[ASCII](https://en.wikipedia.org/wiki/ASCII) characters, spaces, or commas. Because of this if we get a request for an icon which has any of those things we cannot fulfill it. If we try to include an icon with invalid characters we get an error [like this](https://github.com/numixproject/numix-core/issues/915). Here's a list of such icons that have been requested to Numix:

* 56B4_Battle.net Launcher.0.svg
* 5C12_World of Warcraft Launcher.0.svg
* Angry Birds-chrome.angrybirds.com.svg
* Amazon Cloud Reader-read.amazon.com.svg
* Google Calendar-google.com.svg
* Google docs-docs.google.com.svg
* Google News-news.google.com.svg
* Yahoo Mail-mail.yahoo.com.svg


## Icon Requests

Maybe we just don't have your icon in our theme! For normal applications follow [this video tutorial](https://plus.google.com/+NumixprojectOrg/posts/DkRmhFZuWez), for Steam games follow [this one](https://www.youtube.com/watch?v=BuUy4CzCoXc) and for Chrome apps just post a link to the webstore page. When filing your request please be respectful, patient, and remember that Circle development is done solely on the back of donations.