# Find Your Server's IP Address

Clients need to know your server's IP address to connect to the stream. This page explains how to find it on your system.

## What is an IP Address?

An IP address is a unique number that identifies your computer on the network. It looks like: `192.168.1.100`

**Local IP vs Public IP:**
- **Local IP** (192.168.x.x or 10.0.x.x) - used on your home/office network
- **Public IP** (varies) - used for internet access

For local network streaming, you need your **local IP address**.

## Windows

### Method 1: Command Prompt (Easiest)

1. Press **Windows Key + R**
2. Type `cmd` and press Enter
3. Type the following command:
   ```
   ipconfig
   ```
4. Look for **"IPv4 Address"** - this is your local IP
5. It will look like: `192.168.1.100` or `10.0.0.50`

### Example Output
```
Ethernet adapter Local Area Connection:
   Connection-specific DNS Suffix: local
   IPv4 Address. . . . . . . . . . : 192.168.1.100
   Subnet Mask . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . : 192.168.1.1
```

Your IP is `192.168.1.100` in this example.

### Method 2: Settings GUI

1. Open **Settings** → **Network & Internet**
2. Click **WiFi** or **Ethernet** depending on your connection
3. Click **Advanced Options**
4. Find **IPv4 Address** listed there

## macOS

### Method 1: Terminal (Fastest)

1. Open **Terminal** (Applications → Utilities → Terminal)
2. Type:
   ```
   ifconfig | grep "inet "
   ```
3. Look for your IP address (usually under `en0` or `en1`)
4. It will look like: `192.168.1.100`

### Method 2: System Settings

1. Open **System Settings**
2. Click **Network** in the sidebar
3. Click your active connection (WiFi or Ethernet)
4. Your IP address is listed as "IP Address"

## Linux

### Method 1: Terminal (Fastest)

1. Open a terminal
2. Type:
   ```
   hostname -I
   ```
3. Your IP address will be displayed
4. It will look like: `192.168.1.100`

### Method 2: Using ifconfig

1. Open a terminal
2. Type:
   ```
   ifconfig
   ```
3. Look for **"inet addr"** or **"inet"** - this is your IP

## Finding the Server IP from a Client Computer

If you need to find the server's IP from a different computer:

### Windows
```
ping servername
```
(Replace "servername" with your server computer's name)

### macOS / Linux
```
arp -a | grep servername
ping servername
```

## Common IP Address Ranges

Most home networks use one of these IP ranges:

| Range | Common Usage |
|-------|--------------|
| 192.168.1.x | Home WiFi networks |
| 192.168.0.x | Some home networks |
| 10.0.0.x | Corporate networks |
| 172.16.x.x | Some networks |

If your IP starts with 192.168 or 10.0, you're on a local network.

## Using Your IP for Streaming

Once you have your server's IP address, use it in the stream URL:

**For HTTP:**
```
http://192.168.1.100:8080
```

**For RTSP:**
```
rtsp://192.168.1.100:5554
```

Replace `192.168.1.100` with your actual IP address.

## Troubleshooting

### IP Address Keeps Changing
- Your server may have a dynamic IP (changes on restart)
- Ask your network admin to assign a static IP
- Or configure DHCP reservation on your router

### Can't Find IP Address
- Check you're using the correct command for your OS
- Ensure your computer is connected to the network
- Try restarting your computer and trying again

## Next Steps

Now that you have the IP address, head to [Connect Client](client-connect.md) to set up playback from another computer.
