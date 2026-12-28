<p align="center">
  <img src="assets/banner.svg" alt="Seven Days Market Console Banner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Pure%20OOP-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java OOP"/>
  <img src="https://img.shields.io/badge/Interface-Console%20%2F%20Terminal-22C55E?style=for-the-badge&logo=gnubash&logoColor=white" alt="Console UI"/>
  <img src="https://img.shields.io/badge/Catalog-16%20Products-F59E0B?style=for-the-badge" alt="16 Products"/>
  <img src="https://img.shields.io/badge/Endings-6%20Tiers-8B5CF6?style=for-the-badge" alt="6 Endings"/>
</p>

A clean, modular **terminal-based supermarket management game** built with pure **Java OOP**. Start with **20,000 TL** and **18 units** of each product, read the morning newspaper, hire cashiers & cleaners, adjust prices & discounts before opening the doors, and finish **Day 7** with the highest cash balance possible.

---

## 💻 Terminal Preview

<p align="center">
  <img src="assets/terminal-preview.svg" alt="Seven Days Market Terminal Session Preview" width="94%"/>
</p>

---

## ✨ Core Mechanics

- **Morning Newspaper (`EventDeck`):** Polymorphic `DailyEvent` subclasses (`DemandEvent`, `TrafficEvent`, `BudgetEvent`, `SupplyEvent`) dynamically shift customer demand, budgets, traffic, and wholesale prices.
- **Inventory & Expiry (`StockBatch` / `Expirable`):** 16 products across 6 categories with real shelf lives and automatic end-of-day waste tracking for unsold expired items.
- **Staff Management (`Payable` / `Employee`):** Hire or fire `Cashier` and `Cleaner` roles — polymorphic `calculatePay()` handles daily wages automatically.
- **Daily Reports & Reviews (`Printable`):** Both `Newspaper` and `DailyReport` implement `Printable`, paired with generated customer reviews based on prices, stock, and queues.
- **Daily Overhead:** Fixed **350 TL/day** rent & electricity deducted every closing.

---

## 🏗️ Package Architecture

```mermaid
flowchart TB
    MAIN["game/\nMain · GameEngine · Ledger\nDailyReport · EndingCalculator · Printable"]
    MAIN --> STOCK["stock/\nProductCatalog · Inventory\nStockBatch · Expirable"]
    MAIN --> STAFF["staff/\nEmployee · Payable\nCashier · Cleaner · StaffManager"]
    MAIN --> NEWS["news/\nDailyEvent · EventDeck\nNewspaper · ReviewGenerator"]
    MAIN --> CUST["customer/\nCheckout · Customer\nShoppingCart · SaleResult"]
```

### Inside the Code

<table>
  <tr>
    <td width="50%" align="center">
      <b>7-Day Game Engine Loop</b><br/>
      <img src="assets/code-printable.svg" alt="GameEngine.java simulation loop" width="100%"/>
    </td>
    <td width="50%" align="center">
      <b>Printable Newspaper View</b><br/>
      <img src="assets/code-newspaper.svg" alt="Newspaper.java Printable implementation" width="100%"/>
    </td>
  </tr>
</table>

---

## 🏆 Endings Table

| Final Cash | Ending Title |
| :--- | :--- |
| `≤ 0 TL` | **BANKRUPTCY** — The store has closed. |
| `< 20,000 TL` | **TOUGH WEEK** — Finished below starting balance. |
| `20,000 – 29,999 TL` | **LOCAL SHOPKEEPER** — Kept your starting capital intact. |
| `30,000 – 39,999 TL` | **SUCCESSFUL ENTREPRENEUR** — A second store is within reach. |
| `40,000 – 44,999 TL` | **MARKET LEADER** — Your store is a neighborhood favorite. |
| `≥ 45,000 TL` | **RETAIL TYCOON** — Ready to open a chain of stores. |

---

## 🛠️ Compile & Run

```bash
# Compile all packages into out/
javac -d out customer/*.java game/*.java news/*.java staff/*.java stock/*.java

# Start the 7-day terminal game
java -cp out market.game.Main
```

> **Tip:** In the **Stock** menu, use option **4** to restock all items to a target quantity, or option **5** for a bulk order across every product!
