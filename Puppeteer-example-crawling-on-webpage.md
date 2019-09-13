For security reason of target website ex. Lazada or Shopee, they block suspected request from the unfamiliar request origin. We must use a proxy to do spoofing request.

Follow the step in [TOR Proxy](https://www.linuxuprising.com/2018/10/how-to-install-and-use-tor-as-proxy-in.html) to complete your local proxy services.

This a sample code for sending a request via TOR based-proxy.

```js
const browser = await puppeteer.launch({
    // TOR based-proxy port 8118 on my localhost
    args: ['--no-sandbox', '--disable-setuid-sandbox', '--proxy-server=127.0.0.1:8118', '--incognito'],
    headless: false
  });
```

Since 8118 is a default proxy HTTP port of **Privoxy**

docker-compose run --workdir=/app puppeteer node lazada_crawler.js








