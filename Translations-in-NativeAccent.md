#Overview
This document describes how to add translations to NativeAccent using the standard Moodle supplied translation system.

NativeAccent is built upon the [Moodle](https://moodle.org/) platform an open source Learning Management System (LMS). Moodle is used by thousands of schools around the world. This use means the schools need to localize moodle to use their local language. In addition, Moodle is often used to in schools that support students with multiple native languages. To satisfy this need, Moodle has an extensive amount of native language support around navigating courses, and creating course material. This document shows how to extend this capability to be used for NativeAccent.

NativeAccent is an unusual use of the Moodle platform in that we have lots of different students all using the same type of course. The teacher monitors and can assign work, but doesn't normally write curriculum. Where Moodle supplies translation support for navigation and course creation, our students mostly need translation support for within the small number of different types of Carnegie Speech classes. In a more standard Moodle use, the creating teacher would be entering the course information for their students in the language they wanted to deliver the course information. For instance if the students were from Central America, then the teacher would enter the course information in Spanish. In NativeAccent, the students in Central America and China both need the same information, but possibly in their own native language. Thus there is a localization issue for NativeAccent of changing the course information. This wiki is intended to describe how to do this localization by using the Moodle translation tools.

#Moodle supplied languages
The first step to localizing NativeAccent to a local language is to install the Moodle language pack. Over 100 language packs are available for a Carnegie Speech support person to install. Carnegie Speech administrators have to do the installation. You can see the languages for Moodle 3.0 at the [Moodle language](https://download.moodle.org/langpack/3.0/) site. Though NativeAccent is not based upon Moodle 3.0 for the most part the same languages are supported. Extra language packs have no effect on NativeAccent's performance.

#Course translations
Once a language pack is loaded a user with the proper rights can enter new translations. All entered translations are considered to be under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0). This license allows all users of NativeAccent to share in the use of any translations, and allows Carnegie Speech to include the translations as part of our commercial offering. 

##Moodle translation system
A language pack is simply a translation of one set of characters into another. If a translation doesn't exist, then the English (en) translation is used. The supplied language packs do a substantial amount of translation support but not all. This type of translation though does require some checking. An english phrase might have different translations in different contexts. Typically this ambiguity (different translations in different contexts) isn't true in longer phrases (or full sentences), but is true at the word level.

Since the translation system automatically falls back on the English translation, the translations can be added incrementally. Also individual translations can be changed if they are wrong in some context. 

##Adding NativeAccent course translations
As mentioned earlier, the translations for NativeAccent have to do with the course materials for NativeAccent. This section describes how to get the right to add translations, and adding/changing the translations.
###Getting right to add translations
Carnegie Speech has to create the user that has the right to change the translations, because changing the translations possibly affects all other users. Contact support@carnegiespeech.com for the credentials of a translation capable user.
###Accessing translation system
Once you have the credentials (username and password) for a translation capable user. You simply log in as that user, and go to [the translation page](http://nativeaccent3.carnegiespeech.com/admin/tool/customlang/index.php). We will make this page an option for translation users in the future.

###Entering translations

Upon getting to the translation page, you will have to find the "Theme_tesol.php" component as shown in the screenshot below

![Selecting component to add translations to](https://nativeaccent3.carnegiespeech.com/pix/SelectingPackageToCustomize.png)

All the words except for the words in the grey boxes (the names of the lessons) should be in the “Theme_tesol.php” component. If you go select that component and type in exactly the string you want to translate, you should be able to find the component to translate. In the picture below, I searched for the string “word stress” in the first screen shot, and found the place to enter the translation at the bottom of the screen as shown in the second screenshot.

![Entering a translation](https://nativeaccent3.carnegiespeech.com/pix/EnteringIndividualWord.png)

The lesson names (words in the grey boxes) are more difficult, and right now would require a different mechanism. However, the majority of the help and instruction can be customized to a particular language.

##Walkthrough of adding a translation

1. Log in to the system using the Carnegie Speech credentials. At this time you should get a screen that looks like the following ![translation user just logged in](https://nativeaccent3.carnegiespeech.com/pix/translation-user-just-logged-in.png)
2. Once you are logged in, you need to find the "Settings" section, and expand it if necessary to get to the languages option. The expanded "Settings" section looks like: ![expanded settings to get to languages](https://nativeaccent3.carnegiespeech.com/pix/expanding-settings-to-get-to-lang.png)
3. The "Languages" entry also has to be expanded to get to the language customization selection. You need to select "language customization". The final expanded "Settings" section looks like: ![getting to language customization](https://nativeaccent3.carnegiespeech.com/pix/getting-to-lang-customization.png)
4. Selecting language customization brings you to the language selection screen that you see below: ![language selection screen](https://nativeaccent3.carnegiespeech.com/pix/initial-lang-selection-screen.png)
5. On the language selection screen you select the language that you want to customize. We are selecting zh_cn which is the simplified Mandarin script. There might be more languages than fit on the screen so you might have to scroll. The screen below shows the language selection. ![find and select language zh_cn](https://nativeaccent3.carnegiespeech.com/pix/find-and-select-lang.png)
6. Once the language is selected, you need to open the language for editing, and then load the language. These steps are illustrated in the next 2 screens.  ![open language for editing](https://nativeaccent3.carnegiespeech.com/pix/open-language-for-editing.png) ![language opened](https://nativeaccent3.carnegiespeech.com/pix/language-opened.png)
7. After loading the language you hit the "continue" button to get the the component and phrase selection screen shown below. You want to find the component "theme-tesol.php" This theme is where all the strings for the NativeAccent courses are kept. The screen below shows the theme-tesol.php component selected and the "show strings" button has been pushed. Showing the strings without any specifiers, means all the strings associated with NativeAccent courses are shown as seen below. ![find and select theme_tesol](https://nativeaccent3.carnegiespeech.com/pix/find-and-select-theme-tesol.png)
8. You can use the specifier sections to reduce the number of strings. The last screen shows that the string-identifier about-3-pitch was put into the string-identifier slot. This brought a single long description about what the "pitch" lesson is about to the forefront. On the right hand side is a translation of that long description in Mandarin. Once the translation is completely entered, the user should hit either the "Apply changes and continue editing" button or the "save changes to language pack" button. The apply changes button leaves the editing page open for continuing work, the save changes button assumes the user is done adding changes. ![example-of translation entry](https://nativeaccent3.carnegiespeech.com/pix/example-of-translation-entry.png)

Once the editing is complete (or even before) you should check in with Carnegie Speech. We can make your changes available on our other servers. Likewise we can make other's changes available on your server, so you should ask support@carnegiespeech.com to bring your language packs up to date before you begin.