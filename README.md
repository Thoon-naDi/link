# Link · Four Sites

## Launch

1. Extract the whole ZIP.
2. Double-click **Start-Link.cmd**. Leave its window open.
3. Open **http://127.0.0.1:4173/** in Chrome if it opens in another browser. Use the launcher page to open the four separate sites in the same browser profile.

The launcher uses Windows PowerShell, which is included with Windows. Close its window when you finish. If another app is already using port 4173, stop it before opening Link. The sites are served only on this computer.

| Site | Address | Sample access |
|---|---|---|
| Customer | http://127.0.0.1:4173/customer/ | Browse as a guest, or create a sample account |
| Technician | http://127.0.0.1:4173/technician/ | technician@link.example · enter the code shown on screen |
| Admin | http://127.0.0.1:4173/admin/ | admin@link.example · LinkAdmin2026! |
| Owner | http://127.0.0.1:4173/owner/ | owner@link.example · LinkOwner2026! |

## Repair walkthrough

1. On **Customer**, choose **Browse as a guest**, find **Ko Min Thant** in Mandalay, and book **Standard repair** for a laptop. Select an available date and time. The initial amount is **22,000 MMK**.
2. On **Admin**, open **Booking monitoring** and select **Accept repair request**.
3. On **Technician**, select **Start diagnosis**, then **Start repair**. If you want to demonstrate a quote, submit **15,000 MMK** in spare parts and have the customer approve it from **Workspace → My repairs & orders**. Then select **Ready for confirmation**.
4. On **Customer**, open **Workspace → My repairs & orders**. Type a sample name, check the confirmation box, and select **Submit signature**.
5. On **Admin**, select **Accept customer signature**, choose the payment method, record the payment, and select **Mark as finished**. With the extra parts approved, the receipt is **37,000 MMK** and the Link repair fee is **2,000 MMK**.
6. On **Owner**, show the **Transaction ledger** and administrator management. Signed receipts and payment records are reflected in the shared workflow. Admins can also approve or decline new technician applications.

## Parts order walkthrough

1. In **Customer → Marketplace**, add the **Laptop cooling fan** and place the order.
2. In **Admin → Parts orders**, select **Accept order**, then **Mark ready for pickup**.
3. In **Customer → My repairs & orders**, sign for receipt.
4. In **Admin**, accept the signature, record the simulated payment, and mark the order finished.
5. In **Owner**, show the additional **15,000 MMK** receipt. With both example transactions finished, total receipts are **52,000 MMK** and earned repair fees are **2,000 MMK**.

## Scope and validation

This package runs offline on localhost. Records live in the current browser profile. Role sessions are separate and updates are shared across tabs. Dashboards can be refreshed if you leave a form focused while another tab makes a change. Use sample information only. Email codes, credentials, signatures, payment amounts, and approvals exercise the presentation workflow locally. Real customer data, legal signatures and transfers require production services. A fresh browser profile starts a clean walkthrough.

