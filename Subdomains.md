# Subdomains

As of spring 2024, the LGCU website committee also provides subdomains to LGCU members.

## Policy

The subdomain policy is hosted at <https://lgcu.ca/domains/>.

## Editing DNS records for lgcu.ca

Any member of the website committee with access to the Client Area of our domain registrar can edit [DNS records](https://www.cloudflare.com/learning/dns/dns-records/) in order to provide LGCUers with custom subdomains. If you are a member who does not have access, contact the committee's contactperson, who should have access.

There are two versions of our registrar's client area, and the steps to access DNS management are slightly different depending on which you are using. The Classic Client Area will eventually be phased out at some point, so it is recommended to use the New Client Area, although it is less intuitive to access the DNS manager through the new one.

**As of October 2025 the steps to edit the DNS using the New Client Area are not working so you need to use the Classic Client Area.** If the Classic Client Area is phased out it will be necessary to contact customer support to fix this, or switch to another registrar.

### New Client Area

1. Log in to the Client Area at <https://clients.whc.ca>.
2. Click the "Manage" button next to "lgcu.ca" under Domains.
3. Click the gear icon at the top right, next to the "Renew" button, then click "Advanced DNS Manager".
4. Ignore the message about hosting and click on the text "Click here" to use the DNS manager.

### Classic Client Area

1. Log in to the Client Area at <https://clients.whc.ca>.
2. Click on "Domains" -> "My Domains" in the top navigation bar. You should be automatically taken to the lgcu.ca DNS editing page because we only have one domain.
3. In the left sidebar, click "Manage DNS".

### Editing DNS records

Setting up a subdomain for an LGCU member usually just involves creating a CNAME record pointing to their website. For example, if Wug Wugson wants the subdomain `wug.lgcu.ca` to point to their GitHub Pages site at `wug.github.io`, you would enter a CNAME record at the address `wug` with the value `wug.github.io`. However, the instructions differ by hosting provider. For example, Google Sites requires a TXT record to verify domain ownership. Each provider should have documentation explaining how this works; ask the member to send this to you so you know what records to enter.

Once you know what records to enter, you can add them using the DNS manager. It is recommended to set a TTL of 300 in case emergency changes are needed.