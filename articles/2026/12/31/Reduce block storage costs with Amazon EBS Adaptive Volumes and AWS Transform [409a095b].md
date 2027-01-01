---
id: "409a095bc867a4de"
title: "Reduce block storage costs with Amazon EBS Adaptive Volumes and AWS Transform"
url: "https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform"
link: "https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-31T17:56:15Z"
published_date: "2026-12-31"
collected_at: "2027-01-01T13:03:21Z"
authors: ["Pranav Batra"]
language: "en"
summary: "When enterprises migrate to AWS, their block storage volumes typically arrive at the size they were provisioned on-premises. On-premises, teams size a volume for the capacity a workload will need over its full lifecycle and provision that up front. Much of that capacity then sits empty while waiting for growth. For example, a volume provisioned at 1,000 GiB might hold only 300 GiB of data.…"
tags: ["Amazon Elastic Block Store (Amazon EBS)", "Announcements", "AWS Transform", "Intermediate (200)"]
orgs: ["Amazon"]
topics: ["policy & regulation", "products & launches"]
content_source: "fulltext"
word_count: 2321
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Reduce block storage costs with Amazon EBS Adaptive Volumes and AWS Transform

AWS Machine Learning Blog · Pranav Batra · 2026-12-31

Artificial Intelligence
Reduce block storage costs with Amazon EBS Adaptive Volumes and AWS Transform
When enterprises migrate to AWS, their block storage volumes typically arrive at the size they were provisioned on-premises. On-premises, teams size a volume for the capacity a workload will need over its full lifecycle and provision that up front. Much of that capacity then sits empty while waiting for growth. For example, a volume provisioned at 1,000 GiB might hold only 300 GiB of data. On-premises, the array is already paid for, so unused capacity costs nothing extra. On AWS, most Amazon Elastic Block Store (Amazon EBS) volume types, including gp3 and io2, bill on provisioned capacity. If you migrate that on-premises volume as it is, you pay for all 1,000 GiB every month, even though only 300 GiB holds data. Across hundreds or thousands of volumes, that adds up to a large, avoidable cost.
AWS addresses this in two ways. Amazon EBS Adaptive Volumes, gp3a and io2a, are SSD-backed volumes that bill storage on the data you store, not on the full provisioned volume size. That means you can keep your on-premises disk sizes without right-sizing first. AWS Transform recommends the right EBS volume type for each workload during a migration assessment, then carries that recommendation into migration execution.
This post introduces gp3a and io2a, explains how choosing the right volume type depends on more than whether a volume carries unused capacity, and shows how AWS Transform recommends and migrates each workload.
Amazon EBS Adaptive Volumes: gp3a and io2a
Amazon EBS Adaptive Volumes, gp3a and io2a, belong to the General Purpose SSD and Provisioned IOPS SSD families, and deliver the same performance and durability as gp3 and io2.
The main difference is how you pay for storage. gp3 and io2 bill on the size you provision. gp3a and io2a bill on the data you store. That means a 1,000 GiB volume holding 300 GiB of data is billed for 300 GiB of storage, and the volume still has its full 1,000 GiB of space. As your data grows or shrinks, so does your bill.
The following figure compares how gp3 and gp3a bill storage and performance for a 2,000 GiB volume holding 800 GiB of data. On gp3, the volume costs about $160 per month. On gp3a, it costs about $78 per month: about $58 for tiered storage on the 800 GiB used, plus about $20 for performance.
Unlike gp3, which includes a performance baseline of 3,000 IOPS and 125 MBps in its storage price, gp3a bills performance separately, starting at 1,000 IOPS and 125 MBps. You provision only the performance a workload needs. The minimum gp3a performance cost is approximately $10 per month (1,000 IOPS at $0.005 per IOPS plus 125 MBps at $0.04 per MBps). Provisioning the same 3,000 IOPS and 125 MBps that gp3 includes costs approximately $20 per month (3,000 IOPS at $0.005 per IOPS plus 125 MBps at $0.04 per MBps). The performance cost difference between the two types is therefore at most about $20 per volume per month. Above 3,000 IOPS and 125 MBps, gp3 and gp3a charge the same rate per IOPS and per MBps, so additional performance costs the same on either type.
For storage, gp3a uses tiered pricing: the first 500 GiB of used capacity per volume is billed at $0.08 per GiB-month (the same rate as gp3), and capacity above 500 GiB is billed at $0.06 per GiB-month. This means gp3a’s storage advantage grows on volumes with more than 500 GiB of used data.
Use the following guidance to choose between gp3 and gp3a:
- Choose gp3a when a volume holding up to 500 GiB of data has more than about 250 GiB of unused capacity, or about 125 GiB if it needs only 1,000 IOPS.
- Choose gp3a for any volume holding more than about 1.5 TiB of data, even when it is fully used.
- Choose gp3 for smaller volumes that are close to right-sized.
- Choose gp3a when future growth is uncertain, because you don’t pay for the headroom until the data arrives.
The summary table after the worked example explains each case. An AWS Transform Storage Assessment applies this comparison to every volume automatically, as described later in this post.
io2a volumes follow the same principle. Their IOPS pricing matches io2, so there is no performance cost difference between the two. For storage, io2a uses the same tiered structure as gp3a: the first 500 GiB of used capacity per volume is billed at $0.125 per GiB-month (the same rate as io2), and capacity above 500 GiB is billed at $0.09 per GiB-month. io2a is cheaper any time a high-performance volume has used capacity below its provisioned size, and the saving grows further on volumes above 500 GiB of used data. For example, a 1,000 GiB io2 volume holding 500 GiB of data costs $125 per month in storage. On io2a, the same volume costs $62.50 per month, because only the 500 GiB of data is billed. The more unused capacity a volume carries, the larger the saving.
Amazon EBS also supports TRIM across all available volume types. TRIM tells the volume to deallocate blocks the operating system no longer needs. On gp3 and io2 volumes, TRIM does not change the monthly volume charge because billing is based on provisioned capacity, but it does reduce the size of EBS snapshots. On gp3a and io2a volumes, TRIM directly reduces the billing surface: when the operating system deletes files and issues a TRIM command, the used capacity drops and so does the charge. TRIM can only free space that the application releases, so databases that preallocate their files do not release space when rows are deleted. Most modern Linux distributions issue TRIM automatically through periodic fstrim or the discard mount option. Windows Server 2012 and later issues TRIM through its built-in storage optimizer. gp3a and io2a volumes have TRIM enabled by default, so billing follows the real data footprint as the operating system reclaims space.
How the Storage Assessment chooses an EBS volume type
An AWS Transform Storage Assessment reads inventory and performance data for your storage environment and returns a per-volume recommendation: the right EBS volume type with a projected monthly cost. The data for the assessment can come from the AWS Transform discovery tool or from an export from NetApp Data Infrastructure Insights (DII), RVTools, Migration Evaluator, Cloudamize, or another discovery or assessment tool that reports capacity and performance data. For how that analysis works, see Inside the AWS Storage Assessment: How intelligent analysis replaces guesswork.
For each volume, the assessment reads three kinds of signals:
- Capacity: Provisioned and used capacity.
- Performance: Peak and average IOPS and throughput, latency, and average IO size.
- Activity: Whether the volume shows any IO at all, which identifies zombie volumes.
When the data source reports capacity for each disk, not only a total for each server, the assessment treats the boot disk and each data disk as separate volumes, and each gets its own recommendation.
Using these signals, the Storage Assessment routes each volume based on the following characteristics:
- No measured activity (a zombie): Cold HDD (sc1), the lowest-cost type, so the data is kept while you confirm the volume is no longer needed. sc1 has a 125 GiB minimum size, so a smaller zombie volume is billed at 125 GiB. Review these volumes for deletion after migration.
- Large, sequential workloads: An HDD type, confirmed against average IO size and sustained throughput, not volume size alone. Throughput Optimized HDD (st1) for warm data, or Cold HDD (sc1) for cold data.
- Standard transactional: General Purpose SSD (gp3), or gp3a when it costs less, such as for volumes with more than about 250 GiB of unused capacity, or more than about 1.5 TiB of data.
- High IOPS or throughput, or Multi-Attach: Provisioned IOPS SSD (io2), or io2a when the volume has unused capacity or holds more than 500 GiB of data.
The following figure shows how the assessment routes volumes to EBS volume types and then prices gp3 and io2 volumes against gp3a and io2a.
For a volume that carries unused capacity, there are two ways to reduce the cost: right-size it by provisioning an EBS volume that fits the real footprint, with a buffer for growth, or keep its provisioned size on gp3a or io2a, which bill storage only on the data stored. The Storage Assessment evaluates the second option for you. For each volume routed to gp3 or io2, it prices gp3 or io2 on the provisioned capacity, prices gp3a or io2a on the used capacity of the same volume, and recommends the lower-cost option. Volumes routed to sc1 or st1 are not compared, because gp3a and io2a apply only to SSD workloads.
The assessment offers two views of the same estate. Cost Optimized picks the lowest-cost EBS volume type that meets each volume’s capacity and performance requirements. Performance Optimized uses the same logic but also places volumes with sub-millisecond average latency on io2 or io2a to meet their latency requirements.
Worked example: The same estate priced with and without gp3a
The following example compares two runs of the same estate: one priced on gp3, sc1, and st1 only, and one comparing against adaptive volumes, which the assessment now does by default. The source data, scope, sizing, view, and region are identical across both runs: 992 in-scope block volumes from a NetApp DII export, 401,682 GiB used against 834,889 GiB provisioned, in US East (N. Virginia), using the Cost Optimized view. The data is anonymized and shown for illustration.
In both runs, the Storage Assessment routes each volume to the same EBS volume type and size: gp3, sc1, or st1. The only difference is the final pricing step. In the second run, the assessment also prices each gp3 volume on gp3a, using provisioned capacity for gp3 and used capacity for gp3a, and recommends the lower-cost option. This step runs automatically as part of the assessment, with no extra input from you.
The following figure shows the assessment’s mapping of block volumes to Amazon EBS for the run without gp3a.
Without gp3a, the estate maps across gp3, sc1, and st1:
The following figure shows the same estate priced against gp3a.
In this run, the assessment prices every gp3 volume against gp3a and keeps the cheaper option. The HDD volumes are unchanged.
Of the 803 gp3 volumes eligible for comparison, 387 moved to gp3a and 416 stayed on gp3. The split holds across boot and data disks: 298 of 627 boot disks and 89 of 176 data disks moved to gp3a. The volumes that stayed on gp3 were close to right-sized, and the storage saving did not cover gp3a’s performance cost. The sc1 and st1 volumes were not evaluated. This estate had no volumes that required io2, so it is a clean gp3-to-gp3a example.
The monthly cost falls from $52,610 to $29,622, a saving of $22,988 per month or $275,854 per year. gp3a delivers the same performance as gp3, and each volume keeps its full provisioned size. All of that saving comes from the 387 volumes that moved to gp3a, which cut the SSD portion of the bill from $47,638 to $24,650 per month, a 48 percent reduction.
Across the estate, only 401,682 GiB of the 834,889 GiB provisioned holds data (48 percent), and because the NetApp DII source reports per-disk used capacity, the assessment prices each gp3a volume on what it holds.
The following table summarizes when the assessment recommends gp3a or io2a and when gp3 or io2 stays.
From assessment to migration
The assessment produces a per-volume recommendation. AWS Transform MGN uses that recommendation to migrate each server directly onto its recommended EBS volume type, including gp3a and io2a. When AWS Transform MGN launches a server onto gp3a or io2a volumes, it runs TRIM automatically in the background after the test or cutover launch, so billing reflects the real data footprint from the start.
The Storage Assessment requires no software to license and no commitment to migrate. You can run it yourself in AWS Transform or have an AWS Migration Solutions Architect lead the engagement and deliver the business case. A typical assessment follows four steps:
- Define scope: Identify which storage systems to include. Systems approaching a hardware refresh or end of support are good candidates to prioritize.
- Bring or collect your data: If you already have data from NetApp DII, RVTools, Migration Evaluator, Cloudamize, or another discovery or assessment tool, share it for an assessment in days. For a fuller picture, deploy the AWS Transform discovery tool to capture workload behavior over a collection period.
- Run the assessment: Review the per-volume recommendations, including where gp3a or io2a is cheaper than gp3 or io2, and compare the Cost Optimized and Performance Optimized views.
- Migrate: Migrate each server with AWS Transform MGN directly onto its recommended EBS volume type.
Conclusion
When you migrate on-premises volumes, you no longer need to choose between right-sizing every disk and paying for empty capacity. Amazon EBS Adaptive Volumes, gp3a and io2a, bill storage on the data you store rather than the size you provision.
An AWS Transform Storage Assessment reads each volume’s capacity, performance, and activity, and routes it to the right EBS volume type. For each volume routed to gp3 or io2, it prices gp3 or io2 on provisioned capacity and gp3a or io2a on used capacity, then recommends the lower-cost option. AWS Transform MGN then migrates each server directly onto its recommended EBS volume types, including gp3a and io2a. It runs TRIM after launch, so billing reflects the real data footprint from the start.
In the worked example, this approach cut the estate’s monthly storage cost from $52,610 to $29,622, a 44 percent saving.
To get started, run a self-service assessment with AWS Transform, or contact your AWS account team to have a Migration Solutions Architect lead the engagement.
