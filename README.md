# client-reports

Private, password-protected weekly client reports, published by the `weekly-report` skill.

Every report is AES-encrypted with [StatiCrypt](https://github.com/robinmoisson/staticrypt) **before** it is committed, so the figures are unreadable without the client's password. There is deliberately no index of clients. Each client only ever receives their own direct link.
