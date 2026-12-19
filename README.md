# **ME-RECEIPT (ME Network)**

> **Hackathon:** Meta Earth Hackathon 2026: HARBOR  
> **Team:** The Trailblazers (Erick Otieno & Mark Ongeri)  
> **Track:** Consumer Products & Payments

**ME-Receipt** is a mobile-first escrow payment and digital receipt web application built for the **Meta Earth (ME) Network**. It protects buyers against non-delivery and sellers against payment disputes through pre-filled instant checkout, strict escrow state locking, currency-aware micro gas fees, deterministic 1D SVG barcodes & MRZ scan codes, and immutable refund records.

---

## **🔗 Live Deployment**

- **Web App URL:** https://ericko3414.github.io/ME-RECEIPT-/
- **GitHub Repository:** https://github.com/ericko3414/ME-RECEIPT-/

---

## **Core Features & Technical Specifications**

1. **Pre-Filled Instant Checkout**
   - Auto-populates **Customer Name**, **Customer ME ID**, **Vendor Name**, **Vendor ME ID**, and **Item / Service** on load to eliminate manual input errors on mobile devices.

2. **Dual-Currency Escrow (`MECS` & `USDT`)**
   - Supports native **`MECS`** and token **`USDT`** payments with **strict UI form locking** once **`Pay & Lock in Escrow`** is tapped.

3. **Currency-Aware Dynamic Gas Engine (`MEC`)**
   - **Minimum Network Gas Fee:** Requires a baseline minimum of **`0.0001 MEC`** for any valid transfer on ME Network.
   - **Zero-Amount Validation:** Displays **`0.00000000 MEC`** when the entered amount is **`0`** or empty.
   - **Native `MECS` Gas Rate:** Starts at **`0.00010966 MEC`** for a **`0.001`** transfer (`0.00010965 + amount × 0.00001`).
   - **Token `USDT` Gas Rate:** Adds **`+0.00004500 MEC`** smart-contract overhead (**`0.00015466 MEC`** for a **`0.001`** transfer).

4. **Exact Micro-Decimal Tipping**
   - Calculates **`0%`**, **`5%`**, **`10%`**, and **`15%`** tip presets to **8 decimal places** without rounding loss (e.g., **`5%`** of **`0.001 MECS`** = **`0.00005 MECS`**).

5. **Mutual Agreement & Satisfaction Badge (`🤝`)**
   - Displays **`Equal Escrow Terms - [Customer] & [Vendor] Agreed`** on lock and updates to **`Both Parties Satisfied`** or **`Mutual Refund Resolution`** on settlement.

6. **Deterministic 1D SVG Barcode & 3-Line MRZ Scan**
   - Encodes **Receipt Serial Number (`ME-SN-2026-XXXX`)**, **Date (`YYMMDD`)**, **Currency (`MECS` / `USDT`)**, **Total Amount**, and **Party Identifiers** into a vector **`<svg>`** barcode and **`IDME...`** Machine-Readable Zone (**`MRZ`**).

7. **Immutable Refund Mode**
   - Generates a linked **`#ME-REF-XXXX`** adjustment receipt referencing the original **`#ME-XXXXXX`** receipt ID and appending **`+ 0.00010000 MEC (refund)`** without altering prior records.

8. **Zero-Dependency Single-File Architecture**
   - Built in a single **`index.html`** file using pure **HTML5**, **CSS3**, and **Vanilla JavaScript** with zero external dependencies.

---

## **Escrow State Machine Workflow**

1. **State 0 — Checkout Input (`UNLOCKED`)**
   - Review pre-filled details, enter **Amount (`> 0`)**, select **Currency (`MECS` or `USDT`)**, and select **Optional Tip (`0%`–`15%`)**.

2. **State 1 — Escrow Locked (`LOCKED`)**
   - Tap **`🔒 Pay & Lock in Escrow`** to lock all checkout inputs, tip presets, and **`+ New Payment`**, generating the digital receipt, **Tx Hash**, **1D SVG Barcode**, and **MRZ Scan**.

3. **State 2 — Final Settlement (`RELEASED` or `REFUNDED`)**
   - **`✅ Confirm Delivery`:** Releases locked funds to the vendor, locks settlement buttons, and enables **`+ New Payment`**.
   - **`↩ Issue Refund`:** Switches receipt to **Refund Mode (`#ME-REF-XXXX`)**, links the original receipt ID, locks settlement buttons, and enables **`+ New Payment`**.

4. **State 3 — Session Reset (`+ New Payment`)**
   - Clears the active receipt panel and unlocks all checkout inputs for the next transaction.

---

## **🔗 ME Network Verification (On-Chain Evidence)**

- **Network:** `ME HUB` (**Status:** `Success`)
- **Verified Team Captain ME ID:** `me1nnzq78vqdq3mrg0zpsvyf3a3xk9fzst04vx0c9`
- **Verified Transaction Hash:** `CFBCF2FFF8C69164416967EB006F0B6E3DD6759BBE5F15229FD64778F44C0595`
- **Block Height:** `#16389805`
- **🔗 Block Explorer:** https://explorer.mec.me/

---

## **Repository Structure**

```text
ME-RECEIPT-/
├── index.html      # Self-contained UI, escrow state machine, gas engine, SVG barcode & MRZ generator
└── README.md       # Project specification and on-chain verification documentation
```

---

## **Local Execution**

1. **Clone Repository:**
   ```bash
   git clone https://github.com/ericko3414/ME-RECEIPT-/.git
   ```
2. **Launch Application:**
   - Open **`index.html`** directly in **Chrome**, **Brave**, **Safari**, or **Edge** on mobile or desktop.

---

## **🔗 Future Roadmap**

- **🔗 Phase 1 — On-Chain Wallet Integration:** Direct **Meta Earth (`ME ID`)** wallet signing and audited escrow smart-contract deployment.
- **🔗 Phase 2 — Merchant Point-of-Sale QR:** Dynamic QR invoice generation for instant mobile customer scanning.
- **🔗 Phase 3 — Receipt Export & Ledger:** Downloadable **`PNG` / `PDF`** receipt export and local transaction history storage.

---

**Built for Meta Earth Hackathon 2026: HARBOR** | **Team:** The Trailblazers (**Lead Builder:** Erick Otieno) | **Track:** Consumer Products & Payments | **Powered by:** Meta Earth (ME) Network.
