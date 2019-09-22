* `Q`: "webscreenshot does not work with **certain or all HTTPS Websites**" (getting `QSslSocket: cannot call unresolved function SSLv23_client_method` errors or similar with `--debug true`)  
* `A`: You are probably using an **old version of PhantomJS**, update it to the latest version of the branch 2.X. [Up to the **version 2.0**](https://github.com/ariya/phantomjs/issues/12524), PhantomJS does **only support SSLv2, SSLv3 and TLSv1.0 protocols** (nor TLSv1.1 neither TLSv1.2), the Web server you are trying to screenshot might only offer TLSv1.1 and TLSv1.2.

***


* `Q`: "webscreenshot does not work with **certain or all HTTPS Websites** and I'm running an **headless** OS and executing `phantomjs` in a shell returns `"QXcbConnection: Could not connect to display"`
* `A`: Install the `xvfb` dependency (`apt-get install xvfb` etc.) and use the webscreenshot `--no-xserver` option, which is wrapper around `xvfb-run` ([cf. that issue](https://github.com/maaaaz/webscreenshot/issues/10))


***
* `Q`: "I want to call webscreenshot **from inside another Python script**"
* `A`: `webscreenshot` is not yet coded as a Python lib but you can [try this](https://github.com/maaaaz/webscreenshot/issues/19)