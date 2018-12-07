1、resort the protocols in server selected protocols for http2 negotiating, the server can disable the upgrade for http2.
modify class ALPNServerConnection

```
 List<String> sortedProtocols = new LinkedList<String>();
        Iterator<String> it = serverProtocols.iterator();
        while (it.hasNext())
        {
            String pro = it.next();
            if (pro.equalsIgnoreCase("h2") || pro.equalsIgnoreCase("h2c"))
            {
                ((LinkedList<String>) sortedProtocols).addLast(pro);
            }
            else
            {
                ((LinkedList<String>) sortedProtocols).addFirst(pro);
            }
        }
        // RFC 7301 states that the server picks the protocol
        // that it prefers that is also supported by the client.
        for (String serverProtocol : sortedProtocols)
        {
            if (clientProtocols.contains(serverProtocol))
            {
                ConnectionFactory factory = getConnector().getConnectionFactory(serverProtocol);
                if (factory instanceof CipherDiscriminator && !((CipherDiscriminator)factory).isAcceptable(serverProtocol, tlsProtocol, tlsCipher))
                {
                    if (LOG.isDebugEnabled())
                        LOG.debug("Protocol {} not acceptable to {} for {}/{} on {}", serverProtocol, factory, tlsProtocol, tlsCipher, getEndPoint());
                    continue;
                }

                negotiated = serverProtocol;
                break;
            }
        }
```

2、this this test.
```
./nghttp -vnu https://127.0.0.1:8443
[  0.014] Connected
[WARNING] Certificate verification failed: certificate has expired
The negotiated protocol: h2
[  0.289] send SETTINGS frame <length=12, flags=0x00, stream_id=0>
          (niv=2)
          [SETTINGS_MAX_CONCURRENT_STREAMS(0x03):100]
          [SETTINGS_INITIAL_WINDOW_SIZE(0x04):65535]
[  0.289] send PRIORITY frame <length=5, flags=0x00, stream_id=3>
          (dep_stream_id=0, weight=201, exclusive=0)
[  0.289] send PRIORITY frame <length=5, flags=0x00, stream_id=5>
          (dep_stream_id=0, weight=101, exclusive=0)
[  0.289] send PRIORITY frame <length=5, flags=0x00, stream_id=7>
          (dep_stream_id=0, weight=1, exclusive=0)
[  0.290] send PRIORITY frame <length=5, flags=0x00, stream_id=9>
          (dep_stream_id=7, weight=1, exclusive=0)
[  0.290] send PRIORITY frame <length=5, flags=0x00, stream_id=11>
          (dep_stream_id=3, weight=1, exclusive=0)
[  0.290] send HEADERS frame <length=38, flags=0x25, stream_id=13>
          ; END_STREAM | END_HEADERS | PRIORITY
          (padlen=0, dep_stream_id=11, weight=16, exclusive=0)
          ; Open new stream
          :method: GET
          :path: /
          :scheme: https
          :authority: 127.0.0.1:8443
          accept: */*
          accept-encoding: gzip, deflate
          user-agent: nghttp2/1.32.0
[  0.300] recv SETTINGS frame <length=24, flags=0x00, stream_id=0>
          (niv=4)
          [SETTINGS_HEADER_TABLE_SIZE(0x01):4096]
          [SETTINGS_MAX_CONCURRENT_STREAMS(0x03):128]
          [SETTINGS_INITIAL_WINDOW_SIZE(0x04):524288]
          [SETTINGS_MAX_HEADER_LIST_SIZE(0x06):8192]
[  0.300] recv WINDOW_UPDATE frame <length=4, flags=0x00, stream_id=0>
          (window_size_increment=983041)
[  0.301] send SETTINGS frame <length=0, flags=0x01, stream_id=0>
          ; ACK
          (niv=0)
[  0.308] recv SETTINGS frame <length=0, flags=0x01, stream_id=0>
          ; ACK
          (niv=0)
[  0.362] recv (stream_id=13) :status: 200
[  0.362] recv (stream_id=13) server: Jetty(9.4.10.v20180503)
[  0.363] recv (stream_id=13) last-modified: Fri, 07 Dec 2018 05:52:40 GMT
[  0.363] recv (stream_id=13) content-length: 2725
[  0.363] recv (stream_id=13) content-type: text/html
[  0.363] recv (stream_id=13) accept-ranges: bytes
[  0.364] recv HEADERS frame <length=67, flags=0x04, stream_id=13>
          ; END_HEADERS
          (padlen=0)
          ; First response header
[  0.366] recv DATA frame <length=2725, flags=0x01, stream_id=13>
          ; END_STREAM
[  0.366] send GOAWAY frame <length=8, flags=0x00, stream_id=0>
          (last_stream_id=0, error_code=NO_ERROR(0x00), opaque_data(0)=[])
```

for curl supported http2, the client offer h2 and http1.1, jetty server chooses the http1.1 first.
```
curl --http2 https://127.0.0.1:8443 -vk
* Rebuilt URL to: https://127.0.0.1:8443/
*   Trying 127.0.0.1...
* Connected to 127.0.0.1 (127.0.0.1) port 8443 (#0)
* ALPN, offering h2
* ALPN, offering http/1.1
* Cipher selection: ALL:!EXPORT:!EXPORT40:!EXPORT56:!aNULL:!LOW:!RC4:@STRENGTH
* successfully set certificate verify locations:
*   CAfile: /etc/ssl/certs/ca-certificates.crt
  CApath: none
* TLSv1.2 (OUT), TLS header, Certificate Status (22):
* TLSv1.2 (OUT), TLS handshake, Client hello (1):
* TLSv1.2 (IN), TLS handshake, Server hello (2):
* TLSv1.2 (IN), TLS handshake, Certificate (11):
* TLSv1.2 (IN), TLS handshake, Server key exchange (12):
* TLSv1.2 (IN), TLS handshake, Server finished (14):
* TLSv1.2 (OUT), TLS handshake, Client key exchange (16):
* TLSv1.2 (OUT), TLS change cipher, Client hello (1):
* TLSv1.2 (OUT), TLS handshake, Finished (20):
* TLSv1.2 (IN), TLS change cipher, Client hello (1):
* TLSv1.2 (IN), TLS handshake, Finished (20):
* SSL connection using TLSv1.2 / ECDHE-RSA-AES128-GCM-SHA256
* ALPN, server accepted to use http/1.1
* Server certificate:
*  subject: C=Unknown; ST=Unknown; L=Unknown; O=Mort Bay Consulting Pty. Ltd.; OU=Jetty; CN=jetty.eclipse.org
*  start date: May 20 11:38:03 2015 GMT
*  expire date: Aug 18 11:38:03 2015 GMT
*  issuer: C=Unknown; ST=Unknown; L=Unknown; O=Mort Bay Consulting Pty. Ltd.; OU=Jetty; CN=jetty.eclipse.org
*  SSL certificate verify result: self signed certificate (18), continuing anyway.
> GET / HTTP/1.1
> Host: 127.0.0.1:8443
> User-Agent: curl/7.48.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Last-Modified: Fri, 07 Dec 2018 05:52:40 GMT
< Content-Type: text/html
< Accept-Ranges: bytes
< Content-Length: 2725
< Server: Jetty(9.4.10.v20180503)
< 
<html xmlns=\ "http://www.w3.org/1999/xhtml\" xml:lang=\"en\">
<head>
<META http-equiv="Pragma" content="no-cache">
<META http-equiv="Cache-Control" content="no-cache,no-store">
<META HTTP-EQUIV="Content-Script-Type" CONTENT="text/javascript">
<title>Welcome to Jetty-9</title>
<style type="text/css" title="jetty">
@import url(jetty.css);
</style>
</head>
<body>

  <div id="header"></div>

  <div id="content">
    <h1>Welcome to Jetty 9</h1>

    <p>
      The Jetty project is a 100% Java <a
        href="http://en.wikipedia.org/wiki/Java_Servlet">Servlet</a>
      Container which supports asynchronous server and client
      implementations of the <a href="http://en.wikipedia.org/wiki/HTTP">HTTP</a>,
      <a href="http://en.wikipedia.org/wiki/WebSocket">Websocket</a> and <a
        href="http://en.wikipedia.org/wiki/HTTP/2">HTTP/2</a> protocols. The
      project is 100% <a href="http://en.wikipedia.org/wiki/Open_source">Open Source</a> and hosted by the <a href="http://www.eclipse.org">Eclipse Foundation</a> at <a href="http://www.eclipse.org/jetty/">http://www.eclipse.org/jetty</a>.
    </p>
  </div>

  <div id="links">
    <table>
      <tr>
        <td>
          <h2>examples ...</h2>
          <ul>
            <li><a href="/test/">Test Jetty Webapp</a></li>
            <li><a href="/async-rest/">Async Rest</a></li>
            <li><a href="/test-jaas/">JAAS Test</a></li>
            <li><a href="/test-jndi/">JNDI Test</a></li>
            <li><a href="/test-spec/">Servlet 3.1 Test</a></li>
            <li><a href="/oldContextPath/">Redirected Context</a></li>
          </ul>
        </td>
        <td>
          <h2>information ...</h2>
          <ul>
            <li><a href="http://www.eclipse.org/jetty/">Jetty Homepage</a></li>
            <li><a href="http://www.eclipse.org/jetty/documentation/current">Jetty Documentation</a> (<a href="/doc/">local</a>)</li>
            <li><a href="/proxy/current/">Javadoc</a> (via transparent proxy)</li>
            <li><a
              href="http://www.eclipse.org/jetty/powered">Jetty Powered</a></li>
          </ul>
        </td>
        <td>
          <h2>getting&nbsp;help ...</h2>
          <ul>
            <li><a href="http://www.eclipse.org/jetty/mailinglists.php">Mailing lists @ eclipse</a></li>
            <li><a href="http://www.webtide.com/advice/">Developer Advice</a></li>
            <li><a href="http://www.webtide.com/development">Custom Development</a></li>
            <li><a href="http://www.webtide.com/support">Production support</a></li>
          </ul>
        </td>
      </tr>
    </table>
  </div>

  <div id='blog'>
    <h1>Jetty Blog</h1>
    <iframe src="https://webtide.com/blog.jsp" />
  </div>
</body>
</html>
* Connection #0 to host 127.0.0.1 left intact

```