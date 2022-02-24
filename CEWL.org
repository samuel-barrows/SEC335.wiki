
  Custom Wordlist Generator is a website crawler that is able to
  generate custom wordlists. It is useful in cases of password
  guessing as we could grab words that a user could be using in a
  password. If it's a blog about their dog, then that might be a good
  page to CEWL.

  To use it, you can just do the following:

  #+BEGIN_SRC bash
    cewl URL
    #OR
    cewl -d# URL
  #+END_SRC

  Where ~-d~ describes the depth in which we want to scrape. ~-d1~
  will just do that single page that you specify. ~d2~ will go and
  scrape any page that it links to on that page.

