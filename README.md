# chat-cat-icons

Cat icons for the Google Chat cards of the BatteryCam test suite. Each PNG
stands in for the va-common-lib icon of the same name (`PASSED_TESTS.png`
replaces `ResultsIcons.PASSED_TESTS`, and so on) and shows the same thing:
the same symbol, held up or acted out by a cat.

512 px, transparent background. The cards load them through jsDelivr, pinned
to a tag:

    https://cdn.jsdelivr.net/gh/Freazg/chat-cat-icons@v1/PASSED_TESTS.png

A tag's files are cached for good, so to change a cat, push it and tag a new
version, then point the cards at that tag. Never rename a file: the cards
build each link from the icon's name.
