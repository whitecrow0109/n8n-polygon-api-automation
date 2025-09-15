# Multi-Timeframe Crypto Data API - Setup Guide

## Overview
This simplified workflow makes live API calls to get BTC data in different timeframes (1m, 15m, 1h) without any database storage. Just authenticate once and get real-time data!

## What This Does
- **One API call** → **Multiple timeframes** → **Merged response**
- No database, no storage, no complexity
- Just live API data in different intervals
- Perfect for real-time dashboards or apps

## Quick Setup (2 minutes)

### Step 1: Import Workflow
1. Open n8n interface: `http://localhost:5678`
2. Click "Import from file"
3. Upload `simple-api-timeframes.json`

### Step 2: Configure API Credentials
Based on your image, it looks like you're using TwelveData API. Update the API key in each HTTP node:

```
Replace "YOUR_API_KEY_HERE" with your actual API key in:
- HTTP 1m node
- HTTP 15m node  
- HTTP 1h node
```

### Step 3: Activate & Test
1. Activate the workflow
2. Test the endpoint: `curl http://localhost:5678/webhook/btc/timeframes`

## API Response Format
```json
{
  "timestamp": "2025-09-12T10:30:00.000Z",
  "symbol": "BTC/USD",
  "data": {
    "1min": {
      "meta": {...},
      "values": [...]
    },
    "15min": {
      "meta": {...}, 
      "values": [...]
    },
    "1hour": {
      "meta": {...},
      "values": [...]
    }
  },
  "status": "success",
  "source": "live_api"
}
```

## Customization Options

### Add More Timeframes
Just duplicate an HTTP node and change the `interval` parameter:
- `5min` - 5 minute bars
- `30min` - 30 minute bars  
- `1day` - daily bars
- `1week` - weekly bars

### Change Symbol
Update the `symbol` parameter in all HTTP nodes:
- `ETH/USD` - Ethereum
- `AAPL` - Apple stock
- `GOLD` - Gold prices

### Adjust Data Points
Change `outputsize` parameter:
- `30` - last 30 data points
- `100` - last 100 data points
- `5000` - maximum data points

## Different API Providers

### For TwelveData API
```
URL: https://api.twelvedata.com/time_series
Parameters:
- symbol: BTC/USD
- interval: 1min|15min|1h
- apikey: YOUR_KEY
- outputsize: 30
```

### For Alpha Vantage API  
```
URL: https://www.alphavantage.co/query
Parameters:
- function: CRYPTO_INTRADAY
- symbol: BTC
- market: USD
- interval: 1min|15min|60min
- apikey: YOUR_KEY
```

### For Polygon API
```
URL: https://api.polygon.io/v2/aggs/ticker/X:BTCUSD/range/1/minute/2023-01-09/2023-01-09
Parameters:
- timespan: minute|hour|day
- multiplier: 1|15|60
- apikey: YOUR_KEY
```

## Testing Commands

```bash
# Test the endpoint
curl "http://localhost:5678/webhook/btc/timeframes"

# Test with specific parameters (if you add query support)
curl "http://localhost:5678/webhook/btc/timeframes?symbol=ETH/USD"

# Check response time
time curl "http://localhost:5678/webhook/btc/timeframes"
```

## Advanced Features You Can Add

### 1. Dynamic Symbol Support
Add a webhook parameter to change symbols on the fly:

```javascript
// In the HTTP nodes, change symbol to:
"symbol": "{{ $node[\"API Endpoint\"].params.query.symbol || \"BTC/USD\" }}"
```

### 2. Error Handling
Add error handling nodes after each HTTP request to catch API failures.

### 3. Caching
Add a simple cache using n8n's memory store to avoid hitting API limits.

### 4. Rate Limiting
Add delays between requests if your API has rate limits.

## Advantages of This Approach

✅ **Simple**: No database setup, no storage management  
✅ **Fast**: Direct API calls, minimal processing  
✅ **Flexible**: Easy to add/remove timeframes  
✅ **Real-time**: Always fresh data from the source  
✅ **Scalable**: Can handle multiple symbols/markets  
✅ **Cost-effective**: No storage costs, just API costs  

## When to Use This vs Database Approach

**Use Simple API Approach When:**
- You need real-time data only
- Data retention isn't important  
- You want minimal infrastructure
- API costs are acceptable
- You need maximum flexibility

**Use Database Approach When:**
- You need historical data analysis
- API rate limits are restrictive
- You want to reduce API costs
- You need data persistence
- You're building analytics/reporting

## Ready to Deploy!

This approach is perfect for:
- Real-time dashboards
- Trading applications  
- Price monitoring tools
- Quick prototypes
- Mobile apps

Just import the workflow, add your API key, and you're live in under 2 minutes! 🚀
