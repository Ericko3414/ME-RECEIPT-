ME-RECEIPT (ME Network)

Hackathon: Meta Earth Hackathon 2026: HARBOR | Team: The Trailblazers (Erick Otieno & Mark Ongeri) | Track: Consumer Products & Payments
Project Summary: ME-Receipt is a mobile-first escrow payment and digital receipt web application built for the Meta Earth (ME) Network. It eliminates buyer non-delivery risk and seller payment disputes through pre-filled instant checkout, strict escrow state locking, currency-aware micro gas fees, deterministic 1D SVG barcodes & MRZ scan codes, and immutable refund records.

🔗 Live Deployment

• 🔗 Web App URL: https://ericko3414.github.io/ME-RECEIPT-/
• 🔗 GitHub Repository: https://github.com/ericko3414/ME-RECEIPT-

Core Features & Technical Specifications

• Pre-Filled Instant Checkout: Auto-populates Customer Name, Customer ME ID, Vendor Name, Vendor ME ID, and Item / Service on initialization to eliminate manual input errors on mobile devices.
• Dual-Currency Escrow (MECS & USDT): Supports native MECS and token USDT transactions with strict UI form locking upon triggering Pay & Lock in Escrow.
• Currency-Aware Dynamic Gas Engine (MEC):
	• Minimum Network Gas Fee: Enforces a baseline minimum of 0.0001 MEC for any valid transfer on ME Network.
	• Zero-Amount Validation: Outputs 0.00000000 MEC when input amount equals 0 or empty.
	• Native MECS Gas Formula: Computes 0.00010965 + (amount × 0.00001) (0.00010966 MEC at 0.001 transfer value).
	• Token USDT Gas Formula: Appends +0.00004500 MEC smart-contract transfer overhead (0.00015466 MEC at 0.001 transfer value).
• Exact Micro-Decimal Tipping: Evaluates 0%, 5%, 10%, and 15% tip presets to 8 decimal places without rounding distortion (e.g., 5% of 0.001 MECS = 0.00005 MECS).
• Mutual Agreement & Satisfaction Badge (🤝): Renders Equal Escrow Terms - [Customer] & [Vendor] Agreed on lock and transitions to Both Parties Satisfied or Mutual Refund Resolution upon settlement.
• Deterministic 1D SVG Barcode & 3-Line MRZ Scan: Encodes Receipt Serial Number (ME-SN-2026-XXXX), Date (YYMMDD), Currency (MECS / USDT), Total Amount, and Party Identifiers into a vector <svg> barcode and IDME... Machine-Readable Zone (MRZ).
• Immutable Refund Mode: Generates a linked #ME-REF-XXXX adjustment record referencing the original #ME-XXXXXX receipt ID and appending + 0.00010000 MEC (refund) without altering prior records.
• Zero-Dependency Single-File Architecture: Packaged in a single index.html file using HTML5, CSS3, and Vanilla JavaScript with zero external dependencies.

Escrow State Machine Workflow

1. State 0 — Checkout Input (UNLOCKED): Verify pre-filled fields, input Amount (> 0), select Currency (MECS | USDT), and select Optional Tip (0% | 5% | 10% | 15%).
2. State 1 — Escrow Locked (LOCKED): Trigger 🔒 Pay & Lock in Escrow to disable all checkout inputs, tip presets, and + New Payment, generating the Digital Receipt, Tx Hash, 1D SVG Barcode, and MRZ Block.
3. State 2 — Final Settlement (RELEASED | REFUNDED):
	• Option A — ✅ Confirm Delivery: Releases locked funds to Vendor, disables settlement controls, and enables + New Payment.
	• Option B — ↩ Issue Refund: Switches receipt to Refund Mode (#ME-REF-XXXX), links original receipt ID, disables settlement controls, and enables + New Payment.
4. State 3 — Session Reset (+ New Payment): Hides the active receipt panel and unlocks all checkout controls for the next transaction.

🔗 ME Network Verification (On-Chain Evidence)

• Network: ME HUB (Status: Success)
• Verified Team Captain ME ID: me1nnzq78vqdq3mrg0zpsvyf3a3xk9fzst04vx0c9
• Verified Transaction Hash: CFBCF2FFF8C69164416967EB006F0B6E3DD6759BBE5F15229FD64778F44C0595
• Block Height: #16389805
• 🔗 Block Explorer: https://explorer.mec.me/

Repository Structure

text
ME-RECEIPT-/
├── index.html      # Self-contained UI, escrow state machine, gas engine, SVG barcode & MRZ generator
└── README.md       # Machine-readable project specification and on-chain verification documentation
Use code with caution.

Local Execution

1. Clone Repository:bash
git clone https://github.com/ericko3414/ME-RECEIPT-.git
Use code with caution.
2. Launch Application: Open index.html directly in Chrome, Brave, Safari, or Edge on mobile or desktop.

🔗 Future Roadmap

• 🔗 Phase 1 — On-Chain Wallet Integration: Direct Meta Earth (ME ID) wallet signing and audited escrow smart-contract deployment.
• 🔗 Phase 2 — Merchant Point-of-Sale QR: Dynamic QR invoice generation for instant mobile customer scanning.
• 🔗 Phase 3 — Receipt Export & Ledger: Downloadable PNG / PDF receipt export and local transaction history storage.
Event: Meta Earth Hackathon 2026: HARBOR | Team: The Trailblazers | Lead Builder: Erick Otieno | Track: Consumer Products & Payments | Infrastructure: Meta Earth (ME) Network.
