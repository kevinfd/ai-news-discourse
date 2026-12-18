---
id: "dfd8b8a6f0d9928b"
title: "Where to split large models across GPU nodes, Part 1: Training"
url: "https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training"
link: "https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-17T16:07:20Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Andrew Smith"]
language: "en"
summary: "When a training job spans more than one GPU node, part of every step waits on the network, and every GPU waits with it. In our internal tests on two p5en.48xlarge nodes, one choice of layout cost the same model 47 percent of its throughput, and a silent fallback from Elastic Fabric Adapter (EFA) to TCP sockets cost 64 percent. As a cluster grows, some of its nodes also sit closer together in the…"
tags: ["Best Practices", "Expert (400)"]
orgs: ["Amazon", "Nvidia"]
topics: ["chips & infrastructure", "models & research", "jobs & society", "agents & coding"]
content_source: "fulltext"
word_count: 2871
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Where to split large models across GPU nodes, Part 1: Training

AWS Machine Learning Blog · Andrew Smith · 2026-12-17

Artificial Intelligence
Where to split large models across GPU nodes, Part 1: Training
When a training job spans more than one GPU node, part of every step waits on the network, and every GPU waits with it. In our internal tests on two p5en.48xlarge nodes, one choice of layout cost the same model 47 percent of its throughput, and a silent fallback from Elastic Fabric Adapter (EFA) to TCP sockets cost 64 percent. As a cluster grows, some of its nodes also sit closer together in the network than others.
How much the network costs depends on two decisions you control: how you split the model across GPUs (the layout) and which nodes the job runs on (the placement). On these nodes, layout decided almost everything, and placement almost nothing.
In this first of two posts, you build a placement-aware workflow for multi-node training on Amazon Elastic Kubernetes Service (Amazon EKS) and Amazon SageMaker HyperPod, with Slurm on HyperPod or AWS ParallelCluster as the alternative. The second post applies the workflow to inference, where the answers differ.
Solution overview
The solution turns those two decisions into five steps that you apply to every multi-node training job. Two of them, verifying the transport and choosing the layout, carry most of the gain. The other three make placement deliberate, which changed little for training and matters more in Part 2:
- Verify the transport – Gate every job on NCCL using EFA, and monitor EFA hardware counters.
- Read the topology – Find which nodes share a network node, from Amazon EKS node labels or the Amazon Elastic Compute Cloud (Amazon EC2) DescribeInstanceTopology API.
- Choose the layout – Keep tensor parallelism, which communicates in every layer, inside the node. Let data and pipeline parallelism cross.
- Order the ranks – Sort the node list by topology so that NCCL’s ring uses the shortest links.
- Schedule for placement – Let the scheduler keep each job’s nodes close.
It uses the following:
- Amazon EKS or SageMaker HyperPod, for the cluster and scheduling.
- p5en.48xlarge nodes with EFA, for GPU compute and networking.
- Amazon FSx for Lustre, for shared storage, backed by Amazon Simple Storage Service (Amazon S3) for datasets and checkpoint archives.
- Amazon CloudWatch or Prometheus, for EFA metrics.
Everything runs in one Availability Zone, because EFA traffic doesn’t cross Availability Zones (Figure 1). We validated each step on an eight-node Amazon EKS cluster and on a Slurm cluster, with the NVIDIA NeMo Framework container (Megatron-LM). Every command is in this post or the AWS samples it links to.
Prerequisites
You need the following:
- An Amazon EKS cluster with the NVIDIA and EFA device plugins, or a SageMaker HyperPod cluster on Amazon EKS or Slurm. On Slurm, AWS ParallelCluster 3.14 or later works as well.
- Quota for at least two EFA-enabled GPU nodes in one Availability Zone. Node types that support ec2:DescribeInstanceTopology work for the placement steps.
- AWS Identity and Access Management (IAM) permission for ec2:DescribeInstances and ec2:DescribeInstanceTopology.
- About two hours of GPU node time. Check current pricing first.
How a training job uses the network
A p5en.48xlarge node has eight NVIDIA H200 GPUs. Inside the node, NVLink and NVSwitch connect every GPU to every other at 900 GB/s per GPU. Between nodes, traffic goes over EFA: 16 network interfaces and 3,200 Gbps per node, or 400 Gbps (50 GB/s) per GPU in each direction, about a ninth of what each GPU has inside the node.
What matters is which traffic leaves the node, which depends on how you split the model. Large jobs combine four ways of splitting:
- Tensor parallelism (TP) splits each layer’s weight matrices across GPUs. Each layer then needs four all-reduces per micro-batch (two forward, two backward): collective operations that sum partial results across the group. They’re frequent, and the next layer waits for each one.
- Data parallelism (DP), including fully sharded data parallelism (FSDP), gives each group of GPUs different data. Groups combine gradients once per step, in large messages that can overlap with computation.
- Pipeline parallelism (PP) puts different layers on different GPUs and passes activations between neighboring stages, one pair of GPUs per boundary.
- Expert parallelism (EP) spreads a mixture-of-experts model’s experts over GPUs and routes each token to its experts with all-to-all exchanges.
The NVIDIA Collective Communications Library (NCCL) runs these collectives, and the aws-ofi-nccl plugin carries NCCL’s traffic between nodes over EFA.
Step 1: Confirm that your traffic is on EFA
Do this first, because the failure is silent. If NCCL can’t load the EFA plugin, it falls back to TCP sockets and the job still completes. The same 256 MiB all-reduce across 16 GPUs reached 392 GB/s of bus bandwidth on EFA, and on the fallback 4.4 GB/s in Amazon EKS pods and 19 GB/s on Slurm nodes, with no error. For a whole job, Step 3’s configuration A in Amazon EKS pods trained 64 percent slower on sockets: 27,795 tokens/s against 77,635.
A short name in NCCL_NET_PLUGIN, such as aws-ofi, makes NCCL look for libnccl-net-aws-ofi.so, so a library installed as libnccl-net-ofi.so is enough to cause the fallback. FI_PROVIDER=efa doesn’t prevent it, because libfabric does not start without the plugin, and aws-ofi-nccl after 1.5.0 doesn’t need it (EFA cheatsheet). Set the plugin’s absolute path inside the container, and make every job refuse to record results unless each NCCL process reports Using network Libfabric:
To reproduce the gap with the AWS sample nccl-tests:
Two AWS samples turn this into a standing check: gpu-efa-test confirms that traffic between pods on two nodes crosses the EFA provider and not TCP, and gpu-cluster-healthcheck runs a per-device EFA loopback test on a schedule.
To watch a fleet, export EFA’s hardware counters, such as rdma_read_bytes, rdma_write_bytes, retrans_pkts, and rx_drops (EFA monitoring). The AWS sample efa-node-exporter publishes them to Prometheus as node_amazonefa_<counter>, and the CloudWatch agent as efa_* metrics. SageMaker HyperPod installs one for you with its observability add-on on Amazon EKS or its observability setup on Slurm. On other Amazon EKS clusters, run the exporter as a DaemonSet, because application pods might not see the counters. A multi-node job whose RDMA byte counters don’t move isn’t on EFA.
Step 2: Read where your nodes sit in the network
AWS describes the network under your nodes as “a hierarchy of layers” of network nodes. For each GPU node, the DescribeInstanceTopology API returns the network nodes above it, top to bottom: three on most supported types, such as p5en.48xlarge, and four on p6-b200.48xlarge and p6-b300.48xlarge (prerequisites). Two GPU nodes under the same bottom-layer network node are closest. Nodes that differ at the bottom but share the layer above are farther apart.
On the eight-node cluster measured later, the output was:
Where to read the topology depends on your scheduler:
- Amazon EKS and SageMaker HyperPod on Amazon EKS label supported nodes with topology.k8s.aws/network-node-layer-1 through -3, or -4, one per layer (network topology labels). Select on the bottom layer that your node type reports. The AWS sample nccl-tests shows that listing with a matching node selector, and cluster-topology draws the layers of a HyperPod cluster as a diagram.
- Slurm gets its topology from SageMaker HyperPod, which configures it for you (Step 5). AWS ParallelCluster leaves Slurm on its topology/flat plugin, so Slurm treats every node as equally close until you generate the topology file (Step 5).
Measure what a layer costs
Measure the one-way latency of an 8-byte message between two nodes, with fi_pingpong from libfabric, the same EFA device name on every node, and four rounds per pair with the first discarded:
The output looks like this:
On Amazon EKS, the AWS sample efa-latency runs this for every pair of nodes as a Kubeflow MPI Operator job and groups the pairs by how many network-node layers they share.
A floor on every node, between two of its own EFA devices, keeps a slow node from posing as a far one. On all eight p5en nodes of an EKS cluster, five groups at layer 3, the probe agreed with the labels:
All four pairs under one layer-3 network node were faster than all 24 others, by at least 1.5 µs, and 1,024-byte messages split the same way. Crossing between layer-3 nodes added about 2 µs, or 22 percent (Figure 3). These numbers come from one Availability Zone, node type, and hour, so repeat the probe on yours. Measure inside the job’s allocation and record which nodes it used, because a node name can map to different hardware after a scale-down.
Step 3: Keep tensor parallelism inside the node
To price each layout, we trained a 5-billion-parameter GPT in Megatron-LM (24 layers, hidden size 4,096, BF16, mock data), from the AWS sample megatron-lm, on two p5en.48xlarge nodes of a Slurm cluster, with the same global batch, and so the same work per step, in every configuration. The model would fit on one GPU, but it makes communication a large share of each step, so layouts differ clearly. Each configuration ran in three to five separate allocations, which agreed within about 2 percent. At a sequence length (--seq-length) of 4,096 tokens:
Moving from A to B cost 47 percent of throughput, and most of that isn’t the network, as B’ shows. It runs TP 8 on one node, on a model with half the attention heads, feed-forward width, and vocabulary, so each GPU holds exactly its TP 16 slice and makes B’s 1,568 all-reduces per step instead of A’s 784, all over NVSwitch. It lost as much as B. Smaller matrix multiplications run less efficiently, and every all-reduce has a fixed cost, even on NVLink. That width was about 95 percent of TP 16’s cost at this sequence length. The network was about 5 percent.
Longer sequences make each all-reduce bigger, and the network’s share grows. At sequence lengths of 8,192 and 16,384 it was about 30 percent of TP 16’s extra time. To isolate the crossing itself, compare a TP 8 group on one node with the same group split 4 + 4 across two (C1 in Figure 2):
The extra time per all-reduce jumped more than tenfold between 32 and 64 MiB messages, and a wider model with the same message sizes paid about the same. At the two longer lengths, excluding NCCL’s tree algorithm for all-reduce (NCCL_ALGO=allreduce:^tree) cut the throughput lost to about 12 percent and 9 percent. Test it on your own message sizes first, because it overrides NCCL’s choice for every all-reduce.
Pipeline parallelism across the nodes (P) lost 3 percent of throughput. Its idle time at each end of a step costs a little more than the gradient all-reduce it no longer sends between nodes. On the Amazon EKS cluster, over two alternating rounds, the layouts lost the same throughput: 47 percent from A to B, 25 percent for the split TP 8 group at a sequence length of 8,192 and nothing measurable at 4,096, and 2.4 percent for pipeline parallelism. Only the network’s share of TP 16’s cost at 4,096 was larger, about 10 percent.
To repeat these runs, use these pretrain_gpt.py arguments:
Step 4: Order ranks to match the network
NCCL can’t see the network under your nodes, but you can arrange what it sees. The aws-ofi-nccl plugin reports one latency for every hop between nodes, 35.0 µs on p5en.48xlarge, near or far. On two nodes, NCCL’s cost model picks every algorithm with that number. From three, the plugin’s tuner picks for common cases from message size and rank count, with no latency input.
Changing that number changes NCCL’s choices without improving them. Lowering OFI_NCCL_NET_LATENCY to 10 µs on two nodes made NCCL pick NVLS tree, which sums inside the node on NVSwitch, for 8 MiB all-reduces, 18 percent slower than tree, and for 16 MiB ones, 8 percent faster. No value was better everywhere, so leave it at its default.
What NCCL does follow is rank order. It numbers nodes in the order their ranks appear and builds its ring from each node to the next, so the host file decides which nodes exchange traffic. The aws-ofi-nccl topology-aware guide ships hostfile-topologify.py, which sorts a host file by DescribeInstanceTopology for Open MPI’s sequential mapper, and the AWS sample topology-aware-nccl-tests does the same for Slurm. On Amazon EKS, the MPI Operator writes its host file in worker order, so NCCL’s ring follows where the pods land (Step 5). Keep that order through your launcher:
- torchrun: use the default static rendezvous with --node-rank. The c10d rendezvous backend orders nodes by host name and ignores --node-rank.
- srun: pass the sorted list in SLURM_HOSTFILE with --distribution=arbitrary. --nodelist sorts the names.
On four EKS nodes, two under each of two layer-3 network nodes, a sorted order makes NCCL’s ring cross between them twice, and an interleaved one on every hop (Figure 5). Over four alternating rounds, order made no consistent difference from 32 MiB up: within 1 percent for all-reduce and about 3 percent for all-gather and all-to-all, in both directions. Below 4 MiB, round-to-round spread exceeded the roughly 2 µs per hop the latency probe predicts, so small messages remain unpriced. Sorting costs nothing, so keep doing it.
To repeat it from the nccl-tests launcher:
Map the parallelism dimensions that distance hurts most onto the shortest links: tensor parallelism inside the node, expert and context parallelism in the tightest group of nodes, and pipeline and data parallelism across the farthest.
Step 5: Make placement a scheduling constraint
How much placement you can still choose depends on how you got the capacity. This capacity usually comes reserved ahead of time, as a SageMaker HyperPod cluster’s instance group, a HyperPod flexible training plan, or a Capacity Block, whose nodes are “automatically placed close together”. Capacity Blocks don’t support placement groups, and topology can’t be used to launch a node close to an existing one (instance topology). What’s left to choose is which of the nodes you hold a job runs on, and its rank order.
For training, placement is a smaller lever than layout. The most network-sensitive configuration, C1 at a sequence length of 8,192, ran alternately on a near pair and a far pair inside one allocation. The far pair was 27 percent farther apart by the latency probe (11.64 µs against 9.14 µs) and ran 0.36 percent slower, which is noise rather than distance. Two equally distant pairs differed by 0.08 percent (±0.45 percent), and identical runs on different days by about 2 percent. On EKS, with the far pair chosen from the labels, C1 and TP 16 both ran slightly faster on it (0.1 percent and 0.7 percent). Asking the scheduler for close nodes costs little and Part 2 shows where it pays.
Amazon EKS with Kueue’s topology-aware scheduling takes a Topology whose levels are the network-node labels, and a pod-set annotation such as kueue.x-k8s.io/podset-required-topology: topology.k8s.aws/network-node-layer-3. Defining the Topology needs cluster-admin rights. Without them, put the bottom-layer label in the workers’ node selector, with a value that enough available nodes share:
For a far pair, keep the workers apart instead:
Required pod affinity on the label works when an anchor pod is already placed, but workers that start together can land first on a node with no available neighbor and leave the rest Pending, as the nccl-tests placement notes describe.
SageMaker HyperPod on Amazon EKS goes through task governance, which supports Kueue’s topology-aware scheduling on the same network-node labels.
Slurm, on SageMaker HyperPod or AWS ParallelCluster, asks for closeness per job with sbatch --switches=1@10:00, which asks for one switch and waits up to 10 minutes for it. HyperPod configures Slurm topology for you (topology/tree for ml.p5en.48xlarge) and regenerates it when nodes are replaced (HyperPod topology). You can edit the topology file on the controller node, but HyperPod can overwrite your changes when it scales or replaces nodes. ParallelCluster leaves the file to you. The AWS sample ec2-topology-aware-for-slurm builds topology.conf from DescribeInstanceTopology. From ParallelCluster 3.14, pcluster update-cluster deletes a hand-placed topology.conf, and topology/tree without its file can stop slurmctld from starting, so generate both from the same automation whenever nodes change.
Clean up
To stop incurring charges, delete the training jobs and their data on Amazon FSx for Lustre, and then the capacity: on Amazon EKS the pods and any node groups you added, and on Slurm the cluster itself.
Conclusion
The workflow comes down to five habits: verify that collective traffic is on EFA, read your topology, keep tensor parallelism inside the node and let data and pipeline parallelism cross, keep rank order, and tell the scheduler which of your nodes belong together. Layout decided far more than placement. With TP 8 inside each of two p5en.48xlarge nodes in our internal tests, data parallelism across them ran at 74,659 tokens/s and pipeline parallelism 3 percent slower, while TP 16 across them lost 47 percent of throughput, mostly from slicing each layer more finely. A node pair 27 percent farther apart cost a third of a percent.
To get started, add the EFA check to your next multi-node job, measure your own layers with the AWS sample efa-latency, and tell us in the comments what your layouts cost. In Part 2, you apply the workflow to serving large language models across nodes, where placement matters more.
