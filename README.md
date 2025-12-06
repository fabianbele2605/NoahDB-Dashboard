# 🎨 NoahDB Dashboard

> **Real-time visualization dashboard for NoahDB - Ultra-fast in-memory database**

[![React](https://img.shields.io/badge/React-18+-blue.svg)](https://reactjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue.svg)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-4+-purple.svg)](https://vitejs.dev)

## 📋 Description

NoahDB Dashboard is a professional real-time visualization interface for monitoring and interacting with NoahDB database. Built with React, TypeScript, and Tailwind CSS.

## ✨ Features

- 🔴 **Live Connection Status** - Real-time connection monitoring
- 📊 **Performance Metrics** - Ops/s, latency, key count
- 🌐 **Protocol Visualization** - HTTP and gRPC request flows
- 📝 **Real-time Logs** - Color-coded operation logs
- 🎯 **Interactive Testing** - Click to send test requests
- 🎨 **Beautiful UI** - Modern dark theme with animations

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- npm or yarn
- NoahDB server running (see [NoahDB](https://github.com/fabianbele2605/NoahDB))

### Installation

```bash
git clone https://github.com/fabianbele2605/NoahDB-Dashboard.git
cd NoahDB-Dashboard
npm install
```

### Configuration

Update the API endpoint in `vite.config.ts`:

```typescript
export default defineConfig({
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:8080', // Your NoahDB server
        changeOrigin: true,
      }
    }
  }
})
```

### Run

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## 🏗️ Architecture

```
NoahDB-Dashboard (React/TypeScript)
        ↓
    Vite Proxy (/api)
        ↓
NoahDB Server (HTTP :8080 + gRPC :50051)
        ↓
    NanoDB Engine
```

## 📊 Screenshots

### Main Dashboard
- Real-time connection status
- HTTP and gRPC protocol nodes
- Live operation logs
- Performance metrics

### Features
- Click HTTP/gRPC nodes to send test requests
- Auto-scroll logs (manual scroll disables auto-scroll)
- Live data display with key count
- Animated packet flows

## 🛠️ Tech Stack

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Lucide React** - Icons

## 🔧 Development

```bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📝 API Integration

The dashboard connects to NoahDB via HTTP REST API:

- `POST /api/set` - Set key-value
- `GET /api/get/:key` - Get value by key
- `DELETE /api/delete/:key` - Delete key
- `GET /api/list` - List all keys

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🔗 Related Projects

- [NoahDB](https://github.com/fabianbele2605/NoahDB) - Main database server
- [NanoDB](https://github.com/fabianbele2605/arquitectura-hexagonal-nanodb) - Database engine

---

**⭐ If you find this useful, give it a star!**
