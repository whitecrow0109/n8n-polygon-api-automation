# Multi-Timeframe Cryptocurrency Data API

## 🎯 What This Does
Get BTC price data in multiple timeframes (1m, 15m, 1h) with a single API call. No database, no storage - just live data!

## 🚀 Quick Start (2 minutes)

### 1. Start n8n
```bash
n8n start
```

### 2. Import Workflow
1. Open: http://localhost:5678
2. Import: `crypto-multi-timeframe-api.json`
3. Add your API key to all HTTP nodes
4. Activate workflow

### 3. Test It
```bash
curl "http://localhost:5678/webhook/btc/timeframes"
```

## 📊 API Response
```json
{
  "timestamp": "2025-09-12T10:30:00.000Z",
  "symbol": "BTC/USD",
  "data": {
    "1min": { "meta": {...}, "values": [...] },
    "15min": { "meta": {...}, "values": [...] },
    "1hour": { "meta": {...}, "values": [...] }
  },
  "status": "success",
  "source": "live_api"
}
```

## 📁 Files
- `crypto-multi-timeframe-api.json` - n8n workflow  
- `crypto-api-demo.json` - Demo workflow (no API keys needed)
- `crypto-api-setup-guide.md` - Detailed setup instructions
- `README.md` - This file

## ✅ Features
- ✅ Multiple timeframes in one call
- ✅ No database setup required  
- ✅ Real-time live data
- ✅ Easy to customize
- ✅ Works with any crypto API
- ✅ 2-minute setup

## 🔧 Customization
- **Add timeframes**: Duplicate HTTP node, change interval
- **Change symbol**: Update symbol parameter (BTC/USD → ETH/USD)
- **More data**: Increase outputsize parameter
- **Different API**: Update URL and parameters
