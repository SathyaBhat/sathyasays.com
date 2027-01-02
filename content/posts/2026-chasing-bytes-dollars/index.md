+++
title = "2026: A Year of Chasing Bytes and Dollars"
author = "Sathyajith Bhat"
type = "post"
date = "2027-01-01"
url = "2026-year-in-review"
summary = "A look back at what I worked on in 2026 - cloud cost visibility, storage cleanups, Kubernetes migrations, perf testing and a whole lot of Claude."
categories = ["Cloud"]
tags = ["aws", "finops", "kubernetes", "s3", "year-in-review"]
+++

_Thumbnail Photo by [Immo Wegmann](https://unsplash.com/@tinkerman?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/photos/silver-and-gold-round-coins-lLRm3S-7Kfw?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)_

It's that time of the year again where everyone looks back at what they did. I don't usually write these, but 2026 was a busy year and I figured it'd be nice to write it all down before I forget. Most of my work this year revolved around one theme - cloud cost efficiency. A lot of my year was spent finding those inefficiencies and, more importantly, building things so that other people could find them too.

Here's a run through of the things I worked on.

### Making S3 costs visible

If you've ever looked at an S3 bill for a large organization, you'll know the problem - you can see that storage is expensive, but not _why_. Bucket level numbers are not enough when a single bucket holds petabytes of data written by a dozen different jobs.

I built an internal tool that breaks S3 costs down by bucket and by prefix, and shows who owns what and approximate costs by prefix. A lot of this was powered by [S3 Storage Lens advanced metrics](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_basics_metrics_recommendations.html#storage_lens_basics_metrics_selection) - I wrote about [querying the Storage Lens exports with Athena](/2026/03/25/querying-s3-storage-lens-metrics-with-athena/) earlier this year.

The tooling was the easy part. The harder part was taking the data to the teams that owned the buckets, and working with them to add lifecycle policies and clean up data nobody needed anymore. A lot of it is because teams themselves aren't aware of how the datasets are used, so a lot of time was spent trying to understand if we need that data set at all.  I also got to share some feedback on the Storage Lens experience directly with the AWS S3 team, which was a nice bonus.

### From DynamoDB tables to the snapshot graveyard

The year started with some good old fashioned cleanup. Armed with lots of tokens, I started working with Claude to identify unused resources. First up was DynamoDB. I found a table that was being written to but not read from.  Other tables still had provisioned capacity sized for traffic they hadn't seen in a long time. It didn't take long to verify that this was unused. This cleanup was then extended to other resources - a bunch of orphaned EBS snapshots, unused RDS instances, CloudWatch Log Groups and so on.

### Moving Tableau Bridge off Windows VMs and onto Kubernetes

We ran [Tableau Bridge](https://help.tableau.com/current/online/en-us/qs_refresh_local_data.htm) on a handful of large Windows EC2 instances. Tableau Bridge is a free, self-managed proxy client that lets Tableau Cloud connect to and refresh data sitting in private networks. I wrote the RFC and led the migration to a containerised Linux deployment running on EKS. We did it in phases - research, containerise, sandbox, prod pilot, full migration and then rightsizing. Although I originally thought the migration would be a fairly simple change, it ended up being a lot more work than expected. Tableau Bridge, although now available as a Docker image and for Linux, is still a Windows first product. The Linux version has a lot of rough edges, and the documentation is sparse. I spent a lot of time debugging issues that were caused by the Bridge client itself, rather than our deployment. The savings ended up being about twice what we had targeted in the RFC, which is always a nice surprise.

### Turning a 5 day perf test into a button click

Choosing the right EC2 instance type for a storage heavy database workload matters a lot when you run a large fleet. Before this year, benchmarking a new instance type was a manual, 3-5 day exercise.

I designed and built a framework that does it in one trigger. It's a [Temporal](https://temporal.io/) workflow that:

- provisions an EC2 instance from a pre-baked AMI
- runs an [FIO](https://fio.readthedocs.io/) burn-in across a range of overprovisioning settings
- collects the steady state metrics and publishes the results
- tears everything down once done

Temporal turned out to be a great fit for this. Long running, multi-step workflows with retries and cleanup are exactly what it's built for.

### Taking an MCP server to production

Earlier in the year, my manager had two MCP servers for querying cloud cost data that ran only on his laptop. They were really useful, and everyone wanted them. I took them and turned them into a single production MCP server with proper authentication, that works with Claude Code, opencode and Codex.

Now anyone in engineering can ask questions like "why did my team's spend go up last week?" in plain English, and get an answer backed by actual billing data. If you liked my post on [using Amazon Q Developer to query AWS resources](/amazon-q-developer-chat-adhoc-querying/), this is that idea, applied to cost data. It also paid for itself in an unexpected way, which I talk about [further down](#the-waf-bill-that-showed-up-out-of-nowhere).

### Claude skills, everywhere

Speaking of AI - I spent a good amount of time this year building [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills). These are packaged instructions that teach Claude how to do a specific task the way your team does it - checking S3 lifecycle policies, attributing NAT gateway traffic, triaging vulnerability tickets, writing sprint reviews and more.

I packaged them as two plugins - one for my team and one for the wider engineering org. Soon enough, my teammates were contributing their own skills to the plugin, and it became the team's shared skills repo. so that's enabled us not having to re-do the same work over and over again.

A couple of other places where AI made its way into our day to day:

- **AI summaries on infrastructure merge requests.** Our infrastructure-as-code pipeline now posts a plain English summary of what a change will actually do, next to the raw diff. Reviewers can see "this adds a bucket policy that allows X" without having to read 400 lines of generated JSON.
- **Asking cost questions over the data warehouse.** I prototyped a [Databricks Genie](https://docs.databricks.com/en/genie/index.html) space over our cost data in Unity Catalog, and connected it to the cost MCP server. This lets the MCP answer questions that need ad hoc SQL, not just the queries we built in advance.

### The WAF bill that showed up out of nowhere

This one is my favourite story of the year, mostly because I wasn't looking for it.
I was giving a demo of the cost MCP server, and I wanted a nice "let's see what changed" example. So I asked it which accounts had seen a jump in spend recently. One account came back with a new five figure monthly charge for AWS WAF. That same WAF had cost $0 in requests for the previous twelve months. So much for a smooth demo. :-)

Naturally, my first thought was that our traffic had gone up. So I kept asking the MCP questions, right there in the demo. Which usage types were new? When did they start? Had request volume changed? Traffic hadn't changed - request volume was flat, within 0.2% of the month before. The new charges came from a usage type that hadn't existed on our bill before, with `ShieldProtected-Capped` in its name.

That name was the clue, and it led to [AWS Shield Advanced](https://aws.amazon.com/shield/). Shield Advanced used to include WAF request charges for protected resources at no extra cost. AWS changed that to a cap of 50 billion requests a month, per payer account, starting at your next Shield Advanced renewal. AWS announced it on the Personal Health Dashboard about a year before, and nobody on our side noticed it. Our renewal came up, we went over the cap a week into the month, and the charges began. AWS's account team later confirmed this.

Without the MCP, this charge would probably have sat in the bill for months, until someone noticed the trend. Instead, it took a few questions in plain English during a demo that had nothing to do with WAF. That is exactly why we built it. This case also became one of the test cases for the anomaly detector I talk about next.

### Cost anomaly detection

The last big piece of the year was cost anomaly detection. The first version compared month-to-date spend with a three month average. Simple, but it has a flaw. A step change in August keeps looking "new" every month until August leaves the average. So the same alert fires for three months in a row.

I've been testing replacements against real spend data. The current favourite is [CUSUM](https://en.wikipedia.org/wiki/CUSUM). Instead of asking "is this month higher than usual?", it asks "since when has this changed, and by how much per day?". In testing, it cut the number of findings by about 10x and reports a change only once.

### Odds and ends

A few smaller things that didn't need their own section:
- **Intelligent-Tiering on a very large data lake.** We turned on [S3 Intelligent-Tiering](https://aws.amazon.com/s3/storage-classes/intelligent-tiering/) for the communal storage of our analytics database, about 29 PB of data. It is now saving a healthy amount each month, even after data growth took back part of the saving.
- **DNS migrations.** I moved a number of domains to Route 53, and finished a partial NS1 to Route 53 migration that was causing intermittent synthetic monitoring failures. It's always DNS. :-)
- **Debugging Temporal.** Our Temporal backend was stuck in an OOM and restart loop. The cause was 512 scheduler workers sharing a connection pool of 10, plus millions of stale history rows.
- **Turning AWS Health security events into tickets.** When AWS flags a possibly exposed or compromised access key, the AWS Health event now opens a ticket and posts to our alerts channel automatically. Nobody has to notice an email first.
- **Glacier restores at scale.** I restored a large set of archived objects from Glacier using [S3 Batch Operations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/batch-ops.html), and wrote a how-to so the next person doesn't have to work it out again.

### Scrum master duties

Outside the technical work, I ran our team's sprints as scrum master for most of the year. We kept committed vs completed at 90% or better on every sprint. I'll admit I automated a lot of the reporting with (you guessed it) Claude skills, which freed up time to focus on the actual conversations.

### Community

On the community side:

- I attended the AWS Heroes Summit in Seattle for the third time. It's always great to catch up with the other Heroes and hear directly from the service teams.
- I gave [a talk on cloud cost efficiency](/talks/reinvent-2026-ind3337-ttd-cloud-journey/) at re:Invent 2026.
- I gave an internal talk called "Firehose: Saving a Penny", about where cloud money actually goes.
- I helped with hiring for a Staff Product Manager role, and spent time mentoring a teammate on the path from Senior to Staff engineer.

### Wrapping up

It's been an interesting year. I spent a lot of time with Claude, and a lot of time with cloud bills. With the models and harnesses getting better, we can only imagine what we can do the next year. Looking forward to 2027!