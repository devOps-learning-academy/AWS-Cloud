## **1. Domain Name vs Hosting**

**Domain Name:** A human-readable address used to access a website.

Example: `www.amazon.com`

**Hosting:** The server or cloud infrastructure where website files and application code are stored and executed.

Example: AWS EC2, S3, or other hosting services.

**Interview answer:** A domain name is the website's address, whereas hosting is where the website's application and data reside. DNS connects the domain name to the hosting infrastructure.

## **2. Hosted Zone – English Explanation**

A **Hosted Zone in AWS Route 53** is a container where we manage all DNS records for a particular domain.

For example, if we have `vasanth.com`, its hosted zone contains records such as:

- A record – Maps domain to an IP address.
- CNAME – Maps one domain name to another.
- MX – Defines mail servers.
- NS – Defines authoritative nameservers.
- SOA – Contains DNS zone information.

**Interview answer:** A hosted zone is a container for managing DNS records of a domain. Route 53 uses these records to direct incoming requests to the appropriate AWS resources.

Two types:

- Public Hosted Zone – Resolves domain names over the internet.
- Private Hosted Zone – Resolves domain names within associated VPCs.

## **3. DNS Architecture**

[How does the Domain Name System (DNS) lookup work?](https://images.openai.com/static-rsc-4/XlxWt99vEubl3TYkI0TOS2L_ScYVN6bHjp606zxQCB3w9ycfAwDFM7bcRArZuQchn5OuJWxoz_RsCqhR6ohoRxg64bMJLdfHv0wFRvGhsqHIeSO47W5_kAm6vrD2nxOfWwpit0pRy0tHBc4K_jGpUKQ-UuBbcpOgSV85UiCdMNk?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/how-does-the-domain-name-system-dns?utm_source=chatgpt.com)

**DNS converts domain names into IP addresses.**

Example: User enters `www.amazon.com`.

1. Browser checks its DNS cache.
2. Request goes to the recursive DNS resolver.
3. Resolver contacts the Root DNS server.
4. Root directs it to the `.com` TLD server.
5. TLD directs it to Amazon's authoritative nameserver.
6. Authoritative nameserver returns the IP address.
7. Browser connects to the destination server.

**AWS connection:** Route 53 can act as the authoritative DNS service and return the destination of your application, such as an ALB.

## **4. Nameserver, SOA and DNS Records**

**Nameserver (NS):**

Identifies which DNS servers are authoritative for a domain.

Example: Route 53 provides four NS records when we create a hosted zone.

**SOA (Start of Authority):**

Contains administrative information about the DNS zone, such as:

- Primary nameserver.
- Administrator information.
- Serial number.
- Refresh and retry intervals.
- Expiration and minimum TTL values.

**Important DNS records:**

| Record | Purpose                                                |
| ------ | ------------------------------------------------------ |
| A      | Domain → IPv4 address                                  |
| AAAA   | Domain → IPv6 address                                  |
| CNAME  | Domain → Another domain                                |
| MX     | Specifies mail servers                                 |
| NS     | Specifies authoritative nameservers                    |
| SOA    | Contains zone administrative information               |
| TXT    | Stores text information; used for verification and SPF |
| PTR    | IP address → Domain name                               |
| SRV    | Specifies service location and port                    |

## **5. How to Connect AWS Hosted Zone to GoDaddy**

[Jupyter Deploy: Create a JupyterLab application with real-time collaboration in the cloud in minutes | AWS Open Source Blog](https://images.openai.com/static-rsc-4/kgE7aosrSXpjRY5xCTtH0Vw6g6eAnVnO17VtOWHjCQ_-i1YZbqnM2OS2s-Z_vlaoWwdmx5A8JqxwEUqVV7huW0VBkoxzyDfUJUFFtzaB4pkp_lu9nlUqRIAqKggvsYzC1vInL1o4rS4Vp-TnE985A0gq3Rdr8TgicfKprCq1Sks?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/opensource/jupyter-deploy-create-a-jupyterlab-application-with-real-time-collaboration-in-the-cloud-in-minutes/?utm_source=chatgpt.com)

**Scenario:** Domain purchased from GoDaddy, but DNS management is required through AWS Route 53.

Follow these steps:

1. Purchase a domain from GoDaddy.
2. Open AWS Route 53.
3. Create a Public Hosted Zone using your domain name.
4. Route 53 automatically generates four NS records.
5. Copy all four nameserver values.
6. Open GoDaddy → Domain Settings → DNS / Nameservers.
7. Select Custom Nameservers.
8. Replace GoDaddy's nameservers with the four Route 53 nameservers.
9. Save the changes.
10. Manage DNS records through Route 53.

[How to Change Nameservers in GoDaddy (7 Steps)](https://images.openai.com/static-rsc-4/wbmlm1TWqQ6jJZZGw1bewXOUhklBRc0y9Con8DOmD-6HtHuVzS797yK42Tt8iA9xAgc5GOjnKL3dEcEKrnKMqo18dd-6mBrGUtpebdaNerHrLckR1T1omYWRFMY5uG0-6Wm0jsOG3yh1TjtzlpbFWyrDNBJAxQ-JZz_nTHQdNHI?purpose=inline)

[hostingadvice.com](https://www.hostingadvice.com/how-to/change-nameservers-in-godaddy/?utm_source=chatgpt.com)

**Important:** GoDaddy remains the domain registrar, while Route 53 becomes the authoritative DNS provider.

After DNS propagation, you can create an A Alias record in Route 53 pointing your domain to an AWS ALB.

## **6. Route 53 Routing Policies**

Routing policies determine how Route 53 responds to DNS queries.

| Policy            | Purpose                                      | Example                                     |
| ----------------- | -------------------------------------------- | ------------------------------------------- |
| Simple            | Routes to one destination                    | One ALB                                     |
| Weighted          | Distributes traffic based on percentage      | 90% old version, 10% new version            |
| Latency           | Routes to lowest-latency Region              | Mumbai or Singapore                         |
| Failover          | Primary and secondary routing                | Mumbai primary, Singapore DR                |
| Geolocation       | Routes based on user's location              | Indian users → India endpoint               |
| Geoproximity      | Routes based on geographic distance and bias | Shift traffic toward a particular Region    |
| Multivalue Answer | Returns multiple healthy IP addresses        | Multiple application endpoints              |
| IP-based          | Routes based on user's IP range              | Different endpoints for different IP ranges |

**Important interview scenarios:**

- Canary deployment → Weighted routing.
- Disaster recovery → Failover routing.
- Global application performance → Latency routing.
- Country-specific content → Geolocation routing.
- Gradual traffic migration → Weighted routing.

## **7. What is Alias Record?**

An **Alias record** is an AWS Route 53-specific DNS record that maps your domain name directly to supported AWS resources.

Example:

`www.vasanth.com → Application Load Balancer`

Instead of manually entering an IP address, we select the ALB as the Alias target.

**Supported targets include:**

- Application Load Balancer
- Network Load Balancer
- CloudFront
- S3 website endpoints
- API Gateway

**Alias vs CNAME:**

| Alias                                                                  | CNAME                            |
| ---------------------------------------------------------------------- | -------------------------------- |
| AWS Route 53-specific                                                  | Standard DNS record              |
| Points to AWS resources and supported DNS targets                      | Points to another domain name    |
| Supports root domain (`vasanth.com`)                                   | Cannot be used at root domain    |
| No additional Route 53 query charge for Alias queries to AWS resources | Normal DNS query pricing applies |

**Interview answer:** Alias records allow us to map a domain directly to AWS resources like ALB or CloudFront without hardcoding IP addresses. Unlike CNAME, Alias supports the root domain.

## **Quick Revision – Interview Confidence Test**

Try answering these without looking at the explanations.

### Advanced topics

- Health checks
- DNSSEC
