Interactive test files provide flexibility and ease of use that is useful for experimental gap-analysis testing. 

These tests allow you to experiment, and quickly create tests, document them, and record results. They are particularly useful for tests which are likely to result in slightly different results across a number of languages, or for testing features that involve many permutations in the input data. They are also useful for simply exploring what might happen in certain situations.

See the [list of test results pages, and test pages, and repositories](https://github.com/w3c/i18n-tests/wiki/List-of-interactive-tests-&-results). 


## Using the tests

See an [example of a test](https://w3c.github.io/i18n-tests/exploratory/line_breaking/int-line-break?lang=hi&fontSize=36&width=800&lineBreak=anywhere&wordBreak=normal&text=%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%AA%E0%A4%B0%E0%A5%80%E0%A4%95%E0%A5%8D%E0%A4%B7%E0%A4%BE%20%E0%A4%A4%E0%A5%8C%E0%A4%B0%20%E0%A4%95%E0%A4%BF%E0%A4%B8%E0%A5%80%20%E0%A4%86%E0%A4%A8%E0%A5%8B%20%E0%A4%95%E0%A4%BE%0A). You can start with an empty test page, or modify an existing test. See the  [list of test results and tests](https://github.com/w3c/i18n-tests/wiki/List-of-interactive-tests-&-results) for a list of currently available test pages.

When you open a test page, you can add whatever text you need to the uppermost text input box.  When you click on <samp>Go</samp> the text is displayed in one or more boxes below with orange borders.

Controls at the top of the page allow you to set various parameters, including the dimensions of the test box.  Controls lower down are typically associated with  CSS properties, and allow you to set various property values on the text in the orange box(es). 

If you have created a test and want to point people to it, or record it in a GitHub repository, click on the button <samp>Take a snapshot</samp> at the bottom of the page. This will produce a URL which you can copy where you like. Anyone who follows the URL will see the page exactly as it was when you snapped it.





## How to find existing tests

Head to  the  [list of test results and tests](https://github.com/w3c/i18n-tests/wiki/List-of-interactive-tests-&-scripts) to find tests.

You can look them up in the GitHub repositories, where you can filter and sort the tests using labels to home in on what you are interested in. There are repositories for each of the major sections in the [Language Enablement Index](https://w3c.github.io/typography/#toc).

Alternatively, you can start from one of the test results pages. There is one such page for each of the subsections in the [Language Enablement Index](https://w3c.github.io/typography/#toc). These pages provide an easy to read overview of results, and also have links to the more detailed test information stored in the GitHub issues.




## Saving a test in a GitHub issue

If you have created a test that is worth preserving, follow these steps. 

Go to one of these repositories and create a new issue. There is one repository for each of the major sections in the Language Enablement Index.

The format for describing a test in an issue is very simple, and the template provides guidance. It involves 
1. an assertion of what is expected to happen
2. a link to the test
3. instructions for how conduct the test and what to look for, and
4. a brief description of the results for major browsers.

W3C staff or editors will then review the test and assign labels to it. Once the labels are applied, the test will appear in the appropriate test results page.




## What if there's no test page for what i need?

Ask the W3C staff, and they'll try to do it, or find someone who can.
