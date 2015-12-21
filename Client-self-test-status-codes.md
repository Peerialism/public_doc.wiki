1000 <a name="1000"></a> `EVERYTHING_FINE_AND_OK` Test passed

1001 <a name="1001"></a> `AUTO_UPDATE_DISABLED_IN_CONFIG` Auto update is disabled in the client configuration, no update check is performed.

1002 <a name="1002"></a> `AUTO_UPDATE_DISABLED_DEVELOPER_VERSION` Auto update is disabled in since client is running in develop mode.

1003 <a name="1003"></a> `AUTO_UPDATE_NOT_STARTED`Auto update has been disabled in hive.config

1004 <a name="1004"></a> `AUTO_UPDATE_FAILED`Auto updated failed unexpectedly, check Hive Client logs for reasons

1011 <a name="1011"></a> `DNS_SERVICES_LOOKUP_FAILED` Could not resolve the domain name api.hivestreaming.com

1012 <a name="1012"></a> `DNS_IP_LOOKUP_FAILED` Could not resolve the domain name ip.hivestreaming.com

1013 <a name="1013"></a> `DNS_SERVICES_LOOKUP_FAILED_USING_PROXY` Could not resolve the domain name api.hivestreaming.com. The client is using proxy so this may not be a problem if the proxy can resolve the domain name.

1014 <a name="1014"></a> `DNS_IP_LOOKUP_FAILED_USING_PROXY` Could not resolve the domain name ip.hivestreaming.com. The client is using proxy so this may not be a problem if the proxy can resolve the domain name.

1021 <a name="1021"></a> `HDH_FAILED_WITH_UNEXPECTED_RESPONSE_CODE` Hive Desktop Helper returned an unexpected status code. This may be due to a mismatch in the security token or a antivirus/personal firewall intercepting the request.

1022 <a name="1022"></a> `HDH_FAILED_WITH_EXCEPTION` Could not contact Hive Desktop Helper

1023 <a name="1023"></a> `HDH_FAILED` Could not contact Hive Desktop Helper

1024 <a name="1024"></a> `HDH_UNSUPPORTED_OS` Hive Desktop Helper is only available on Windows operating systems

1025 <a name="1025"></a> `HDH_NOT_NEEDED_USER_MODE` Hive Desktop Helper is only active when running the client as a service

1031 <a name="1031"></a> `HIVE_SERVICES_STATUS_UNEXPECTED_RESPONSE_CODE` The Hive Services returned an unexpected HTTP error code, check Hive Clients logs for details

1032 <a name="1032"></a> `HIVE_SERVICES_STATUS_MISSING_CONTENT_LENGTH`The response from the api call did not contain required content length header. 

1033 <a name="1033"></a> `HIVE_SERVICES_STATUS_UNEXPECTED_CONTENT_LENGTH`Client received a response with an unexpected content length from the api. 

1034 <a name="1034"></a> `HIVE_SERVICES_EXCEPTION`Client got an exception while connecting to the api service. 

1041 <a name="1041"></a> `HTTP_STATUS_UNEXPECTED_RESPONSE_CODE` The client did not receive a 200 OK status code for the url http://ip.hivestreaming.com/ip

1042 <a name="1042"></a> `HTTP_STATUS_EXCEPTION` The client got an exception while trying to get the url http://ip.hivestreaming.com/ip

1043 <a name="1043"></a> `HTTP_STATUS_USING_PROXY` Client could reach the backend using a proxy.

1051 <a name="1051"></a> `HTTPS_STATUS_UNEXPECTED_RESPONSE_CODE` The client did not receive a 200 OK status code for the url https://ip.hivestreaming.com/ip

1052 <a name="1052"></a> `HTTPS_STATUS_EXCEPTION` The client got an exception while trying to get the url https://ip.hivestreaming.com/ip

1053 <a name="1053"></a> `HTTP_STATUS_USING_PROXY` Client could reach the backend using a proxy.

1061 <a name="1061"></a> `HTTPS_SUPPORT_STATUS_DISABLED_BY_CONFIG` Local HTTPS support is disabled in the client's hive.config.

1062 <a name="1062"></a> `HTTPS_SUPPORT_STATUS_FAILED_TO_ENABLE` Could not start local HTTPS support.

1063 <a name="1063"></a> `HTTPS_SUPPORT_NOT_SUPPORTED`The client could not load certificate for SSL player port. 

1071 <a name="1071"></a> `NET_STATUS_EXCEPTION_WHILE_GETTING_IPS` Could not get client local IP's

1072 <a name="1072"></a> `NET_STATUS_NO_NICS_FOUND` Could not get list of network interfaces

1073 <a name="1073"></a> `NET_STATUS_NO_ONLINE_NICS` No network interfaces are considered online

1081 <a name="1081"></a> `LOCAL_CONNECT_STATUS_UNEXPECTED_RESPONSE_CODE_HTTP` The client could not connect back to itself on the player port.

1082 <a name="1082"></a> `LOCAL_CONNECT_STATUS_EXCEPTION_HTTP` The client could not connect back to itself on the player port.

1083 <a name="1083"></a> `LOCAL_CONNECT_STATUS_UNEXPECTED_RESPONSE_CODE_HTTPS` The client could not connect back to itself on the SSL player port.

1084 <a name="1084"></a> `LOCAL_CONNECT_STATUS_EXCEPTION_HTTPS` The client could not connect back to itself on the SSL player port.

1085 <a name="1085"></a> `LOCAL_CONNECT_STATUS_CERT_WARNING` The client got an SSL warning when trying to connect back to itself (MITM).

1086 <a name="1086"></a> `LOCAL_CONNECT_STATUS_EXPECTED_CERT_WARNING` The client got an expected SSL warning when trying to connect back to itself. May or may not indicate a problem.

1091 <a name="1091"></a> `P2P_SELF_STATUS_NO_P2P_ADDRESS` The client was not able to acquire a P2P address.

1092 <a name="1092"></a> `P2P_SELF_STATUS_NO_PUBLIC_IP` The client could not detect it's public ip.

1093 <a name="1093"></a> `P2P_SELF_STATUS_NO_SELF_TEST_SERVER` The P2P Self Test server is not available. This is not an indicator of a real error

1094 <a name="1094"></a> `P2P_SELF_STATUS_NO_PEERS_IN_LAN` There were no other clients detected in the LAN to perform a P2P test against.

1095 <a name="1095"></a> `P2P_SELF_STATUS_COULD_NOT_TALK_TO_ANY_PEERS` The client could not talk to any other clients on the LAN. If you know that there are other client online on the same network this _may_ indicate an error.

1096 <a name="1096"></a> `P2P_SELF_STATUS_FAILED_ON_EXCEPTION` P2P Self Test failed due to an exception, check Hive Client logs for details

1101 <a name="1101"></a> `PORTS_STATUS_PLAYER_PORT_FAILED` The client could not bind the player port.

1102 <a name="1102"></a> `PORTS_STATUS_PLAYER_PORT_SSL_FAILED` The client could not bind the SSL player port.

1103 <a name="1103"></a> `PORTS_STATUS_MONITOR_PORT_FAILED` The client could not bind the monitor port.

1104 <a name="1104"></a> `PORTS_STATUS_UDP_BROADCAST_FAILED` The client oculd not bind the UDP broadcasting port.

1111 <a name="1111"></a> `RC_STATUS_NOT_STARTED` RC client was not started.

1112 <a name="1112"></a> `RC_STATUS_CONNECTING` RC client is trying to connect.

1113 <a name="1113"></a> `RC_STATUS_SERVER_UNREACHABLE` RC client could not reach server.

1114 <a name="1114"></a> `RC_STATUS_UNKNOWN_STATE`Could not get the state of the rc connection. 

1115 <a name="1115"></a> `RC_DISABLED` RC was disabled by client configuration.

1121 <a name="1121"></a> `LIGHT_STATUS_NOT_STARTED` The Light Client hasn't started yet (takes some minutes). Try again after some minutes

1122 <a name="1122"></a> `LIGHT_STATUS_NO_PING_YET` The Light Client hasn't sent first ping yet (takes some minutes). Try again after some minutes

1123 <a name="1123"></a> `LIGHT_STATUS_USING_MESMERIZER` Light Client is working correctly and is using Mesmerizer pings (deprecated)

1124 <a name="1124"></a> `LIGHT_STATUS_USING_HTTPS` Light Client is working correctly and is using HTTPS pings

1125 <a name="1125"></a> `LIGHT_STATUS_MESMERIZER_FAILED` Light Client Pings via Mesmerizer failed, check Hive Client logs for details

1126 <a name="1126"></a> `LIGHT_PING_FAILED` Light Client Pings failed, check Hive Client logs for details

1127 <a name="1127"></a> `LIGHT_UNKNOWN_PING_TYPE` Light Client Pings failed due to misconfiguration, check Hive Client logs or hive.config for details

1131 <a name="1131"></a> `REMOTECONF_STATUS_DISABLED` Automatic client configuration updates is disabled in the configuration.

1132 <a name="1132"></a> `REMOTECONF_STATUS_RECENTLY_UPDATED` Automatic client configuration update held off due to recently updated configuration.

1133 <a name="1133"></a> `REMOTECONF_FAILED` Could not check and/or update client configuration.

1134 <a name="1134"></a> `REMOTECONF_NOT_RUN`Client has not yet tried to get the config

1141 <a name="1141"></a> `RE_STATUS_DISABLED` RE is not enabled in the client configuration.

1142 <a name="1142"></a> `RE_STATUS_NOT_CONNECTED` RE is not (yet) connected.

1151 <a name="1151"></a> `P2PSOCKET_NOT_FINISHED` P2P library not finished initializing.

1161 <a name="1161"></a> `P2PNET_NO_GUID` Client was not able to acquire a P2P address.