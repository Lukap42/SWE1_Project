# Gran Tortismo · restaurant interface prototype

Gran Tortismo is a fictional restaurant identity for the SWE1 Restaurant Management System.
This first interface demo is plain HTML, CSS and JavaScript; no build or installation is required.
The reference direction is SWAY's expressive typography and photography, with TAJSON-style connected demo workflows. No source was copied from those projects.

## Preview locally

From the repository root:

```powershell
node ui/serve.cjs
```

Open http://127.0.0.1:4186 . Keep that terminal running. Stop it with Ctrl+C.
Alternatively open `ui/index.html` directly; local storage support for file URLs varies by browser.

## Publish on GitHub Pages

The separate `.github/workflows/deploy-ui.yml` deploys **only `ui/`**, placing its index at the site's root. It does not publish the specification files or change the LaTeX workflow.

1. In `Lukap42/SWE1_Project`, open **Settings → Pages → Build and deployment → Source → GitHub Actions**. The repository owner/admin may need to do this.
2. Commit and push `ui/` and `.github/workflows/deploy-ui.yml` to `main` when ready.
3. Check **Actions → Publish restaurant UI to GitHub Pages**. If the files were already pushed before Pages was enabled, run the workflow manually.
4. After a successful deployment, the expected address is **https://lukap42.github.io/SWE1_Project/**. The deployment's Pages URL is authoritative; custom domains may change it.

The repository belongs to **Lukap42**, so deploying this repository uses Lukap42's github.io address. A `sgatwitchtv.github.io` address would require publishing under a repository owned by SgaTwitchTv instead.

These are publishing instructions, not a claim that deployment has already happened. No commit/push is performed by this demo.

## Try the complete order journey

1. Add a dish and open **Bag**. Checkout using fictional contact/address details (postal code format `00-000`).
2. Submit the order. It starts as `PENDING_PAYMENT` with payment `PENDING`.
3. Simulate a failed payment. Tracking keeps the order out of the kitchen queue; resume payment and simulate success.
4. Choose **See manager view**. Find your `TV-...` order, start preparing, mark ready, and assign Mika.
5. **Switch view → Delivery driver**. Confirm pickup, start delivery and mark delivered.
6. **Explore the demo → My orders & bookings**. Open tracking; the order is `COMPLETED` and its delivery is `DELIVERED`.
7. View the owner screen. Completed demo orders also contribute to the illustrative December report. Export the CSV.

## Other scenarios

- Book a future table with six guests; try booking six guests at the same time again. The only six-seat table is occupied and a conflict is displayed.
- Cancel a reservation; the table becomes available again.
- Cancel an unpaid or confirmed order before preparation. Paid cancellation simulates a refund; later cancellation is unavailable.
- Manager → Menu: edit a price or mark a dish unavailable. Public availability changes; historical orders retain their item prices. Checkout rejects a bag with a now-unavailable dish.
- Report failed delivery from `IN_TRANSIT`. It becomes `FAILED`; the order stays `READY` pending staff resolution. This deliberately does not invent an agreed recovery/refund policy.
- **Reset demo** restores sample data after a confirmation.

## Specification mapping and limits

- Four role views: customer, restaurant manager, delivery driver, restaurant owner. A single browser state simulates communication. There are **no HTTP API calls**, real login, payments, provider webhooks, notifications, or routing service.
- Order states: `PENDING_PAYMENT → CONFIRMED → PREPARING → READY → COMPLETED`, with early `CANCELLED`. Payment and delivery states remain separate, following `api/openapi.yaml`.
- Dish/order IDs use UUIDs; money is stored as integer PLN minor units. `TV-...` is a human-readable demo reference, not the resource identifier.
- Customer tracking is restricted to this browser's own created orders in the UI. Local storage is inspectable/editable and **does not enforce security**. Production guest tokens, 48-hour expiry and backend role/resource authorization are not implemented.
- Provisional booking policy: three tables of 2/4/6 seats, 90 minutes per booking, browser-local time. No production concurrency guarantee is implied.
- Accounts are a labelled demo toggle; financial costs/history and restaurant details are fixtures. The route graphic is illustrative, not navigation. Food photographs are illustrative and may not exactly depict the named dish.
- State persists in `localStorage` under `tavola-demo-v1`. Tabs on the same origin can reflect updates; different users/devices do not share data. Do not enter real personal details.
- This is a first prototype, **not complete implementation of every user story**. Real registration/login, full menu creation/removal, permission administration, reservation rescheduling, delivery reassignment, detailed operational analytics and PDF financial export remain future work.
- Responsive layouts, keyboard controls, native modal dialogs, labels and reduced-motion handling are included. No dependencies or tracking scripts.

## Files and submission

- `index.html`: shell and accessible navigation.
- `styles.css`: responsive visual design.
- `app.js`: local state, business flows and screens.
- `assets/`: bundled food images and favicon. See `assets/CREDITS.md`.
- `serve.cjs`: optional dependency-free local preview server.

For checkpoint 4, the entire `ui` folder can be provided as a ZIP as the separate interface file. The presentation PDF is a separate deliverable. This prototype should be reviewed against the final agreed scope before calling the interface complete.

## Verification

Checked JavaScript syntax with Node, then manually exercised the UI in a browser: guest checkout, failed payment/retry, manager preparation/assignment, driver pickup/transit/delivery, completed customer tracking, booking success and duplicate-booking conflict, owner report rendering, and mobile storefront layout. Further changes should repeat the affected flows.
