<!--# Troubleshooting

Common issues and solutions when setting up VLC network streaming.

## General Network Issues

### "Cannot Connect to Stream"

**What it means:** The client cannot reach the server.

**Check list:**
- [ ] Server's IP address is correct
- [ ] Server computer is turned on
- [ ] VLC on server is open and streaming
- [ ] Both computers are on the same network
- [ ] Port number matches what server is using

**Try this:**
1. On the client computer, open a terminal
2. Run: `ping SERVER_IP` (replace with server's actual IP)
3. If you get a response, network connectivity is OK
4. If no response, network connection issue

### "Connection Refused" or "Connection Reset"

**What it means:** Connection reached the server, but it refused the connection.

**Solutions:**
- Server may have stopped streaming - restart VLC on server
- Wrong port number - verify port matches server configuration
- Firewall is blocking - see Firewall section below

### "Connection Timed Out"

**What it means:** Request took too long to respond.

**Solutions:**
- Server computer may be offline
- Network is too slow or unstable
- Too many hops between client and server
- Try pinging the server first: `ping SERVER_IP`

## Firewall Issues

### Windows Firewall

**Error:** Connection blocked by firewall

**Solution:**

1. Open **Windows Defender Firewall**
   - Settings → Privacy & Security → Windows Defender Firewall
2. Click **"Allow an app through firewall"**
3. Find **VLC media player** in the list
4. Check both **Private** and **Public** boxes
5. Click **OK**
6. Restart VLC and try streaming again

### macOS Firewall

**Error:** Connection blocked by firewall

**Solution:**

1. Open **System Settings** → **Security & Privacy**
2. Click **Firewall** in the left sidebar
3. Click **Firewall Options...**
4. Click **+** button and add VLC from Applications folder
5. Click **OK**
6. Restart VLC and try streaming again

### Linux Firewall (UFW)

**Solution:**

```bash
# Allow port 8080 for HTTP
sudo ufw allow 8080

# Allow port 5554 for RTSP
sudo ufw allow 5554

# Reload firewall
sudo ufw reload
```

### Third-Party Firewall

If using antivirus software with firewall:
1. Open the firewall settings
2. Create a rule allowing VLC
3. Specify the port(s) you're using
4. Restart VLC

## Performance Issues

### Stream Buffers or Freezes

**Causes:**
- Network bandwidth insufficient
- WiFi signal weak
- Too many clients connected
- Server computer overloaded

**Solutions:**
- Move WiFi device closer to router
- Switch to wired Ethernet connection
- Reduce bitrate on server (if available)
- Disconnect unnecessary clients
- Close other applications using bandwidth

### Audio Plays but No Video

**Causes:**
- Video codec not supported
- Network losing video packets
- Transcoding issue

**Solutions:**
- Try a different video file
- Use a more stable connection (wired Ethernet)
- Restart VLC on both computers
- Try a different protocol (HTTP instead of RTSP)

### Video Plays but No Audio

**Causes:**
- Audio codec mismatch
- Audio not being streamed

**Solutions:**
- Check VLC volume on server is not muted
- Try a different media file
- Restart VLC
- Check VLC output settings

## Media File Issues

### "File Not Found" Error on Server

**Causes:**
- File path is incorrect
- File moved or deleted
- Permission denied

**Solutions:**
1. Check file still exists at the path
2. Verify the full path is correct
3. Try opening the file in VLC normally (without streaming)
4. Check file permissions - user must have read access

### File Won't Stream

**Causes:**
- Unsupported format
- Corrupted file
- Very large file

**Solutions:**
- Try a different media file first to test streaming works
- Convert file to more compatible format (MP4, MKV)
- Check file isn't corrupted by playing it locally first
- Check file size (extremely large files may have issues)

## Port Issues

### "Address Already in Use" Error

**What it means:** Another application is using the same port.

**Solutions:**
1. Use a different port number on the server
   - Instead of 8080, try 8081 or 8090
   - Instead of 5554, try 5555 or 5556
2. Find and close the application using that port

**On Windows (find process using port):**
```
netstat -ano | findstr :8080
```

**On macOS/Linux:**
```
lsof -i :8080
```

### Port Not Accessible from Remote Network

**Issue:** Works on local network but not from internet

**Causes:**
- Router not forwarding port
- ISP blocking port
- Public IP different from local IP

**Solutions:**
- Log into router settings and set port forwarding
- Try a high port number (8000-9000)
- Contact ISP if ports seem blocked

## Specific Error Messages

### "VLC cannot read the file"
- File is corrupted or in unsupported format
- Try with a different file

### "Demuxer/Decoder failed"
- Media format not supported
- Try different file format

### "Failed to open stream"
- URL is incorrect
- Server not running
- Firewall blocking

### "Out of memory"
- System running low on RAM
- Close other applications
- Restart computer

## Advanced Troubleshooting

### Enable VLC Logging

To see detailed error messages:

1. **Tools** → **Messages** (or View → Messages)
2. You'll see debug information about what's happening
3. Look for error messages related to streaming

### Network Testing

**Check if server is reachable:**
```
ping SERVER_IP
```

**Check if port is open:**

Windows:
```
netstat -ano | findstr LISTENING
```

macOS/Linux:
```
netstat -an | grep LISTEN
```

**Check firewall rules:**

macOS:
```
sudo pfctl -s rules | grep 8080
```

Linux:
```
sudo ufw status
```

## Still Having Issues?

If none of these solutions work:

1. **Search the VLC forums:** https://forum.videolan.org/
2. **Check VLC documentation:** https://www.videolan.org/doc/
3. **Try a simpler test:** Use a small test video file
4. **Restart everything:** Power cycle both computers
5. **Reinstall VLC:** Sometimes a fresh install fixes issues

## Quick Checklist

Before posting for help, verify:

- [ ] Both VLC installations are up to date
- [ ] Server file path is correct
- [ ] Server IP address is correct
- [ ] Port matches on both sides
- [ ] Firewall allows VLC
- [ ] Tested with a simple file (MP4)
- [ ] Both computers restarted
- [ ] Other apps not consuming bandwidth
-->