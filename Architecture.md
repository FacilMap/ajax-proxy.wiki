Same Origin Policy
==================

What is the Same Origin Policy?
-------------------------------

The Same Origin Policy (see [Wikipedia] (http://http://en.wikipedia.org/wiki/Same_origin_policy)) is a security restriction implemented in all modern web browsers. Basically said, it prevents a web site on one server to read the content of a different web site on another server using JavaScript.

The reason why it exists is that many web sites store login information in cookies. For example, when you visit your online banking site on http://banking.example.com/, you usually get a login form where you have to enter your account number and a passphrase. When you have successfully logged in, you are still on http://banking.example.com/, but your browser has now stored a cookie containing a unique session ID. From that cookie, the web site can tell that you are logged in. Now imagine a web site that does not belong to your bank would open the page http://banking.example.com/ in the background. As JavaScript is executed in the browser, it would transmit the session cookie to the banking site and the malicious web site could read out confidential information from it. The Same Origin Policy prevents these cross-site requests.

Of course, the easier solution would be that the browsers just do not transmit cookies when a web site is accessed through JavaScript. But unfortunately, this is just not the way it is.

Why is it necessary to circumvent it?
-------------------------------------

Technologies like AJAX have spread over the Internet during the last years and have made it usual to load data in the background using JavaScript. More and more services are offered in the web that you can embed in your own home page. Imagine for example that you want to automatically translate a text that your user typed on your web page to another language using the Google Translation AJAX API. AJAX is XML over JavaScript, so the JavaScript would have to read XML data from the Google Server. This is not possible due to the Same Origin Policy. (Note: Google probably actually uses another approach similar to ajax-proxy.)

The only proper way around this is to configure a proxy on one’s own server that reads the data from Google on the server side and then sends it to the client. This way, it looks to the browser as if the content came from the web site itself, so the Same Origin Policy does not apply. As your proxy does not know the cookies that your browser has stored for the Google site, this is not a security risk. But it means that everyone using your JavaScript API has to install a server-side proxy on their web page, which is some work and not possible on every server.

ajax-proxy
==========

How does ajax-proxy work?
-------------------------

There is one exception from the Same Origin Policy: JavaScript source files. You can embed scripts lying on a remote server in your web page using <script> tags without any cross-site restrictions applying. This is not a security hole as browsers do not send cookies to embedded JavaScript files.

ajax-proxy is a web application that runs on a server and from there connects to the web sites you want to read XML files from, similar like a proxy. But instead of sending the XML files to the browser directly, it dynamically creates JavaScript code that a web page can embed using <script> tags. This JavaScript code is executed by the browser and creates the XML objects you originally wanted to receive.

Take this simlified example as a better explanation. You want to access the XML file http://example.com/example.xml from your web page which runs on http://example.org/ (notice the different TLD), but the Same Origin Policy prevents you from doing so. Now you install ajax-proxy on http://example.org/ajax-proxy and use that instead on your web page:

```html
<script type="text/javascript" src="http://example.org/ajax-proxy?url=http://example.com/example.xml"></script>
```

Now ajax-proxy creates JavaScript code looking this way (this is only an example, the JavaScript code will actually look quite different):

```html
ajaxProxyCallback('<xml><this-is-the-content /><of-the file="http://example.com/example.xml" /></xml>');
```

The only thing you would have to do now is implement the ajaxProxyCallback function on your web page to receive the XML data (which you actually don’t have to do yourself, as the http-proxy JavaScript library does it for you). The great advantage of this approach is that ajax-proxy can be installed on any host you like, it is not restricted to the server your web page runs on. Theoretically, one running instance would suffice for the whole Internet. It is now the responsibility of the one who creates a JavaScript library or of a third party to install the proxy, not of the one who uses it.

ajax-proxy comes with a JavaScript library that implements the [XMLHttpRequest] (http://www.w3.org/TR/XMLHttpRequest/) interface, which is usually used by JavaScript applications to do AJAX requests. Using this, you can use ajax-proxy the exact same way as you would normally do AJAX, the only thing you have to change in your existing web application is to use the AjaxProxyXMLHttpRequest class instead of the XMLHttpRequest class. Everything else, the creation of the `<script>` tags and the implementation of the callback functions, is automatically done by the ajax-proxy JavaScript library.

Isn’t this an insecure hack?
----------------------------

See the page about [Security](Security) for this.