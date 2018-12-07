1、resort the protocols in server selected protocols for http2 negotiating, the server can disable the upgrade for http2.
modify class ALPNServerConnection

` List<String> sortedProtocols = new LinkedList<String>();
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
        }`


2、this this test.
