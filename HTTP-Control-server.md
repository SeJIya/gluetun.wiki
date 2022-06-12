
## OpenVPN
The HTTP control server allows to modify the state of OpenVPN, which is the subprocess responsible for your VPN connection.

* HTTP GET to `/v1/openvpn/status` to obtain the current status of Openvpn, such as `{"status":"running"}`
* HTTP PUT to `/v1/openvpn/status` with a body `{"status":"running"}` to start Openvpn
* HTTP PUT to `/v1/openvpn/status` with a body `{"status":"stopped"}` to stop Openvpn
* HTTP GET to `/v1/openvpn/portforwarded` to obtain the port forwarded such as `{"port":5914}`
* HTTP GET to `/v1/openvpn/settings` to obtain the settings used by Openvpn in a JSON format
* HTTP GET to `/v1/openvpn/servers` to obtain the all server allowed for VPN provider
    
    response:
    ```json
    [
        {
            "vpn": "openvpn",
            "country": "Albania",
            "region": "Tirana",
            "city": "Tirana",
            "hostname": "al2-auto-udp.ptoserver.com",
            "udp": true,
            "ips": [
                "31.171.153.71"
            ]
        },
        {
            "vpn": "openvpn",
            "country": "Australia",
            "region": "New South Wales",
            "city": "Sydney",
            "hostname": "ausd2-auto-udp.ptoserver.com",
            "udp": true,
            "ips": [
                "103.76.165.56"
            ]
        }
    ]
    ```
* HTTP PUT to `/v1/openvpn/settings/server` with a body to pick server and connect to it
    
    body:
    ```json
    {
        "vpn": "openvpn",
        "country": "Australia",
        "region": "New South Wales",
        "city": "Sydney",
        "hostname": "ausd2-auto-udp.ptoserver.com",
        "udp": true,
        "ips": [
            "103.76.165.56"
        ]
    }
    ```
