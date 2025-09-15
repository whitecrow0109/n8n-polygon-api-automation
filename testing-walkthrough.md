# Complete Beginner's Guide: Testing n8n Workflow

## 🚀 Step-by-Step Testing (First Time with n8n)

### **STEP 1: Access n8n Interface**
n8n is now running! Open your web browser and go to:
```
http://localhost:5678
```

**What you'll see:**
- n8n welcome screen or login page
- If it asks for setup, just click through the initial setup
- You'll land on the main n8n interface with a workflow canvas

### **STEP 2: Import Our Workflow**
1. **Click "Import from file"** (usually in top-right or menu)
2. **Select our file:** `crypto-multi-timeframe-api.json`
3. **Click "Import"**

**What you'll see:**
- A workflow with several connected nodes:
  - 1 Trigger node (start point)
  - 3 HTTP nodes (for different timeframes)
  - 1 Merge node (combines responses)
  - 1 Code node (formats data)
  - 1 Webhook response node (sends back data)

### **STEP 3: Configure API Credentials**
Each HTTP node needs an API key. Let's use a free API for testing:

**Option A: Use Alpha Vantage (Free)**
1. Get free API key: https://www.alphavantage.co/support/#api-key
2. In each HTTP node, update the URL and parameters:

```
URL: https://www.alphavantage.co/query
Parameters:
- function: CRYPTO_INTRADAY
- symbol: BTC
- market: USD  
- interval: 1min (or 15min, 60min)
- apikey: YOUR_FREE_KEY_HERE
- outputsize: compact
```

**Option B: Use Demo/Mock Data**
For testing without API keys, I can modify the workflow to use mock data.

### **STEP 4: Activate the Workflow**
1. **Click the toggle switch** in the top-right of the workflow
2. **It should turn green** - this means the workflow is active
3. **You'll see "Workflow activated"** message

### **STEP 5: Test the Endpoint**
Now let's test if it works! You have several ways:

**Method 1: Using Browser**
Open this URL in your browser:
```
http://localhost:5678/webhook/btc/timeframes
```

**Method 2: Using Terminal (in WSL)**
```bash
curl "http://localhost:5678/webhook/btc/timeframes"
```

**Method 3: Using n8n Test**
1. Click on the "API Endpoint" node
2. Click "Test step" or "Execute"
3. Watch the data flow through each node

### **STEP 6: Understanding What You See**

**If it works, you'll see:**
```json
{
  "timestamp": "2025-09-12T10:30:00.000Z",
  "symbol": "BTC/USD",
  "data": {
    "1min": { ... crypto data ... },
    "15min": { ... crypto data ... },
    "1hour": { ... crypto data ... }
  },
  "status": "success",
  "source": "live_api"
}
```

**If there's an error, you might see:**
- API key errors (need valid key)
- Rate limit errors (too many requests)
- Network errors (connection issues)

### **STEP 7: Debug Issues**

**Common Issues & Fixes:**

1. **"Workflow not found" error**
   - Make sure workflow is activated (green toggle)
   - Check the webhook URL is correct

2. **"API key invalid" error**
   - Get a valid API key from your chosen provider
   - Update all HTTP nodes with the correct key

3. **"Empty response" error**
   - API might be down or changed
   - Try a different API provider

4. **Nothing happens**
   - Check if n8n is still running: http://localhost:5678
   - Look at the "Executions" tab in n8n for error messages

### **STEP 8: Monitoring & Understanding**

**In n8n Interface:**
1. **Go to "Executions" tab** - See all workflow runs
2. **Click on any execution** - See exactly what happened
3. **Green = Success, Red = Error**
4. **Click on each node** - See the data that flowed through

**What Each Node Does:**
- **API Endpoint**: Receives your HTTP request
- **HTTP 1m/15m/1h**: Makes API calls for different timeframes
- **Merge**: Combines all 3 responses into one
- **Format Response**: Cleans up the data format
- **Send Response**: Returns data back to you

## 🔧 **Customization for Testing**

### Change the Symbol
In each HTTP node, change parameters:
```
symbol: BTC → ETH (for Ethereum)
symbol: BTC → LTC (for Litecoin)
```

### Add More Timeframes
1. **Duplicate an HTTP node** (right-click → duplicate)
2. **Change the interval** to 5min, 30min, 1day, etc.
3. **Connect it to the Merge node**

### Use Different APIs
Update HTTP nodes for different providers:

**CoinGecko (Free, no key needed):**
```
URL: https://api.coingecko.com/api/v3/coins/bitcoin/market_chart
Parameters:
- vs_currency: usd
- days: 1
- interval: hourly
```

**Binance (Free, no key needed):**
```
URL: https://api.binance.com/api/v3/klines
Parameters:
- symbol: BTCUSDT
- interval: 1m
- limit: 100
```

## 🧪 **Advanced Testing**

### Load Testing
```bash
# Send 10 requests quickly
for i in {1..10}; do curl "http://localhost:5678/webhook/btc/timeframes" & done
```

### Response Time Testing
```bash
# Check how fast it responds
time curl "http://localhost:5678/webhook/btc/timeframes"
```

### Error Testing
1. **Disconnect internet** → See error handling
2. **Use invalid API key** → See error messages  
3. **Stop n8n** → See connection errors

## 🎯 **Success Criteria**

✅ **You're successful when:**
- Browser shows JSON response with crypto data
- All 3 timeframes return data
- Response time is under 5 seconds
- n8n executions show green (success)
- Data looks reasonable (prices make sense)

## 🚨 **If You Get Stuck**

1. **Check n8n is running**: http://localhost:5678
2. **Look at Executions tab** for error details
3. **Test each HTTP node individually** 
4. **Use free APIs first** before paid ones
5. **Start with simple, then add complexity**

## 📱 **Next Steps After Testing**

Once it works:
- **Connect to your app/dashboard**
- **Add error handling**
- **Set up monitoring**
- **Scale to more symbols**
- **Add caching if needed**

You're now ready to test! Start with Step 1 and work through each step. Let me know where you get stuck! 🚀
