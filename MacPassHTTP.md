KeePassHTTP is a KeePass plugin that allows MacPass to connect with a browser extension like [Passifox / ChromeIPass](https://github.com/pfn/passifox/) to automatically fill in account details on web pages. KeePassHTTP support is **pending** in MacPass and is slated to be implemented after version 0.6. **Experimental** KeePassHTTP support is part of [Pull Request #247](https://github.com/mstarke/MacPass/pull/247) and is currently available in the [KeePassHTTP branch of @JamesRHurst's fork](https://github.com/jamesrhurst/MacPass/tree/keepasshttp).

## Using KeePassHTTP
As of version 0.5, KeePassHTTP is not available, and the option is greyed out. If you are using the proper development release, clicking the checkbox will enable the KeePassHTTP service. If you are running MacPass locally, your browser extension should connect to your database.

### Connecting remotely
By default, enabling KeePassHTTP on MacPass also enables remote connections (Encrypted with a 256-bit AES key; [see here](https://github.com/pfn/keepasshttp/#security)). This connection is an HTTP connection on **port 19455**. Passifox/ChromeIPass have an "advanced settings" menu which will allow you to change the IP address to the appropriate setting.

### Details
When your extension makes a connection with your database, MacPass will display a confirmation dialog on screen.  
![Confirmation Dialog](http://i.imgur.com/muAM6jh.png)  
Hit "yes" to allow the connection between your extension and MacPass.

### Security
According to the [original plugin](https://github.com/pfn/keepasshttp/), KeePassHTTP transmissions are given 256-bit AES encryption, but the initial certificate exchange is done via an unencrypted connection. MacPass's authentication is done once, at the initial connection, by way of the aforementioned confirmation prompt.