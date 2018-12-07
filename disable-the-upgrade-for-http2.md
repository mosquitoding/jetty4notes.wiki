1、resort the protocols in server selected protocols for http2 negotiating, the server can disable the upgrade for http2.
modify class ALPNServerConnection

` List<String> sortedProtocols = new LinkedList<String>();`
        `Iterator<String> it = serverProtocols.iterator();`
        `while (it.hasNext())`
        `{`
            `String pro = it.next();`
            `if (pro.equalsIgnoreCase("h2") || pro.equalsIgnoreCase("h2c"))`
            `{`
                `((LinkedList<String>) sortedProtocols).addLast(pro);`
            `}`
            `else`
            `{`
                `((LinkedList<String>) sortedProtocols).addFirst(pro);`
            `}`
        `}`
        `// RFC 7301 states that the server picks the protocol`
        `// that it prefers that is also supported by the client.`
        `for (String serverProtocol : sortedProtocols)`
        `{`
            `if (clientProtocols.contains(serverProtocol))`
            `{`
                `ConnectionFactory factory = getConnector().getConnectionFactory(serverProtocol);`
                `if (factory instanceof CipherDiscriminator && !((CipherDiscriminator)factory).isAcceptable(serverProtocol, tlsProtocol, tlsCipher))`
                `{`
                    `if (LOG.isDebugEnabled())`
                        `LOG.debug("Protocol {} not acceptable to {} for {}/{} on {}", serverProtocol, factory, tlsProtocol, tlsCipher, getEndPoint());`
                    `continue;`
                `}`

                `negotiated = serverProtocol;`
                `break;`
            `}`
        `}`

2、this this test.

`root@ubuntu:/home/djw/http2/nghttp2-1.32.0/src# ./nghttp -vnu https://127.0.0.1:8443`
`[  0.014] Connected`
`[WARNING] Certificate verification failed: certificate has expired`
`The negotiated protocol: h2`
`[  0.289] send SETTINGS frame <length=12, flags=0x00, stream_id=0>`
          `(niv=2)`
          `[SETTINGS_MAX_CONCURRENT_STREAMS(0x03):100]`
          `[SETTINGS_INITIAL_WINDOW_SIZE(0x04):65535]`
`[  0.289] send PRIORITY frame <length=5, flags=0x00, stream_id=3>`
          `(dep_stream_id=0, weight=201, exclusive=0)`
`[  0.289] send PRIORITY frame <length=5, flags=0x00, stream_id=5>`
          `(dep_stream_id=0, weight=101, exclusive=0)`
`[  0.289] send PRIORITY frame <length=5, flags=0x00, stream_id=7>`
          `(dep_stream_id=0, weight=1, exclusive=0)`
`[  0.290] send PRIORITY frame <length=5, flags=0x00, stream_id=9>`
          `(dep_stream_id=7, weight=1, exclusive=0)`
`[  0.290] send PRIORITY frame <length=5, flags=0x00, stream_id=11>`
          `(dep_stream_id=3, weight=1, exclusive=0)`
`[  0.290] send HEADERS frame <length=38, flags=0x25, stream_id=13>`
          `; END_STREAM | END_HEADERS | PRIORITY`
          `(padlen=0, dep_stream_id=11, weight=16, exclusive=0)`
          `; Open new stream`
          `:method: GET`
          `:path: /`
          `:scheme: https`
          `:authority: 127.0.0.1:8443`
          `accept: */*`
          `accept-encoding: gzip, deflate`
          `user-agent: nghttp2/1.32.0`
`[  0.300] recv SETTINGS frame <length=24, flags=0x00, stream_id=0>`
          `(niv=4)`
          `[SETTINGS_HEADER_TABLE_SIZE(0x01):4096]`
          `[SETTINGS_MAX_CONCURRENT_STREAMS(0x03):128]`
          `[SETTINGS_INITIAL_WINDOW_SIZE(0x04):524288]`
          `[SETTINGS_MAX_HEADER_LIST_SIZE(0x06):8192]`
`[  0.300] recv WINDOW_UPDATE frame <length=4, flags=0x00, stream_id=0>`
          `(window_size_increment=983041)`
`[  0.301] send SETTINGS frame <length=0, flags=0x01, stream_id=0>`
          `; ACK`
          `(niv=0)`
`[  0.308] recv SETTINGS frame <length=0, flags=0x01, stream_id=0>`
          `; ACK`
          `(niv=0)`
`[  0.362] recv (stream_id=13) :status: 200`
`[  0.362] recv (stream_id=13) server: Jetty(9.4.10.v20180503)`
`[  0.363] recv (stream_id=13) last-modified: Fri, 07 Dec 2018 05:52:40 GMT`
`[  0.363] recv (stream_id=13) content-length: 2725`
`[  0.363] recv (stream_id=13) content-type: text/html`
`[  0.363] recv (stream_id=13) accept-ranges: bytes`
`[  0.364] recv HEADERS frame <length=67, flags=0x04, stream_id=13>`
          `; END_HEADERS`
          `(padlen=0)`
          `; First response header`
`[  0.366] recv DATA frame <length=2725, flags=0x01, stream_id=13>`
          `; END_STREAM`
`[  0.366] send GOAWAY frame <length=8, flags=0x00, stream_id=0>`
          `(last_stream_id=0, error_code=NO_ERROR(0x00), opaque_data(0)=[])`
`root@ubuntu:/home/djw/http2/nghttp2-1.32.0/src# `
