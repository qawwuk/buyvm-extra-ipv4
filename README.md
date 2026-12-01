# buyvm extra ipv4: how much does a second IP cost, how do you order it, and when is $2/month a waste? (full SLICE and High Volume plan table)

An additional IPv4 address on BuyVM costs **$2.00 per month** and is available in all locations: Las Vegas, New York and Luxembourg. BuyVM's own wiki lists it as an add-on that "can be ordered at any time in the client portal," so there is no separate signup and no published approval step to work through.

Every KVM Slice and High Volume plan already includes one IPv4, which makes the $2 a recurring charge stacked on top of your plan price. The rest of this article covers the part the price list doesn't show: what that $2 does to a $24/year plan over twelve months, how a plain extra IPv4 differs from the $3 DDoS-filtered IP and the two networking add-ons above it, and the situations where you should keep your money.

## Quick version

> Most people adding a second address are on SLICE 1024 or larger and need exactly one more. SLICE 1024 is $3.50/month, so the add-on brings you to $5.50/month. On SLICE 512 at $24.00/year, the same $2/month add-on takes the total to $48.00/year, exactly double.
>
> 👉 [See BuyVM's current plan pricing and add-ons](https://my.frantech.ca/aff.php?aff=7343)

## All BuyVM KVM plans, with the extra IPv4 in context

| Plan | What you get | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| SLICE 512 | 1 fair-share core, 512 MB RAM, 10 GB SSD, unmetered bandwidth, 1 IPv4 | $24.00 | per year | [Order SLICE 512](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 fair-share core, 1024 MB RAM, 20 GB SSD, unmetered, 1 IPv4 | $3.50 | per month | [Order SLICE 1024](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 1 fair-share core, 2048 MB RAM, 40 GB SSD, unmetered, 1 IPv4 | $7.00 | per month | [Order SLICE 2048](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 1 **dedicated** core, 4096 MB RAM, 80 GB SSD, unmetered, 1 IPv4 | $15.00 | per month | [Order SLICE 4096](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 2C | 2 cores, 8 GB RAM, 160 GB SSD, unmetered 1000 Mbps | $30.00 | per month | [Order High Volume 2C](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 3C | 3 cores, 12 GB RAM, 240 GB SSD, unmetered 1000 Mbps | $45.00 | per month | [Order High Volume 3C](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 4C | 4 cores, 16 GB RAM, 320 GB SSD, unmetered 1000 Mbps | $60.00 | per month | [Order High Volume 4C](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 5C | 5 cores, 20 GB RAM, 400 GB SSD, unmetered 1000 Mbps | $75.00 | per month | [Order High Volume 5C](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 6C | 6 cores, 24 GB RAM, 480 GB SSD, unmetered 1000 Mbps | $90.00 | per month | [Order High Volume 6C](https://my.frantech.ca/aff.php?aff=7343) |
| High Volume 7C | 7 cores, 28 GB RAM, 560 GB SSD, unmetered 1000 Mbps | $105.00 | per month | [Order High Volume 7C](https://my.frantech.ca/aff.php?aff=7343) |

Every plan in that table ships with **one** IPv4 address. The extra one is $2.00/month on top, in any of the three locations, and it does not change the plan itself.

## How much does an extra IPv4 actually cost over a year?

$2.00/month is $24.00/year per address. That number is fixed, but its weight depends entirely on the plan it sits next to:

- **SLICE 512:** $24.00/year becomes $48.00/year. The address costs as much as the server.
- **SLICE 1024:** $3.50/month becomes $5.50/month, or $42 to $66 a year, a 57% increase.
- **SLICE 2048:** $7.00 becomes $9.00/month, or $84 to $108 a year.
- **SLICE 4096:** $15.00 becomes $17.00/month, about 13% more.
- **High Volume 2C:** $30.00 becomes $32.00/month, roughly 7% more.

The pattern is the thing worth internalizing: an extra IPv4 is priced like a small VPS, so it only makes sense on top of a plan that already costs meaningfully more than it. Add three extra addresses on a SLICE 512 and you're paying $96 a year for a $24 server.

👉 [Pick a SLICE plan first, then add the IPv4 from the client portal](https://my.frantech.ca/aff.php?aff=7343)

## Extra IPv4 vs DDoS-protected IP vs BGP session vs Anycast protection

BuyVM sells four IP-related add-ons, and they do different jobs at very different prices.

| Add-on | Price | What it does | Requirements |
| --- | --- | --- | --- |
| Additional IPv4 address | $2.00/month | One more plain address on your service, all locations | None published |
| DDoS Protection | $3.00/month per protected IP | IPv4 with Layer 4–7 filtering (ICMP, SYN, SYN spoofed, UDP, reflection attacks), all locations | None published |
| DDOS Protected BGP Session | $50.00/month | Announce your own address space, AnyCast available, all locations | A KVM Slice **and** your own IP addresses |
| Anycast IP DDOS Protection | $5.00/month | Filtering for an anycast address you already run, powered by Cloudflare Magic Transit | An active Anycast IP address |

Two things trip people up here. First, a $2 extra IPv4 and a $3 filtered IP are listed as separate line items with separate prices. BuyVM's wiki does not describe how they combine, and it does not say whether an additional IPv4 arrives already filtered. So the common assumption that $2 plus $3 buys you "a protected extra IP for $5" is not something the documentation supports. If filtering on the second address is the reason you're buying it, confirm that before you order.

Second, the two expensive options are for people with their own addressing. The $50/month BGP session requires your own IP block, and the $5/month Anycast protection requires an anycast address already in place. Neither is a way to get a second IP on a single slice.

If your actual problem is being attacked, the $2 address does nothing for you. The $3 per-IP filtering is the line item that addresses it.

## How to add the address

Order it in the client portal. That is the full extent of the official instruction, and it means you can add an address to a server you've had running for a year just as easily as at signup, without rebuilding anything.

Once it's issued, configuration happens inside the VM. BuyVM's KVM documentation gives the pattern for manual IPv4 setup: netmask `255.255.255.0` and a gateway formed from the first three octets of your main IP plus `.1`. The same page lists per-location resolvers if you need them. Linux images don't always pick up the second address over DHCP, so expect to add a static stanza rather than assume it appears.

There is a second, unrelated way to end up with more IPv4 on BuyVM. A user-written walkthrough from 2024 describes setting up IPv6 BGP peering with a VM in each location, after which BuyVM provides a free /32 IPv4 for an anycast network. The address is assigned through Networking, then Floating IP Addresses, then "Assign Anycast IP Address," and configured on each VM as an `eth0:anycast` interface before restarting networking. That mechanism is separate from the $2/month add-on, and no source describes how the two relate, so treat them as different tools rather than a cheaper path to the same thing.

## When a second IPv4 isn't worth $24 a year

A lot of people buy an extra IP for reasons that a hostname or a port would solve. If you're running one website, one control panel, or one game server and simply need more services reachable, SNI, ports and subdomains cover it at zero cost. The server doesn't care.

The add-on earns its money when the address itself is the point:

- **Separate TLS identities where SNI won't do**, such as legacy clients or per-client certificate separation.
- **Mail sending identity.** Each address carries its own reputation, so a second IP isolates outbound mail from a busy web workload.
- **IP-based access rules.** Client firewalls and partner allowlists that whitelist a specific address, not a hostname.
- **Multiple distinct services that must not share an address** for policy or tenant reasons.

If none of those describes you, $24 a year buys nothing you can use.

👉 [Start with the $3.50/month SLICE 1024 if you're unsure](https://my.frantech.ca/aff.php?aff=7343)

## Which plan to pair it with

The pricing makes the choice fairly mechanical:

- **SLICE 512 ($24/year)** only makes sense for tiny workloads: a single lightweight site, a DNS resolver, a jump host. Skip DirectAdmin on it. BuyVM bundles DirectAdmin free with every KVM slice, but the panel's own documentation recommends at least 1 GB of RAM. A 512 MB slice also tends to need sysctl buffer tuning for decent network throughput, per BuyVM's own KVM notes.
- **SLICE 1024 ($3.50/month)** is the cheapest comfortable option and the one to pick if you're adding an IP and plan to run anything real. With the add-on you're at $5.50/month.
- **SLICE 2048 ($7/month)** is the sane default for a small stack: web server plus database plus a panel.
- **SLICE 4096 ($15/month)** is the only SLICE tier with a dedicated core rather than fair-share scheduling. Buy it when CPU contention is the actual problem.
- **High Volume plans ($30–$105/month)** are for bandwidth-heavy workloads with a 1000 Mbps unmetered pipe, and at those prices the $2 add-on is noise.

One policy to weigh before ordering: **BuyVM only allows upgrading to a larger plan, not downgrading**, because shrinking a drive can fail and lose data. Buying the smaller plan "to try it" and moving up later costs you the difference plus a migration; buying correctly the first time costs nothing extra.

👉 [Compare the SLICE tiers and order the one you need](https://my.frantech.ca/aff.php?aff=7343)

## FAQ

**Is the $2.00 a one-time fee or monthly?**
Monthly. It's listed as "$2.00 / month" in the add-ons table, and no setup fee appears anywhere in that list.

**Is the extra IPv4 available in every location?**
Yes. The wiki marks it "Available in all locations," which today means Las Vegas, New York and Luxembourg.

**What's the difference between the $2 extra IPv4 and the $3 DDoS protection?**
The $2 one is a plain additional address. The $3 one is a per-IP filtering service covering Layer 4–7 attacks, including ICMP, SYN, spoofed SYN, UDP and reflection floods, and it's available in all locations. They're separate purchases.

**How many IPv4 addresses come with a plan?**
One, on every SLICE tier and every High Volume plan. Anything beyond that is the $2/month add-on.

**Can I add an address to a server I already have?**
Yes. BuyVM's wiki states these upgrades can be ordered at any time in the client portal, which covers existing services as well as new orders.

## Before you order

The decision rule, in one pass: on SLICE 512, think hard about whether you need the address at all, because it doubles a $24/year bill. On SLICE 1024 through 2048, add one if you have a concrete reason (mail reputation, TLS separation, allowlisting) and skip it otherwise. On SLICE 4096 and High Volume, $24 a year is small enough that convenience wins.

Two things to confirm at checkout: the location you're ordering into, since the add-on is available everywhere but your data isn't portable across facilities, and your billing cycle, since you can't downgrade later. If filtering on the new address matters, ask about it before paying, because the published documentation doesn't answer that question.

👉 [Order a BuyVM KVM slice and add your extra IPv4 in the client portal](https://my.frantech.ca/aff.php?aff=7343)
