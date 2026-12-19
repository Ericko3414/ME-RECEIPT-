<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ME-RECEIPT (ME Network) - Documentation</title>
<style>
  *{box-sizing:border-box;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif}
  body{background:#0b1120;color:#e2e8f0;margin:0;padding:16px;line-height:1.6}
  .wrap{max-width:860px;margin:0 auto;background:#111827;border:1px solid #1f2937;border-radius:12px;padding:24px}
  h1{color:#fff;font-size:24px;margin:0 0 12px;border-bottom:1px solid #1f2937;padding-bottom:10px}
  h2{color:#93c5fd;font-size:18px;margin:24px 0 10px;border-bottom:1px solid #1f2937;padding-bottom:6px}
  blockquote{margin:0 0 16px;padding:10px 14px;background:#0f172a;border-left:4px solid #3b82f6;border-radius:6px;font-size:13.5px;color:#cbd5e1}
  p{margin:0 0 14px;font-size:14.5px}
  ul,ol{margin:0 0 16px;padding-left:22px;font-size:14.5px}
  li{margin-bottom:7px}
  ul ul{margin-top:6px;margin-bottom:6px}
  code{background:#1e293b;color:#fde68a;padding:2px 6px;border-radius:4px;font-family:monospace;font-size:13px;word-break:break-all}
  pre{background:#0f172a;border:1px solid #1e293b;border-radius:8px;padding:12px;overflow-x:auto;font-family:monospace;font-size:13px;color:#a7f3d0;margin:0 0 16px}
  a{color:#38bdf8;text-decoration:none}
  a:hover{text-decoration:underline}
  hr{border:0;border-top:1px solid #1f2937;margin:20px 0}
  .footer{font-size:13px;color:#94a3b8;text-align:center;margin-top:20px;padding-top:14px;border-top:1px solid #1f2937}
</style>
</head>
<body>
<div class="wrap">
  <h1>ME-RECEIPT (ME Network)</h1>

  <blockquote>
    <strong>Hackathon:</strong> <code>Meta Earth Hackathon 2026: HARBOR</code> | <strong>Team:</strong> <code>The Trailblazers (Erick Otieno &amp; Mark Ongeri)</code> | <strong>Track:</strong> <code>Consumer Products &amp; Payments</code>
  </blockquote>

  <p><strong>Project Summary:</strong> <strong>ME-Receipt</strong> is a <strong>mobile-first escrow payment and digital receipt web application</strong> built for the <strong>Meta Earth (ME) Network</strong>. It eliminates <strong>buyer non-delivery risk</strong> and <strong>seller payment disputes</strong> through <strong>pre-filled instant checkout</strong>, <strong>strict escrow state locking</strong>, <strong>currency-aware micro gas fees</strong>, <strong>deterministic 1D SVG barcodes &amp; MRZ scan codes</strong>, and <strong>immutable refund records</strong>.</p>

  <hr>

  <h2>🔗 Live Deployment</h2>
  <ul>
    <li><strong>🔗 Web App URL:</strong> <a href="https://ericko3414.github.io/ME-RECEIPT-/" target="_blank" rel="noopener"><code>https://ericko3414.github.io/ME-RECEIPT-/</code></a></li>
    <li><strong>🔗 GitHub Repository:</strong> <a href="https://github.com/ericko3414/ME-RECEIPT-" target="_blank" rel="noopener"><code>https://github.com/ericko3414/ME-RECEIPT-</code></a></li>
  </ul>

  <hr>

  <h2>Core Features &amp; Technical Specifications</h2>
  <ul>
    <li><strong>Pre-Filled Instant Checkout:</strong> Auto-populates <strong>Customer Name</strong>, <strong>Customer ME ID</strong>, <strong>Vendor Name</strong>, <strong>Vendor ME ID</strong>, and <strong>Item / Service</strong> on initialization to eliminate <strong>manual input errors</strong> on mobile devices.</li>
    <li><strong>Dual-Currency Escrow (<code>MECS</code> &amp; <code>USDT</code>):</strong> Supports <strong>native <code>MECS</code></strong> and <strong>token <code>USDT</code></strong> transactions with <strong>strict UI form locking</strong> upon triggering <code>Pay &amp; Lock in Escrow</code>.</li>
    <li><strong>Currency-Aware Dynamic Gas Engine (<code>MEC</code>):</strong>
      <ul>
        <li><strong>Minimum Network Gas Fee:</strong> Enforces a <strong>baseline minimum of <code>0.0001 MEC</code></strong> for any valid transfer on <strong>ME Network</strong>.</li>
        <li><strong>Zero-Amount Validation:</strong> Outputs <code>0.00000000 MEC</code> when input amount equals <code>0</code> or <code>empty</code>.</li>
        <li><strong>Native <code>MECS</code> Gas Formula:</strong> Computes <code>0.00010965 + (amount &times; 0.00001)</code> (<code>0.00010966 MEC</code> at <code>0.001</code> transfer value).</li>
        <li><strong>Token <code>USDT</code> Gas Formula:</strong> Appends <code>+0.00004500 MEC</code> smart-contract transfer overhead (<code>0.00015466 MEC</code> at <code>0.001</code> transfer value).</li>
      </ul>
    </li>
    <li><strong>Exact Micro-Decimal Tipping:</strong> Evaluates <strong><code>0%</code></strong>, <strong><code>5%</code></strong>, <strong><code>10%</code></strong>, and <strong><code>15%</code></strong> tip presets to <strong>8 decimal places</strong> without rounding distortion (e.g., <strong><code>5%</code> of <code>0.001 MECS</code> = <code>0.00005 MECS</code></strong>).</li>
    <li><strong>Mutual Agreement &amp; Satisfaction Badge (<code>🤝</code>):</strong> Renders <code>Equal Escrow Terms - [Customer] &amp; [Vendor] Agreed</code> on lock and transitions to <strong><code>Both Parties Satisfied</code></strong> or <strong><code>Mutual Refund Resolution</code></strong> upon settlement.</li>
    <li><strong>Deterministic 1D SVG Barcode &amp; 3-Line MRZ Scan:</strong> Encodes <strong>Receipt Serial Number (<code>ME-SN-2026-XXXX</code>)</strong>, <strong>Date (<code>YYMMDD</code>)</strong>, <strong>Currency (<code>MECS</code> / <code>USDT</code>)</strong>, <strong>Total Amount</strong>, and <strong>Party Identifiers</strong> into a <strong>vector <code>&lt;svg&gt;</code> barcode</strong> and <strong><code>IDME...</code> Machine-Readable Zone (<code>MRZ</code>)</strong>.</li>
    <li><strong>Immutable Refund Mode:</strong> Generates a linked <code>#ME-REF-XXXX</code> adjustment record referencing the original <code>#ME-XXXXXX</code> receipt ID and appending <code>+ 0.00010000 MEC (refund)</code> without altering prior records.</li>
    <li><strong>Zero-Dependency Single-File Architecture:</strong> Packaged in a single <strong><code>index.html</code></strong> file using <strong>HTML5</strong>, <strong>CSS3</strong>, and <strong>Vanilla JavaScript</strong> with <strong>zero external dependencies</strong>.</li>
  </ul>

  <hr>

  <h2>Escrow State Machine Workflow</h2>
  <ol>
    <li><strong>State <code>0</code> &mdash; Checkout Input (<code>UNLOCKED</code>):</strong> Verify pre-filled fields, input <strong>Amount (<code>&gt; 0</code>)</strong>, select <strong>Currency (<code>MECS</code> | <code>USDT</code>)</strong>, and select <strong>Optional Tip (<code>0%</code> | <code>5%</code> | <code>10%</code> | <code>15%</code>)</strong>.</li>
    <li><strong>State <code>1</code> &mdash; Escrow Locked (<code>LOCKED</code>):</strong> Trigger <code>🔒 Pay &amp; Lock in Escrow</code> to <strong>disable all checkout inputs, tip presets, and <code>+ New Payment</code></strong>, generating the <strong>Digital Receipt</strong>, <strong>Tx Hash</strong>, <strong>1D SVG Barcode</strong>, and <strong>MRZ Block</strong>.</li>
    <li><strong>State <code>2</code> &mdash; Final Settlement (<code>RELEASED</code> | <code>REFUNDED</code>):</strong>
      <ul>
        <li><strong>Option A &mdash; <code>✅ Confirm Delivery</code>:</strong> Releases locked funds to <strong>Vendor</strong>, disables settlement controls, and enables <code>+ New Payment</code>.</li>
        <li><strong>Option B &mdash; <code>↩ Issue Refund</code>:</strong> Switches receipt to <strong>Refund Mode (<code>#ME-REF-XXXX</code>)</strong>, links original receipt ID, disables settlement controls, and enables <code>+ New Payment</code>.</li>
      </ul>
    </li>
    <li><strong>State <code>3</code> &mdash; Session Reset (<code>+ New Payment</code>):</strong> Hides the active receipt panel and <strong>unlocks all checkout controls</strong> for the next transaction.</li>
  </ol>

  <hr>

  <h2>🔗 ME Network Verification (On-Chain Evidence)</h2>
  <ul>
    <li><strong>Network:</strong> <code>ME HUB</code> (<strong>Status:</strong> <code>Success</code>)</li>
    <li><strong>Verified Team Captain ME ID:</strong> <code>me1nnzq78vqdq3mrg0zpsvyf3a3xk9fzst04vx0c9</code></li>
    <li><strong>Verified Transaction Hash:</strong> <code>CFBCF2FFF8C69164416967EB006F0B6E3DD6759BBE5F15229FD64778F44C0595</code></li>
    <li><strong>Block Height:</strong> <code>#16389805</code></li>
    <li><strong>🔗 Block Explorer:</strong> <a href="https://explorer.mec.me/" target="_blank" rel="noopener"><code>https://explorer.mec.me/</code></a></li>
  </ul>

  <hr>

  <h2>Repository Structure</h2>
  <pre>ME-RECEIPT-/
├── index.html      # Self-contained UI, escrow state machine, gas engine, SVG barcode &amp; MRZ generator
└── README.md       # Machine-readable project specification and on-chain verification documentation</pre>

  <hr>

  <h2>Local Execution</h2>
  <ol>
    <li><strong>Clone Repository:</strong>
      <pre>git clone https://github.com/ericko3414/ME-RECEIPT-.git</pre>
    </li>
    <li><strong>Launch Application:</strong> Open <strong><code>index.html</code></strong> directly in <strong>Chrome</strong>, <strong>Brave</strong>, <strong>Safari</strong>, or <strong>Edge</strong> on <strong>mobile</strong> or <strong>desktop</strong>.</li>
  </ol>

  <hr>

  <h2>🔗 Future Roadmap</h2>
  <ul>
    <li><strong>🔗 Phase 1 &mdash; On-Chain Wallet Integration:</strong> Direct <strong>Meta Earth (<code>ME ID</code>)</strong> wallet signing and <strong>audited escrow smart-contract deployment</strong>.</li>
    <li><strong>🔗 Phase 2 &mdash; Merchant Point-of-Sale QR:</strong> Dynamic <strong>QR invoice generation</strong> for instant mobile customer scanning.</li>
    <li><strong>🔗 Phase 3 &mdash; Receipt Export &amp; Ledger:</strong> Downloadable <strong><code>PNG</code> / <code>PDF</code> receipt export</strong> and <strong>local transaction history storage</strong>.</li>
  </ul>

  <div class="footer">
    <strong>Event:</strong> <code>Meta Earth Hackathon 2026: HARBOR</code> | <strong>Team:</strong> <code>The Trailblazers</code> | <strong>Lead Builder:</strong> <code>Erick Otieno</code> | <strong>Track:</strong> <code>Consumer Products &amp; Payments</code> | <strong>Infrastructure:</strong> <code>Meta Earth (ME) Network</code>
  </div>
</div>
</body>
</html>
