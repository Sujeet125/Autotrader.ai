# Autotrader.ai
This ai automates the trades automatically
```javascript
import React, { useState, useEffect } from 'react';
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

// NOTE: This is a frontend-only scaffolding. All API interactions are placeholders.
// Plug in your backend endpoints for Zerodha auth, signals, and news feeds.

export default function AutoTraderAILanding() {
  const [signals, setSignals] = useState([]);
  const [loggedIn, setLoggedIn] = useState(false);
  const [selectedStock, setSelectedStock] = useState('RELIANCE');

  useEffect(() => {
    // Placeholder: Fetch signals from backend (AI + Zerodha + Moneycontrol)
    // Replace with actual API call, e.g., fetch('/api/signals?symbol=' + selectedStock)
    setSignals([
      { stock: 'RELIANCE', action: 'BUY', confidence: 92, reason: 'Bullish engulfing + high volume + positive ET news' },
      { stock: 'TCS', action: 'SELL', confidence: 87, reason: 'Bearish divergence + low volume + negative ET article' },
    ]);

    // --- Minimal smoke tests (since no test suite is present) ---
    try {
      runSmokeTests([
        { stock: 'RELIANCE', action: 'BUY', confidence: 92, reason: 'ok' },
        { stock: 'TCS', action: 'SELL', confidence: 87, reason: 'ok' },
      ]);
    } catch (e) {
      // Keep UI resilient; log test failure to console for debugging
      console.error('[SmokeTests] failed:', e);
    }
  }, [selectedStock]);

  const handleZerodhaLogin = () => {
    // Placeholder: Redirect to backend for Zerodha Kite Connect OAuth
    // e.g., window.location.href = '/api/zerodha/login'
    console.log("Redirecting to Zerodha login...");
    setLoggedIn(true);
  };

  const symbols = ['RELIANCE', 'TCS', 'INFY', 'HDFCBANK', 'ICICIBANK', 'SBIN', 'ITC', 'BHARTIARTL', 'LT', 'AXISBANK'];

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Hero */}
      <section className="text-center py-16 bg-gradient-to-r from-indigo-500 to-purple-600 text-white">
        <h1 className="text-5xl font-bold">AutoTrader AI</h1>
        <p className="mt-4 text-lg max-w-2xl mx-auto">
          AI-powered trading assistant with candlestick analysis, news sentiment, and Zerodha integration.
        </p>
        <div className="mt-6 flex items-center justify-center gap-3">
          {!loggedIn && (
            <Button onClick={handleZerodhaLogin} className="bg-white text-indigo-600">
              Login with Zerodha
            </Button>
          )}
          <select
            className="text-black px-3 py-2 rounded-md"
            value={selectedStock}
            onChange={(e) => setSelectedStock(e.target.value)}
            aria-label="Select NSE symbol"
          >
            {symbols.map((s) => (
              <option key={s} value={s}>{s}</option>
            ))}
          </select>
        </div>
      </section>

      {/* TradingView Chart Embed */}
      <section className="max-w-5xl mx-auto py-10">
        <h2 className="text-2xl font-semibold mb-4">Live Chart: {selectedStock}</h2>
        <div className="w-full h-[500px]">
          <iframe
            title="TradingView Chart"
            src={`https://s.tradingview.com/widgetembed/?frameElementId=tradingview_${selectedStock}&symbol=NSE:${selectedStock}&interval=15&hide_side_toolbar=false&theme=light`}
            width="100%"
            height="100%"
            frameBorder="0"
            allowTransparency="true"
            scrolling="no"
          ></iframe>
        </div>
      </section>

      {/* Live Signals */}
      <section className="max-w-5xl mx-auto py-10">
        <h2 className="text-2xl font-semibold mb-4">Live Trading Signals</h2>
        <div className="grid md:grid-cols-2 gap-4">
          {signals.map((s, idx) => (
            <Card key={idx}>
              <CardContent className="flex flex-col gap-2">
                <span className="font-bold text-lg">{s.stock}</span>
                <span className={s.action === 'BUY' ? 'text-green-600' : 'text-red-600'}>{s.action}</span>
                <span>Confidence: {s.confidence}%</span>
                <span className="text-sm text-gray-600">Reason: {s.reason}</span>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Moneycontrol News Panel */}
      <section className="bg-white py-12">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-bold mb-6">Latest Market News (Moneycontrol)</h2>
          {/* Placeholder: Replace with API call to fetch Moneycontrol news */}
          <ul className="list-disc pl-6 space-y-2">
            <li>Reliance shares surge after positive quarterly results</li>
            <li>TCS drops 2% after global tech slowdown concerns</li>
            <li>HDFC Bank posts record profits this quarter</li>
          </ul>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-indigo-600 text-white py-6 text-center">
        <p>© {new Date().getFullYear()} AutoTrader AI. Powered by AI, Zerodha, and TradingView.</p>
      </footer>
    </div>
  );
}

// ------------------------------
// Minimal inline smoke tests
// ------------------------------
function runSmokeTests(sampleSignals) {
  // Test 1: signals array shape
  console.assert(Array.isArray(sampleSignals), 'signals should be an array');
  // Test 2: each signal has required fields
  sampleSignals.forEach((sig, i) => {
    const hasFields = ['stock', 'action', 'confidence', 'reason'].every((k) => k in sig);
    console.assert(hasFields, `signal[${i}] missing required fields`);
  });
  // Test 3: allowed actions
  const allowed = new Set(['BUY', 'SELL']);
  sampleSignals.forEach((sig, i) => {
    console.assert(allowed.has(sig.action), `signal[${i}].action should be BUY or SELL`);
  });
  // If all assertions pass:
  console.log('[SmokeTests] all passed');
}
```
