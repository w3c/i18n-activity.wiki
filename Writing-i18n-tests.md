The Internationalization Working Group has created a large number of tests, accessed via a test framework, and provides results for those tests. To find tests and results, see the [test index page](https://www.w3.org/International/tests/). We port tests to the Web Platform Tests repository, but some of our tests are exploratory or test features not described in W3C specifications.

## Creating tests for the i18n test suite

Basically, the test format we use conforms to that of the [WPT documentation](https://web-platform-tests.org/). However, there are some differences between our approach to test development and that of WPT, because our audience is different.  Here we provide some essential guidelines for i18n tests.

### Test outline

Here is an example test file:

```
<!DOCTYPE html>
<html lang="en" >
<head>
<meta charset="utf-8">
<title>arabic text-shadow</title>
<meta name="assert" content="[exploratory] text-shadow on cursive Arabic text doesn't break the joins">
<link rel="help" href="https://drafts.csswg.org/css-text-decor-3/#text-shadow-property">
<link rel="author" title="r12a" href="mailto:ishida@w3.org">
<style>
#test { text-shadow: -6px 4px 2px pink; }

/* the CSS below is not part of the test */
.test {
margin: .5em 5%;
font-size: 8em;
}
</style>
</head>
<body>
<div>Test passes if there are no pink lines between joined characters.</div>

<div class="test" id="test" lang="ar">نشاط التدويل</div>

</body>
</html>
```

