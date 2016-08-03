This page checks how well Facebook and Twitter manage with various bidi scenarios using plain text.

I pasted the text into my own accounts and show the results as pictures. I don't think i would have seen different results if i had a different platform (certainly changing the language preference for the browser didn't seem to make any difference), but if anyone knows differently, please let me know.

Note that simple paragraphs consisting only of RTL characters should work fine.  Paragraphs that start with an appropriate first strong character and have an embedded phrase in the opposite direction should also work fine as long as there are no punctuation marks, numbers, or further nesting involved.

The first couple of tests fail because the overall paragraph direction is misunderstood, due to the first character not being of the appropriate strong directional type. The paragraph direction needs to be overridden for these examples.

The remaining tests require inline controls to render correctly.

In each section the initial tests show the result of plain text with no controls. Then there are subsequent tests using control characters.  Where alternative approaches are possible (eg. LRM/RLM vs RLI etc ... PDF/PDI), multiple tests are shown.

Of course, a major issue with using Unicode control characters is that many keyboards don't support them.


##Test, paragraph direction: LTR phrase starting with embedded RTL phrase

###Text used:

'نشاط التدويل، W3C' is how you say 'i18n Activity, W3C' in Arabic

###Should look like:

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/c000.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t000.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f000.png)


###Text with control codes
‎'نشاط التدويل، W3C' is how you say 'i18n Activity, W3C' in Arabic

Works in both Facebook and Twitter.


###Comments:
Without control codes, Twitter applies an overall LTR base direction, but cannot embed the RTL phrase as needed (as to be expected). Facebook assumes that the overall direction is RTL because of the first strong character, and the result is badly ordered directional runs.

Control code added was LRM at very start of text.


##Test, paragraph level: RTL phrase starting with embedded LTR phrase

###Text used:

HTML היא שפת סימון.

###Should look like:

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/c007.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t007.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f007.png)


###Text with control codes
‏HTML היא שפת סימון.

Works in both Facebook and Twitter.


###Comments:
Twitter gets this right without control codes, which seems to indicate that they are not using a simple first-strong algorithm. Facebook falls into the expected trap of assuming that the overall base direction is LTR because of the first strong directional character being LTR. This produces a confusing failure in ordering.

Control code added was RLM at very start of text.


##Test, inline: double-embedded changes in direction

###Text used:

The title is "مدخل إلى C++" in Arabic.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/intro-to-C-right.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t001.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f001.png)

###Text with control codes
The title is "‫مدخل إلى ‪C++‬‬" in Arabic.

The title is "⁧مدخل إلى ⁦C++⁩⁩" in Arabic.

With RLE/LRE works in Facebook but DOESN'T WORK in Twitter.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc001.png)

With RLI/LIR works in both in Firefox, but doesn't work with either in Chrome.


###Comments:
There are two inline changes of base direction here that can't be autodetected. Users would need to add nesting control characters around the whole title (RTL) and around C++ (LTR) to get the right result.


##Test: RTL text followed by a number that is part of the LTR text

###Text used:

We find the phrase 'פעילות הבינאום' 5 times on the page.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/number-following-right.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t002.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f002.png)


###Text with control codes
We find the phrase 'פעילות הבינאום' ‎5 times on the page.

We find the phrase '⁧פעילות הבינאום⁩' 5 times on the page.

With LRM works in Facebook but DOES NOT WORK in Twitter.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc002.png)

With RLI..PDI works in both on Firefox but fails on Chrome.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc002a.png)



###Comments:
The 5 needs to be isolated from the Hebrew text to appear in the right place. The quotes will then follow.

In first string, control code used was LRM just before the 5.

In second, the Hebrew text was surrounded by RLI..PDI. (RLE..PDF is not useful here.)


##Test, inline: sequential opposite-direction phrases

###Text used:

The names of these states in Arabic are مصر, البحرين and الكويت respectively.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/comma-right.gif)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t003.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f003.png)


###Text with control codes
The names of these states in Arabic are مصر‎, البحرين and الكويت respectively.

The names of these states in Arabic are ⁧مصر⁩, ⁧البحرين⁩ and ⁧الكويت⁩ respectively.

With LRM works in Facebook but DOES NOT WORK in Twitter.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc003.png)

With RLI..PDI works in both on Firefox but fails on Chrome.


###Comments:
The first two arabic words need to be isolated from each other to appear in the right order. The comma will also follow.

The first text with controls puts LRM just after the first Arabic word.  The second wraps each Arabic word in RLI..PDI (RLE..PDF is not effective here).




##test: more number issues

###Text used:

Aroma - 3 reviews

פיצה סגלה - 5 reviews

פיצה סגלה Roma - 3 reviews

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/restaurant-right.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t004.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f004.png)

###Comments:
The number needs to be isolated from the preceding text. But there's an additional issue in that the overall directionality is no longer recognised as LTR.



##Test, inline: placement of punctuation for embedded opposite direction text

###Text used:

The title is مفتاح معايير الويب! in Arabic.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/exclamation-right.gif)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t005.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f005.png)


###Text with control codes
The title is ‫مفتاح معايير الويب!‬ in Arabic.

The title is ⁧مفتاح معايير الويب!⁩ in Arabic.

With LRM works in Facebook but DOES NOT WORK in Twitter.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc005.png)

With RLI..PDI works in Facebook on Firefox, but not Twitter (stray period), but both fail on Chrome.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc005a.png)


###Comments:
This is a simple case of the need for embedding, so that the exclamation mark appears in the right location.  

The first string with controls surrounds the Arabic phrase with RLE..PDF, the second with RLI..PDI.

The Twitter result for RLE..PDF is extremely strange, since the overall base direction was assumed for some reason to be RTL.  Very odd.


##Test, inline: RTL text followed by a MAC address

###Text used:

כתובת 01:02:aa:4a:bb:06

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/mac-correct.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t006.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f006.png)


###Text with control codes

כתובת ‎01:02:aa:4a:bb:06

כתובת ⁦01:02:aa:4a:bb:06⁩

With LRM works in Facebook but DOES NOT WORK in Twitter.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc006.png)

With RLI..PDI works in Facebook on Firefox, but not Twitter, but both fail on Chrome.

 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/tc006a.png)


###Comments:
This is a dangerous problem. The MAC address is not always noticeably incorrect. Caused because of a lack of isolation of the MAC address from the Hebrew. Note also, however, that the lack of an overall base direction is causing different displays in Twitter and Facebook.

The first string with controls uses LRM immediately before the MAC address.  The second surrounds the MAC address with RLI..PDI (RLE..PDF is not effective for this problem).