```
Keywords:

  enter text to field           [text]  [selector]
    %if using selenium:
      selenium keyword          [text]  [selector]
    %else if using browser library:
      browser library keyword   [text]  [selector]
  

  log in as user         [username]  [password]
    enter text to field  [username]
    enter text to field  [password]
 
  add product to cart    [product name]
  make an order
    log in as user       [username]
    add product to cart  [product name]

Tests:

  make a simple order
    make an order

  test that orders come to the admin side
    make an order
    log in as user  admin
    ....
```