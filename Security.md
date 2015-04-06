Browser security
================

The way ajax-proxy circumvents the Same Origin Policy might seem like a hack at first that seems to be insecure and not supported in future versions of the web browsers. These assumptions are not true.

ajax-proxy does not introduce any security risks to the browser. The security risks of cross-site requests come from cookies that would enable a web page to read confident data from another web page where the user is logged in. As all requests created by ajax-proxy are directed to the server where ajax-proxy runs, no cookies are transmitted, neither does the server-side forward any cookies to the destination. Thus ajax-proxy can only access information that is publicly available and cannot steal confident data.

As this Same Origin Policy “workaround” does not impose any security risk, there is no reason why it should not be supported by future versions of the web browsers. Actually, this technique is widely used accross the Internet, many large companies providing JavaScript APIs use it. Thus it is very unlikely that the support for it will cease in the near future, as thousands of major websites would break.

Someone might argue that it is not a very proper way to include JavaScript files from other servers. It is true that if one of these servers is hacked and the JavaScript is changed, confidential data that a user enters on your website might be stolen. Only include JavaScript from servers you trust, do not use an ajax-proxy installation by someone you don’t know! On the other hand, running a proxy on one’s own server (which is the alternative to ajax-proxy) might introduce even bigger security issues depending on your setup, if it is possible at all.

Server security
===============

You have to be aware that by installing ajax-proxy, you open a proxy on your server, using which all web sites configured in the `urlWhiteList` parameter can be accessed.

A proxy might be used as a way to obscure the origin of an attack. To prevent this, ajax-proxy sends the original client IP address in the `X-Forwarded-For` HTTP header and the client’s user agent in the `X-Forwarded-User-Agent`. This way, the origin of an attack tunneled through the proxy can be determined. Depending on the jurisdiction in your country, you might still be liable though.

You also have to be aware of the traffic that running an ajax-proxy causes. The XML data isn’t transferred from the server to the browser directly, but instead it is received by the proxy first and then sent to the browser, so it creates twice the traffic on the proxy server. ajax-proxy tries to use GZIP compression whenever possible though to minimise the traffic.