# Connect from a Client

This page covers how to connect to a stream from another computer (the client).

## Overview

The client is any computer that wants to **watch** the stream being broadcast by the server.

![Open Network Stream](../../images/NetworkURL.png)

## Prerequisites

Before connecting:
- Server computer must have VLC open and actively streaming
- You must know the server's IP address and port
- Both computers must be on the same network (or have internet access for remote streaming)

## Step 1: Open VLC on the Client Computer

Launch VLC Media Player on the computer that will receive/watch the stream.

## Step 2: Access the Network Stream Option

1. Click the **Media** menu at the top
2. Select **Open Network Stream** (sometimes labeled "Open Location" or "Open URL")

**Alternative:** You may see:
- **File** → **Open Network**
- **File** → **Open Location**
- **Media** → **Open as Streams**

Different VLC versions use different menu names.

## Step 3: Enter the Stream URL

In the dialog box that appears, enter the stream address:

**For HTTP Streaming:**
```
http://192.168.1.100:8080
```

**For RTSP Streaming:**
```
rtsp://192.168.1.100:5554
```

**For UDP Streaming:**
```
udp://@192.168.1.100:5004
```

Replace:
- `192.168.1.100` with your server's actual IP address
- `8080`, `5554`, or `5004` with the port you configured on the server

## Step 4: Connect and Play

1. Enter the URL
2. Click **Play** or **Open**
3. VLC will attempt to connect to the stream
4. If successful, playback should start automatically!

## Example Scenarios

### Scenario 1: Simple Home Network

```
Server IP: 192.168.1.150
Protocol: HTTP
Port: 8080
Client URL: http://192.168.1.150:8080
```

### Scenario 2: RTSP Stream on Custom Port

```
Server IP: 192.168.1.50
Protocol: RTSP
Port: 5554
Client URL: rtsp://192.168.1.50:5554
```

### Scenario 3: Multiple Clients

Multiple computers can watch the same stream simultaneously:
- Client 1: `http://192.168.1.100:8080`
- Client 2: `http://192.168.1.100:8080`
- Client 3: `http://192.168.1.100:8080`

All using the same server address!

## Playback Controls

Once connected, use standard VLC controls:

| Control | Action |
|---------|--------|
| Spacebar | Play/Pause |
| F | Fullscreen |
| ← → | Rewind/Forward (if seeking is supported) |
| ↑ ↓ | Volume |
| M | Mute |
| Esc | Exit Fullscreen |

## Troubleshooting Connection Issues

### "Unable to Open URL" or "Connection Refused"

**Possible causes:**
1. Server IP address is incorrect
2. Server is not currently streaming (check server computer)
3. Port number doesn't match server configuration
4. Firewall is blocking the connection

**Solutions:**
- Verify the IP address with the server administrator
- Confirm VLC is open and streaming on the server
- Ask server admin to confirm the port number
- Temporarily disable firewall and try again

### "Connection Timed Out"

**Possible causes:**
1. Server computer is offline
2. Network connectivity issue
3. Server at different network location

**Solutions:**
- Ping the server: `ping 192.168.1.100` (replace with server IP)
- Check both computers are on same network
- Try restarting both VLC and network connection

### Stream Buffers or Freezes

**Possible causes:**
1. Network bandwidth insufficient
2. WiFi signal weak
3. Server overloaded with connections

**Solutions:**
- Move closer to WiFi router
- Switch to wired Ethernet connection
- Close other bandwidth-consuming apps
- Reduce video quality on server (if option available)

### "Port Already in Use"

This error occurs on the **server** side, not client. See the server setup troubleshooting.

## Next Steps

- If you're having issues, check the [Troubleshooting](../troubleshooting.md) page
- For more configuration options, see [Additional Resources](../resources.md)
