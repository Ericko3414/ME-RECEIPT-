ME-RECEIPT (ME Network)

Built for Meta Earth Hackathon 2026: HARBOR by The Trailblazers (Erick Otieno & Mark Ongeri) | Track: Consumer Products & Payments
ME-Receipt is a lightweight, mobile-first escrow payment and digital receipt prototype built for the Meta Earth (ME) Network. Everyday crypto transactions often leave buyers exposed to non-delivery and sellers exposed to payment disputes. ME-Receipt solves this with instant pre-filled checkout, strict escrow state locking, currency-aware micro gas fees, verifiable serial tracking, unique optical scan codes, and immutable refund records—powered by ultra-low MEC network gas fees.

Live Demo

• Web App: https://ericko3414.github.io/ME-RECEIPT-/

Key Features

• Pre-Filled Instant Checkout: Customer Name, Customer ME ID, Vendor Name, Vendor ME ID, and Item details are already populated when the app opens, eliminating manual typing errors and speeding up mobile payments.
• Dual-Currency Escrow Locking (MECS & USDT): Supports both native MECS and USDT payments. Once locked in ME Escrow, all input fields and payment controls remain locked until the transaction is settled.
• Currency-Aware Dynamic Gas Fees (MEC): Estimates real-time ME Network gas fees starting at 0.00010966 MEC for native MECS transfers (0.001 amount), scales proportionally with transaction value, increases slightly when USDT is selected (0.00015466 MEC) to reflect token smart-contract overhead, and resets cleanly to 0.00000000 MEC when the amount is 0.
• Exact Optional Customer Tipping: Built-in 0%, 5%, 10%, and 15% tip presets calculate with full micro-decimal precision (e.g., 5% of 0.001 MECS = 0.00005 MECS) without rounding distortion.
• Mutual Agreement & Satisfaction Badge (🤝): Visually confirms equal escrow terms upon locking (Equal Escrow Terms - Both Parties Agreed) and updates to verified mutual satisfaction once delivery is confirmed or a refund is resolved.
• Unique Code & MRZ Scan Verification: Generates a deterministic 1D barcode alongside a 3-line Machine-Readable Zone (IDME...) encoding the receipt serial number, date, currency, total amount, and party names.
• Immutable Refund Mode: Issues a linked #ME-REF-XXXX adjustment receipt that references the original receipt ID (#ME-XXXXXX) without altering historical records.
• Zero-Dependency Single-File Architecture: Runs directly in any mobile or desktop browser with pure HTML, CSS, and vanilla JavaScript.

How the Escrow Flow Works

1. Review Pre-Filled Payment Details: Confirm the pre-filled Customer Name, Customer ME ID, Vendor Name, Vendor ME ID, and Item/Service description, then enter an Amount (MECS or USDT) and select an optional Tip percentage (0%–15%).
2. Pay & Lock in Escrow: Tap Pay & Lock in Escrow to freeze the checkout form and generate a verified receipt displaying the Receipt No, Serial No (SN), itemized Subtotal / Tip / Gas Fee, Transaction Hash, Unique Barcode, and MRZ Scan.
3. Settle or Refund:
	• Confirm Delivery: Releases locked funds to the vendor, updates the 🤝 badge to verified mutual satisfaction, and unlocks + New Payment.
	• Issue Refund: Switches the receipt into Refund Mode, creating an immutable adjustment record linked to the original receipt and unlocking + New Payment.
4. Start Next Transaction: Tap + New Payment to clear the active receipt and unlock the form for the next customer checkout.

ME Network Verification (On-Chain Evidence)

• Network: ME HUB (Success)
• Verified Team Captain ME ID: me1nnzq78vqdq3mrg0zpsvyf3a3xk9fzst04vx0c9
• Transaction Hash: CFBCF2FFF8C69164416967EB006F0B6E3DD6759BBE5F15229FD64778F44C0595
• Block Height: #16389805
• Explorer (Search Hash or Block Height): https://explorer.mec.me/

Project Structure

text
ME-RECEIPT-/
├── index.html      # Complete self-contained UI, escrow state machine, barcode & MRZ generator
└── README.md       # Project documentation
Use code with caution.

Running Locally

1. Clone or download this repository:bash
git clone https://github.com/ericko3414/ME-RECEIPT-.git
Use code with caution.
2. Open index.html in any modern mobile or desktop web browser (Chrome, Brave, Safari, Edge). No build tools, servers, or external packages are required.

Future Roadmap

• Phase 1 — On-Chain Integration: Connect directly to live Meta Earth (ME ID) wallet signing and deploy audited escrow smart contracts.
• Phase 2 — Instant Merchant Checkout: Add QR payment link generation for fast point-of-sale customer scanning.
• Phase 3 — Receipt Export & History: Support downloadable PDF/image receipt exports and local transaction history.
Built for Meta Earth Hackathon 2026: HARBOR by The Trailblazers (Lead Builder: Erick Otieno) • Track: Consumer Products & Payments • Powered by Meta Earth (ME) Network.
