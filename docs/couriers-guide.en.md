# Delivery with Econt and Speedy

> **Not available yet.** This guide describes a coming feature.

Connect your own Econt or Speedy business account to loom21. Your online store can then deliver to the courier's offices
and lockers or to the buyer's door, at the courier's own prices. You create the waybill and print the label from the
sale, and loom21 shows you where the parcel is.

Couriers are included from the **Starter** plan.

> Shipping is charged to **your contract** with the courier, as it is today. loom21 only sends the courier the parcel's
> details on your behalf.

---

## 1. Connect your courier account

1. Go to **Settings → Couriers**.
2. Click **Connect Econt** or **Connect Speedy**. You can connect both, one account each.
3. Enter the **Username** and **Password** of your business account:
   - **Econt:** the login of your Econt business (e-Econt) account.
   - **Speedy:** the login for Speedy's web services. If you don't have one, ask your Speedy account manager to turn on
     API access for your contract.
4. Click **Test connection**. You should see **Connected** with your company's name. If the courier refuses, its own
   message is shown: check the username and password.
5. Fill in the **Sender** (see below) and the **Default parcel weight**, then **Save**.

Your password is stored encrypted and is never shown again. To change it, type a new one. Leave the field empty to keep
the saved one.

### Trying it out first

- **Econt** has a demo system. Turn on **Demo environment (test labels, nothing is shipped)** and use a login for
  Econt's demo system: waybills are only for testing, and nothing is picked up. Turn it off and enter your real login
  when you're ready.
- **Speedy** has no demo system. Speedy gives test accounts on request (write to your account manager). A test account
  works like a real one, so cancel any waybill you make while testing.

### Sender: where your parcels start

- **From an office:** you take parcels to that office yourself. Search by city or office name and pick it from the list.
- **Picked up from an address:** the courier collects from you.
  - **Econt** picks up from the city, street and number you enter here.
  - **Speedy** always picks up from the address in your Speedy contract. The address you enter in loom21 is only kept
    for your records. To change where Speedy picks up, contact Speedy.

The sender's **name** and **phone** go on every waybill.

### Parcel weight

The courier prices by weight. Give your products a **Weight** (one unit, in kg) on the product's screen, or in the
`WeightKg` column of the products import. An order then weighs what its products weigh, times their quantities. When a
product has no weight, loom21 adds the account's **Default parcel weight** once for that order, so a shop that never
fills in weights simply ships its standard parcel. A product with variants has a weight per variant, on each variant's
own screen. The total is rounded up to the next half kilo. You can change the weight of a single parcel when you create
its waybill.

### Turning an account off

Switch off **On (stores offer its shipping methods)** to stop offering that courier in your stores. Nothing is deleted,
and waybills you already made keep being tracked. An account can only be **deleted** when no shipping method uses it
and it has no waybills.

---

## 2. Offer courier delivery in your online store

1. Go to **Online store**, open your store and choose **Payments & shipping**.
2. Under **Shipping methods**, add a method and choose its **Type**:
   - **Courier office:** the buyer picks a city, then one of the courier's offices or lockers there.
   - **Courier to the door:** the buyer picks a city from the courier's list, then enters the street, number and any
     details (entrance, floor).
   - **Own price:** your own delivery, as before.
3. Choose the **Courier account** (Econt or Speedy).
4. Choose the **Price**:
   - **The courier's price:** the courier prices each order once the buyer has chosen where it goes, from its weight.
     The price you enter here is shown until then, and is charged if the courier doesn't answer. With 0, the method
     can't be chosen while the courier doesn't answer.
   - **Fixed (the price here):** the buyer pays your price wherever the parcel goes.
5. **Free over** (optional): delivery is free when the products come to at least this much, before VAT. The cart tells
   buyers how much more they need to add.
6. Tick **Allow cash on delivery** if buyers may pay the courier on delivery (cash on delivery must also be turned on
   as a way of paying).
7. **Save**.

A good start is two methods, for example "Econt to an office" (the courier's price) and "Econt to your door" (fixed or
the courier's price).

What the buyer sees: for courier methods, the buyer's **name and a phone number the courier can call** are required, so
the courier can arrange delivery. The confirmation page shows the office or address they chose.

> Courier methods show in your **online store** only. Buy buttons on other websites keep the shipping methods with your
> own price.

---

## 3. Send the parcel: create the waybill

Orders paid online, and cash-on-delivery orders once confirmed, become issued invoices. To send one:

1. Open the sale. In the **Waybill** panel, click **Create waybill**.
2. Everything is filled in from the order: the courier, the recipient's name and phone, the office or address the buyer
   chose, the weight and the contents. Check it and change anything you need. For a sale made in the app, pick the
   city from the courier's list if loom21 couldn't match it.
3. For cash on delivery, loom21 fills in **the amount the courier collects**: what is still due on the invoice. You
   can't type it, so it always matches the invoice.
4. Click **Create waybill**. The courier gives the waybill number at once. If the courier refuses, its own message is
   shown and nothing is saved.
5. Click **Print label**, print it (A6) and stick it on the parcel.

Good to know:

- A sale has **one active waybill** at a time. **Cancel waybill** works until the courier has picked up the parcel;
  after that, contact the courier.
- **"Courier price 6.30 EUR, charged 5.40 EUR"** under the waybill: the courier priced it differently from what the order charged for shipping (for
  example, because of the cash-on-delivery fee or a different weight). loom21 only shows the difference and never
  changes the invoice.
- The **Waybill** column in **Sales** shows each order's waybill status. The **Awaiting waybill** filter lists store
  orders with courier delivery that don't have a waybill yet: your list of parcels to send.

---

## 4. Tracking and cash on delivery

loom21 asks the courier about your parcels every 30 minutes. The status shows on the sale and in the **Waybill** column.
**Track** opens the courier's own tracking.

For cash-on-delivery orders, loom21 **never marks money as received or puts goods back in stock by itself**. It only
tells you what the courier reports:

- **Courier delivered** next to **Cash collected:** click **Cash collected** once the courier has paid you the money.
- **Courier returned it** next to **Parcel returned:** click **Parcel returned** when the parcel is back with you. The
  invoice is annulled or credited and the goods go back into stock.

**Receipts for cash on delivery:** ask your accountant how cash-on-delivery payments should be documented for your
business. loom21 doesn't send receipt details to the courier yet.

---

## 5. Privacy: tell your buyers

To deliver, the buyer's **name, phone number and delivery address** (or chosen office) are sent to the courier you use.
Add this to your store's privacy policy, for example:

> To deliver your order, we share your name, phone number and delivery address with the courier (Econt or Speedy).

---

## Questions

**Can I use Econt and Speedy at the same time?** Yes. Connect both and add shipping methods for each. Each sale's
waybill goes with the courier you choose in the waybill window.

**Why is the courier's price different from what the buyer paid?** The buyer sees the courier's price for a standard
parcel to that place. The waybill may cost more with cash on delivery, a heavier parcel or extra services. The waybill
then shows both prices on the sale.

**The courier doesn't answer. What happens?** In the store, methods with **The courier's price** use the price you
entered on the method (or can't be chosen, if it is 0). Orders are never lost. Creating a waybill shows the error, and
you can try again a minute later.

**Do I have to use loom21 for waybills?** No. You can keep making waybills in the courier's own system. The courier
methods in your store still work.
