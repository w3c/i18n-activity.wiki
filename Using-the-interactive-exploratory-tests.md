Often, a set of interactive test files will provide the flexibility and ease of use that is needed for experimental gap-analysis testing. 

The aim of these tests is to allow you to experiment and quickly create, document and record results for tests. These tests are suited to particular types of testing. They are particularly useful for tests which are likely to result in slightly different results across a number of languages, or for testing features that involve many permutations in the input data. They are also useful for simply exploring what might happen in certain situations.

These tests are often, but not always built around CSS properties, and allow you to set various property values on a string you provide so that you can test the result. See an [example of such a test](https://w3c.github.io/i18n-tests/exploratory/line_breaking/int-line-break?lang=hi&fontSize=36&width=800&lineBreak=anywhere&wordBreak=normal&text=%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%A4%E0%A5%8C%E0%A4%B0%20%E0%A4%95%E0%A4%BF%E0%A4%B8%E0%A5%80%20%E0%A4%86%E0%A4%A8%E0%A5%8B%20%E0%A4%95%E0%A4%BE%0A).

Note that the test at the end of the link just above prefilled the page with text and settings automatically.  This information is stored in the URL.  You can create your own test, or modify an existing one, by changing the text and the settings.  Once you have a configuration that is worth storing, click on the button <samp>Take a snapshot</samp>. That will output a URL that will replicate your setup.

You can then paste the URL to your document or to a 'test script' (described just below).

To go with these tests there are sets of test scripts. A test script is usually aligned with the categories in the Language Enablement Index, and groups tests by language.  The test scripts are in wiki pages, to alow for quick and easy updates. See an [example of a test script page](https://github.com/w3c/i18n-tests/wiki/Test-script-for-Line-breaking).

A list of all the test scripts, and from them to all the interactive tests, can be found in the right margin of each wiki page.  The scripts are also linked to from the [Language Enablement Index](https://w3c.github.io/typography/).

The format for describing a particular test in a script is very simple. It involves (a) an assertion of what is expected to happen, (b) a link to the relevant test, (c) instructions for how conduct the test and what to look for, and (d) a brief description of the results for major browsers.

You can either add to the test script page yourself, if you have access rights, or ask someone else to do so by sending them the relevant text and URL. Staff and task force volunteers will also continue to develop the test pages themselves. If you need a particular test page to be set up, you could ask the W3C staff.