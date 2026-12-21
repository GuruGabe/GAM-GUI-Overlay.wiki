For Google Workspace resellers: customers, orders and subscriptions.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

**Customers**

- [List channel customers - CSV/Sheet](#list-channel-customers---csvsheet)
- [Reseller customer info](#reseller-customer-info)
- [Create a reseller customer](#create-a-reseller-customer)
- [Update a reseller customer](#update-a-reseller-customer)
- [List channel customer entitlements - CSV/Sheet](#list-channel-customer-entitlements---csvsheet)

**Subscriptions**

- [List reseller subscriptions - CSV/Sheet](#list-reseller-subscriptions---csvsheet)
- [Reseller subscription info](#reseller-subscription-info)
- [Create a reseller subscription](#create-a-reseller-subscription)
- [Change a subscription's seats](#change-a-subscriptions-seats)
- [Change a subscription's renewal setting](#change-a-subscriptions-renewal-setting)
- [Change a subscription's plan](#change-a-subscriptions-plan)
- [Suspend, activate, or start paid service (DESTRUCTIVE)](#suspend-activate-or-start-paid-service-destructive)
- [Cancel, downgrade, or transfer a subscription (DESTRUCTIVE)](#cancel-downgrade-or-transfer-a-subscription-destructive)

**Channel catalog**

- [List channel offers - CSV/Sheet](#list-channel-offers---csvsheet)
- [List channel products - CSV/Sheet](#list-channel-products---csvsheet)
- [List channel SKUs - CSV/Sheet](#list-channel-skus---csvsheet)

---

## Customers

### List channel customers - CSV/Sheet

Prints the customers in your Channel Services (reseller) account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print channelcustomers [todrive]
```

### Reseller customer info

Shows a customer's details on your reseller account.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |

```
gam info resoldcustomer <Customer domain or ID>
```

### Create a reseller customer

Creates (or transfers in, with the customer's transfer token) a customer on your reseller account.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain | Yes |  |
| Customer auth (transfer) token | Yes |  |
| Alternate (non-domain) email | Yes |  |
| Organization name | Yes |  |
| Contact name | Yes |  |
| Phone | Yes |  |
| Street address | Yes |  |
| City | Yes |  |
| State / region | Yes |  |
| ZIP / postal code | Yes |  |
| Country code e.g. US | Yes |  |

```
gam create resoldcustomer <Customer domain> customer_auth_token <Customer auth> email <Alternate> name <Organization name> contact <Contact name> phone <Phone> address1 <Street address> city <City> state <State / region> zipcode <ZIP / postal code> country <Country code>
```

### Update a reseller customer

Changes a customer's details. Put the changes in the box, e.g. contact "Jane Doe" phone 555-0100 email admin@example.org

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| Changes (required, see example) | Yes |  |

```
gam update resoldcustomer <Customer domain or ID>
```

### List channel customer entitlements - CSV/Sheet

Prints the entitlements (what each customer is licensed for) in your Channel Services account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print channelcustomerentitlements [todrive]
```

## Subscriptions

### List reseller subscriptions - CSV/Sheet

Prints the subscriptions you manage as a reseller, across your customers.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print resoldsubscriptions [todrive]
```

### Reseller subscription info

Shows one subscription (plan, seats, renewal, status).

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |

```
gam info resoldsubscription <Customer domain or ID> <License name or SKU>
```

### Create a reseller subscription

Adds a subscription for a customer with a plan and seat count.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |
| Plan | Yes | Choose: Annual, paid monthly; Annual, paid yearly; Flexible; Trial; Free. |
| Seats | Yes |  |

```
gam create resoldsubscription <Customer domain or ID> sku <License name or SKU> plan <Plan> seats <Seats>
```

### Change a subscription's seats

Changes the number of seats on a customer's subscription.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |
| New seat count | Yes |  |

```
gam update resoldsubscription <Customer domain or ID> <License name or SKU> seats <New seat count>
```

### Change a subscription's renewal setting

Sets what happens at the end of an annual commitment.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |
| Renewal | Yes | Choose: Auto-renew, paid monthly; Auto-renew, paid yearly; Renew current users, paid monthly; Renew current users, paid yearly; Switch to pay as you go; Cancel at end of term. |

```
gam update resoldsubscription <Customer domain or ID> <License name or SKU> renewal <Renewal>
```

### Change a subscription's plan

Moves a customer's subscription to a different plan.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |
| New plan | Yes | Choose: Annual, paid monthly; Annual, paid yearly; Flexible; Trial. |

```
gam update resoldsubscription <Customer domain or ID> <License name or SKU> plan <New plan>
```

### Suspend, activate, or start paid service (DESTRUCTIVE)

Suspends or re-activates a subscription, or converts a trial to paid service.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |
| Action | Yes | Choose: Suspend; Activate; Start paid service (end the trial). |

```
gam update resoldsubscription <Customer domain or ID> <License name or SKU> <Action>
```

### Cancel, downgrade, or transfer a subscription (DESTRUCTIVE)

Ends a subscription on your reseller account: cancel it, downgrade it, or transfer the customer to buying directly from Google.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Customer domain or ID | Yes |  |
| License name or SKU | Yes |  |
| How | Yes | Choose: Cancel; Downgrade; Transfer to direct billing. |

```
gam delete resoldsubscription <Customer domain or ID> <License name or SKU> <How>
```

## Channel catalog

### List channel offers - CSV/Sheet

Prints the offers available in your Channel Services account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print channeloffers [todrive]
```

### List channel products - CSV/Sheet

Prints the products available in your Channel Services account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print channelproducts [todrive]
```

### List channel SKUs - CSV/Sheet

Prints the SKUs available in your Channel Services account.

Only reads - Results to screen, Google Sheet or CSV.

```
gam print channelskus [todrive]
```
