## Automatic code formatting
Please use `black` to prettify any pushed code. In order to do so run `pip install black` and before push run `black .` from the picure directory.

## Pythonic way
I'm still getting used to but I try the hardest, so please do so too. If you want to get started here is an excellent [blog post](https://docs.python-guide.org/writing/style/).
If you find improvements to existing code - to make it more pythonic please submit a PR.

## Tests
The test framework is pytest. Please test all platform independent code as much as possible. Third party libraries do not need to be tested. Coverage target is at least 70% for non driver code.

## Flake8
Flake8 will fail any commit that does not adhere to black formatting.