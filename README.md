# Internet Speed Checker 🚀

A real-time internet speed testing tool built with HTML, CSS, and JavaScript.

## Features ✨

- 📥 **Download Speed Test** - Measures your download speed in Mbps
- 📤 **Upload Speed Test** - Measures your upload speed in Mbps  
- 📡 **Ping Test** - Measures network latency in milliseconds
- 🎨 **Beautiful UI** - Modern gradient design with smooth animations
- 📱 **Responsive** - Works on desktop, tablet, and mobile devices
- ⚡ **Real-time Updates** - See speeds update as the test runs

## How to Run 🏃‍♂️

### Option 1: Using Python (Recommended)

```bash
python server.py
```

The browser will open automatically at `http://localhost:8000`

### Option 2: Using Node.js

```bash
npx http-server -p 8000 -o
```

### Option 3: Using VS Code Live Server

1. Install the "Live Server" extension
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Why Use a Local Server? 🤔

Opening the HTML file directly (`file://` protocol) causes CORS errors when making API requests. A local server solves this issue.

## How It Works 🔧

1. **Ping Test**: Makes multiple requests to CORS-enabled APIs and measures response time
2. **Download Test**: Downloads data from public APIs and calculates transfer speed
3. **Upload Test**: Sends data to test endpoints and measures upload speed

All tests use CORS-enabled public APIs:
- httpbin.org
- jsonplaceholder.typicode.com
- api.github.com

## Browser Compatibility 🌐

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 11+
- ✅ Edge 79+

## License 📄

Free to use and modify!
