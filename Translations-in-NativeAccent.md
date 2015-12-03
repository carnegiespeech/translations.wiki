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
Once you have the credentials (username and password) for a translation capable user. You simply log in as that user, and go to [the translation page](http://www.nativeaccentchina.cn/admin/tool/customlang/index.php). We will make this page an option for translation users in the future.

###Entering translations

Upon getting to the translation page, you will have to find the "Theme_tesol.php" component as shown in the screenshot below

![Selecting component to add translations to](https://nativeaccent3.carnegiespeech.com/pix/SelectingPackageToCustomize.png)

All the words except for the words in the grey boxes (the names of the lessons) should be in the “Theme_tesol.php” component. If you go select that component and type in exactly the string you want to translate, you should be able to find the component to translate. In the picture below, I searched for the string “word stress” in the first screen shot, and found the place to enter the translation at the bottom of the screen as shown in the second screenshot.

![Entering a translation](https://nativeaccent3.carnegiespeech.com/pix/EnteringIndividualWord.png)

The words in the grey boxes are more difficult, and right now would require a different mechanism. However, the majority of the help and instruction can be customized to a particular language.

##Walkthrough of adding a translation