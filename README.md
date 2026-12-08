# ibunga.com -> ibunga.my

This repo only forwards visitors. The Ibunga site itself lives in
[jasminecruzBT/ibunga](https://github.com/jasminecruzBT/ibunga) and is served at https://ibunga.my.

- GitHub Pages serves this repo at **ibunga.com** (custom domain, HTTPS).
- `index.html` and `404.html` are the same page: they send any address on
  ibunga.com (path, `?query` and `#part` kept) to the same address on ibunga.my.
  Unknown paths reach `404.html`, so deep links forward too.
- DNS for ibunga.com (Shinjiru): 4 A records `@` -> 185.199.108.153 / 109 / 110 / 111,
  CNAME `www` -> `jasminecruzbt.github.io`.
