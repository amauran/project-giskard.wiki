## Robot Framework

[https://robotframework.org/](https://robotframework.org/)

[Robot Framework Built-in library keywords](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html#library-documentation-top)

[Robot Framework user guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)

[Robot Framework standard libraries (like String, BuiltIn)](https://robotframework.org/robotframework/#standard-libraries)

[Various Robot Framework docs and guides](https://docs.robotframework.org/)

[Examples of using variables in Robot Frameworks (including .yaml files)](https://docs.robotframework.org/docs/variables)

[Robocorp - Robot Framework cheat sheets](https://robocorp.com/docs/languages-and-frameworks/robot-framework/cheat-sheet)

[Robocorp - Robot Framework built in variables](https://robocorp.com/docs/languages-and-frameworks/robot-framework/variables#built-in-variables)
  - such as boolean true and false: `${True}` `${False}`

## Selenium / SeleniumLibrary

[SeleniumLibrary keywords](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html)

[Locating elements](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html#Locating%20elements)

[Selenium Webdriver common keys usable in code (like ENTER, SPACE,)](https://www.selenium.dev/selenium/docs/api/py/webdriver/selenium.webdriver.common.keys.html)


## Browser library

[Browser library keywords](https://marketsquare.github.io/robotframework-browser/Browser.html)


## CSS, XPath (selectors, combinators, etc.)

[CSS selectors visual guide & reference](https://fffuel.co/css-selectors/)
  - very helpful for a beginner! ^_^

[CSS selector cheat sheet](https://devhints.io/css)

[XPath selector cheat sheet](https://devhints.io/xpath)

[W3C Editor's draft (selectors)](https://w3c.github.io/csswg-drafts/selectors/)

[developer.mozilla.org CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)

Pro tip for testing CSS selectors with Inspect element ;D :
- Instead of `document.querySelector` you can use `$` and instead of `document.querySelectorAll` you can use `$$`
- `$$('.menu-item')` -> all with class 'menu-item'

(This example tested in our test shop page)
- `$$('a[data-product_id="36"]')`
found --> [a.button.product_type_simple.add_to_cart_button.ajax_add_to_cart]

Similar function for xpath selectors is `$x()`
- `$x('//*[@id="wp-admin-bar-my-account"]/a/span[text()="Robbie"]')`

## YAML

[YAML syntax simple guide](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started)

[YAML syntax docs](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)

[yaml.org](https://yaml.org/)


## Other stuff

[Markdown syntax](https://www.markdownguide.org/basic-syntax/)


