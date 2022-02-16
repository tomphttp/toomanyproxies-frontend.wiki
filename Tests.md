This repository contains many tests to verify features are covered correctly. This can be found in root->public->tests.

These tests are all HTML, ranging from web pages to a single `<script></script>` tag.

# Testing through your browser

1. Create an absolute URL to the test

> http://[::1]/tests/XMLHttpRequest.html

2. Try the test in your browser.

3. Run the test through the front-end.

# Testing through your CLI

1. Create a path to the test
```sh
/tomp/toomanyproxies-frontend$ ./public/tests/XMLHttpRequest.html
```

2. Pass the path to the standalone test script
```sh
node ./run_tests.mjs --test ./public/tests/XMLHttpRequest.html
```

3. Optionally, specify `--dont-wrap` to reduce console output.