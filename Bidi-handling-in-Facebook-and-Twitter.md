This page checks how well Facebook and Twitter manage with various bidi scenarios using plain text.

I pasted the text into my own accounts and show the results as pictures. I have still to check whether the results would differ if certain parameters were changed in my browser or settings.


##test 1

###Text used:

The title is "مدخل إلى C++" in Arabic.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/intro-to-C-right.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t001.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f001.png)

###Comments:
This is to be expected. There are two inline changes of base direction here that can't be autodetected. Users would need to add control characters to get the right result.


##test 2

###Text used:

We find the phrase 'פעילות הבינאום' 5 times on the page.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/number-following-right.png)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t002.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f002.png)

###Comments:
The 5 needs to be isolated from the Hebrew text to appear in the right place. The quotes will then follow.


##test 3

###Text used:

The names of these states in Arabic are مصر, البحرين and الكويت respectively.

###Should look like:

 ![](https://www.w3.org/International/articles/inline-bidi-markup/index-data/comma-right.gif)

###Result:


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/t003.png)


 ![](https://www.w3.org/International/tests/bidi-plaintext-social-media/f003.png)

###Comments:
The 5 needs to be isolated from the Hebrew text to appear in the right place. The quotes will then follow.










