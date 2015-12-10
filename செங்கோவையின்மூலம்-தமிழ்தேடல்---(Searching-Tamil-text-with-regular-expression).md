# 1. தொடக்கவுரை (Introduction)
நாம் தேட எண்ணும் ஒன்றை மிகவுஞ்சரியாகச்சொல்ல செங்கோவைகள் உதவுகின்றன. 

Regular expressions are a powerful  mechanism with respect to searching text. They are a great way to express what we want to search, in a concise and precise way. Almost all the computer languages support regular expression to search any text. However, They can not search text containing characters-with-specific-properties. It is  well known that Tamil character has many properties. An ability to search for Tamil text with certain properties is very much required in many areas of Tamil computing.  I propose a Java Based implementation of such a regular expression engine. This idea can be easily extended to other programming languages as well.  

## Purpose of the Proposal
Tamil computing requires to identify a word or a series of words based on its properties. For, how will we find if a Tamil word is வன்றொடர்க்குற்றியலுகரம்,  or even the two lines you got is could be திருக்குறள். A regular expression engine that can search text based on properties will be very useful in such cases. ${குறள்} can represent a pattern for திருக்குறள்.



