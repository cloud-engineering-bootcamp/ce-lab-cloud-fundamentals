# Student Solution

Name:Faramarz Karamizadeh

GitHub Username:f-karamizadeh

---

# Part 1

### What is cloud computing?

Cloud computing is the on-demand delivery of computing services—including servers, storage, databases, networking, software, and analytics—over the internet ("the cloud") with pay-as-you-go pricing instead of buying and maintaining physical data centers.

### Three advantages

1. Cost Efficiency: Eliminates the massive upfront expense of buying hardware and software; you only pay for the resources you actually use.

2. Speed and Agility: Vast amounts of computing resources can be launched in minutes with a few clicks, allowing businesses to  and deploy faster.

3. Global Scale: Ability to scale resources elastically—meaning delivering the right amount of IT resources (like more or less storage/bandwidth) right when needed from anywhere in the world.

### Two challenges

1. Security and Privacy Risks: Entrusting sensitive company and user data to a third-party provider, which requires strict access management to prevent breaches or compliance violations.

2. Downtime and Internet Dependency: Since cloud services run entirely over the internet, any unexpected outage from the cloud provider or a loss of local connectivity can completely block access to critical workloads.

---

# Part 2

| Scenario | IaaS | PaaS | SaaS | Why? |
|-----------|------|------|------|------|
| Hosting your own web server |x | | | You need full control over the underlying operating system, web server configuration (like Apache/Nginx), and networking.|
| Gmail | | | x| It is a fully completed software product ready for end-users, requiring zero technical management or deployment.|
| Developing a web application without managing servers | |x | |The provider manages the server, OS, and runtime environment, allowing you to focus entirely on writing and deploying code. |
| Virtual machine for testing |x | ||You need raw, flexible computing power where you can spin up, configure, and tear down different operating systems from scratch. |
| Microsoft 365 | | | x| It is a subscription-based, ready-to-use software suite hosted and maintained entirely by the vendor.|

---

# Part 3

| Responsibility | AWS | Customer |
|---------------|------|----------|
| Physical servers |x | |
| Operating system | | x|
| IAM | |x |
| Data | | x|
| Security Groups | | x|
| Application Code | | x|

---

# Part 4
Which deployment model would you recommend?

Explain your answer.
Scenario 1

A startup wants the lowest cost and needs to launch quickly.

### Startup
Recommendation: Public Cloud

Explanation: Public cloud providers (like AWS) allow startups to launch resources in minutes with zero upfront hardware costs. They pay only for what they use (Pay-as-you-go), making it the cheapest and fastest way to get a product to market.


Scenario 2

A hospital stores highly sensitive patient records.

### Hospital

Recommendation: Private Cloud (or On-Premises)

Explanation: Hospitals deal with strict regulatory healthcare laws and highly confidential patient data. A private cloud provides dedicated infrastructure completely isolated from other organizations, offering maximum control over security, data residency, and privacy.

Scenario 3

A bank wants to keep customer data on-premises but run its website in AWS.

### Bank

Recommendation: Hybrid Cloud

Explanation: A hybrid cloud model connects a bank's on-premises private infrastructure with a public cloud. This allows the bank to safely keep its core customer databases on local servers for strict compliance, while leveraging the public cloud (AWS) to host and easily scale its public-facing website.

---

# Part 5

Imagine your company currently owns physical servers.

Describe three reasons why moving to AWS could help the business.

Massive Cost Savings (No Upfront Hardware): Eliminate heavy capital expenses (CapEx) on physical servers and data center maintenance. With AWS, I switch to a flexible, pay-as-you-go monthly model (OpEx), paying only for what I actually use.

Zero Hardware Maintenance Overhead: My IT team stops wasting time replacing broken hard drives, managing power backups, or fixing server hardware. AWS handles all physical infrastructure, freeing our engineers to focus entirely on improving our software and business logic.

Instant Scaling & Higher Uptime: Instead of waiting weeks to buy and configure a new physical server for a traffic spike, AWS automatically scales my resources up or down in seconds. Plus, backing up data across multiple physical zones guarantees our website stays online even during failures.
---

# Reflection

1. Which cloud service model interests you most?
I think PaaS (Platform as a Service) is the most interesting model. It strikes the perfect balance for development—giving you the power to deploy code instantly without wasting time configuring underlying operating systems, networks, or managing physical server maintenance.

2. Which concept was hardest to understand?
The exact mechanics of a true Private Cloud can be tricky at first. It is easy to mistake a standard room full of physical servers (a traditional data center) for a private cloud. Understanding that a private cloud requires software automation layers (like OpenStack or VMware) to mimic AWS-like elasticity and self-service on local hardware takes some mental shifting.

3. What surprised you most about cloud computing?
The massive scale of the AWS Shared Responsibility Model is eye-opening. It is surprising to realize that even if you launch a virtual server (EC2), AWS only protects the physical hardware, while everything inside—including OS security patches, firewall rules (Security Groups), and the application code itself—is 100% the customer's job to secure.

---

# Bonus

Research one AWS service you have never heard of.

Describe:

- What it does
- Which service model it belongs to
- One real-world use case

...