---
title: "Bootstrap: AWS"
parent: Fleet Management
nav_order: 2
---

# Fleets on AWS

Streamtime creates and runs a Kubernetes cluster (Amazon EKS) in your AWS
account, then installs what the fleet's workloads need. This guide follows
the order you work in:

1. [Prepare your AWS account](#prepare-your-aws-account)
2. [Create your fleet and Kafka cluster](#create-your-fleet-and-kafka-cluster)
3. [Operate and update](#operate-and-update)
4. [Remove resources](#remove-resources)

Already run your own EKS cluster? Use [BYOK on AWS]({{ site.baseurl }}/fleet-management/byok-aws/)
instead. For everything else you can swap for your own, see
[Bring your own]({{ site.baseurl }}/bring-your-own/).

---

## Prepare your AWS account

### Prerequisites

- An AWS account for Streamtime, with [access](#choose-how-streamtime-accesses-your-account)
  set up and an [access key](#create-the-access-key).
- A [network choice](#choose-a-network): a new VPC, or your own.
- A **Base Domain** for the fleet's endpoints, added under **Settings**. See
  [DNS & certificates]({{ site.baseurl }}/configuration/domains-certificates/).
- A [tenancy]({{ site.baseurl }}/about/tenancy/#tenancy) for the fleet:
  Shared, Isolated or Dedicated.

### Choose how Streamtime accesses your account

| | Dedicated account with administrator access (recommended) | Your account with the exact policy |
|---|---|---|
| **What you do** | Create an AWS member account for Streamtime and give an IAM user the `AdministratorAccess` policy | Create a customer-managed policy from the [JSON below](#exact-iam-policy) and attach it to an IAM user |
| **Best for** | Most teams: simple, and isolated from your other workloads | Accounts where administrator access isn't allowed |
| **Effect on other workloads** | None: they run in other accounts | Share the account's limits and IAM namespace |

{: .note }
A dedicated account is recommended because fleets need broad access. Once a
fleet exists, [the Agent's role can manage IAM](#roles-used-inside-the-cluster)
in the account. An account boundary is the strongest way to contain that.

{: .warning }
Streamtime names cloud resources after the fleet identifier and **replaces**
what already has that name. In the fleet's region, make sure nothing you need
is an EKS cluster named `<fleet>`, a VPC tagged `Name=<fleet>-vpc`, or an IAM
role named `<fleet>-EKSClusterRole` or `<fleet>-EKSNodegroupRole`. A dedicated
account avoids this.

#### Exact IAM policy

This policy covers creating, updating, scaling and deleting a fleet, its
Kafka clusters and its Flink clusters. Each statement's `Sid` names its
purpose:

| Statement | Purpose |
|---|---|
| `PreflightChecks` | What Streamtime [checks before it creates anything](#what-streamtime-checks-first), plus price estimates |
| `NetworkRead`, `NetworkManage` | Read your VPC; create and remove a Streamtime-managed VPC and the fleet's security groups |
| `KubernetesCluster` | Create and delete the EKS cluster, node groups and add-ons |
| `FleetRoles`, `PassFleetRoles`, `FleetPolicies`, `IamList` | Manage the fleet's own IAM roles and policies |
| `ClusterIdentity` | Connect the cluster to IAM so in-cluster components can use short-lived roles |
| `ServiceLinkedRoles` | Let AWS create the roles its EKS, Auto Scaling and load balancer services need |
| `StorageUsers`, `StorageBuckets` | Create and remove object storage for logs and Kafka |
| `FlinkStateRoles`, `FlinkStateBucket` | Give each Flink cluster a role that reaches only its own checkpoints and savepoints, and expire old versions in the fleet's Flink state bucket. See [Where checkpoints and savepoints are kept]({{ site.baseurl }}/workloads/stream-processing/flink/#where-checkpoints-and-savepoints-are-kept) |

<details markdown="1">
<summary>Show the IAM policy (JSON)</summary>

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PreflightChecks",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateVpc",
        "ec2:DescribeVpcs",
        "eks:CreateCluster",
        "iam:CreateRole",
        "iam:SimulatePrincipalPolicy",
        "pricing:GetProducts",
        "s3:CreateBucket",
        "s3:ListBucket"
      ],
      "Resource": "*"
    },
    {
      "Sid": "NetworkRead",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeAddresses",
        "ec2:DescribeAvailabilityZones",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeNatGateways",
        "ec2:DescribeNetworkInterfaces",
        "ec2:DescribeRouteTables",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeSubnets"
      ],
      "Resource": "*"
    },
    {
      "Sid": "NetworkManage",
      "Effect": "Allow",
      "Action": [
        "ec2:AllocateAddress",
        "ec2:AssociateRouteTable",
        "ec2:AttachInternetGateway",
        "ec2:AuthorizeSecurityGroupEgress",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:CreateInternetGateway",
        "ec2:CreateNatGateway",
        "ec2:CreateRoute",
        "ec2:CreateRouteTable",
        "ec2:CreateSecurityGroup",
        "ec2:CreateSubnet",
        "ec2:CreateTags",
        "ec2:DeleteInternetGateway",
        "ec2:DeleteNatGateway",
        "ec2:DeleteRouteTable",
        "ec2:DeleteSecurityGroup",
        "ec2:DeleteSubnet",
        "ec2:DeleteVpc",
        "ec2:DetachInternetGateway",
        "ec2:DisassociateAddress",
        "ec2:ModifySubnetAttribute",
        "ec2:ModifyVpcAttribute",
        "ec2:ReleaseAddress"
      ],
      "Resource": "*"
    },
    {
      "Sid": "KubernetesCluster",
      "Effect": "Allow",
      "Action": [
        "eks:CreateAddon",
        "eks:CreateNodegroup",
        "eks:DeleteCluster",
        "eks:DeleteNodegroup",
        "eks:DescribeCluster",
        "eks:DescribeNodegroup",
        "eks:ListNodegroups",
        "eks:TagResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "FleetRoles",
      "Effect": "Allow",
      "Action": [
        "iam:AttachRolePolicy",
        "iam:DeleteRole",
        "iam:DetachRolePolicy",
        "iam:GetRole",
        "iam:ListAttachedRolePolicies",
        "iam:TagRole",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": [
        "arn:aws:iam::*:role/*-EKSClusterRole",
        "arn:aws:iam::*:role/*-EKSNodegroupRole",
        "arn:aws:iam::*:role/*-ebs-csi",
        "arn:aws:iam::*:role/*-streamtime-agent"
      ]
    },
    {
      "Sid": "PassFleetRoles",
      "Effect": "Allow",
      "Action": [
        "iam:PassRole"
      ],
      "Resource": [
        "arn:aws:iam::*:role/*-EKSClusterRole",
        "arn:aws:iam::*:role/*-EKSNodegroupRole",
        "arn:aws:iam::*:role/*-ebs-csi"
      ],
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "eks.amazonaws.com"
        }
      }
    },
    {
      "Sid": "FleetPolicies",
      "Effect": "Allow",
      "Action": [
        "iam:CreatePolicy",
        "iam:CreatePolicyVersion",
        "iam:DeletePolicy",
        "iam:DeletePolicyVersion",
        "iam:GetPolicy",
        "iam:ListPolicyVersions",
        "iam:TagPolicy"
      ],
      "Resource": [
        "arn:aws:iam::*:policy/*-ebs-csi-custom-policy",
        "arn:aws:iam::*:policy/*-streamtime-agent-policy",
        "arn:aws:iam::*:policy/kafka-streamtime/StreamTimeS3Access_*"
      ]
    },
    {
      "Sid": "IamList",
      "Effect": "Allow",
      "Action": [
        "iam:ListOpenIDConnectProviders",
        "iam:ListPolicies",
        "iam:ListRoles"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ClusterIdentity",
      "Effect": "Allow",
      "Action": [
        "iam:CreateOpenIDConnectProvider",
        "iam:DeleteOpenIDConnectProvider",
        "iam:GetOpenIDConnectProvider",
        "iam:TagOpenIDConnectProvider"
      ],
      "Resource": "arn:aws:iam::*:oidc-provider/oidc.eks.*.amazonaws.com/id/*"
    },
    {
      "Sid": "ServiceLinkedRoles",
      "Effect": "Allow",
      "Action": [
        "iam:CreateServiceLinkedRole"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "iam:AWSServiceName": [
            "autoscaling.amazonaws.com",
            "eks.amazonaws.com",
            "eks-nodegroup.amazonaws.com",
            "elasticloadbalancing.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid": "StorageUsers",
      "Effect": "Allow",
      "Action": [
        "iam:AttachUserPolicy",
        "iam:CreateAccessKey",
        "iam:CreateUser",
        "iam:DeleteAccessKey",
        "iam:DeleteUser",
        "iam:DetachUserPolicy",
        "iam:GetUser",
        "iam:ListAccessKeys",
        "iam:ListAttachedUserPolicies"
      ],
      "Resource": "arn:aws:iam::*:user/kafka-streamtime/StreamTimeS3Access_*"
    },
    {
      "Sid": "StorageBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:DeleteBucket",
        "s3:DeleteObject",
        "s3:DeleteObjectVersion",
        "s3:GetBucketLocation",
        "s3:ListBucketVersions",
        "s3:PutBucketTagging"
      ],
      "Resource": "*"
    },
    {
      "Sid": "FlinkStateRoles",
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:DeleteRole",
        "iam:DeleteRolePolicy",
        "iam:DetachRolePolicy",
        "iam:GetRole",
        "iam:ListAttachedRolePolicies",
        "iam:ListRolePolicies",
        "iam:PutRolePolicy",
        "iam:TagRole",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": "arn:aws:iam::*:role/streamtime/flink-state/stf-*"
    },
    {
      "Sid": "FlinkStateBucket",
      "Effect": "Allow",
      "Action": [
        "s3:PutLifecycleConfiguration"
      ],
      "Resource": "arn:aws:s3:::st-*-flink-state"
    }
  ]
}
```

</details>

To create it, open **IAM → Policies → Create policy → JSON** in the AWS
console, paste the policy, and attach it to the IAM user. Or use the AWS CLI
to create the user, create the policy, and attach it:

```bash
aws iam create-user --user-name streamtime
aws iam create-policy --policy-name StreamtimeFleetAccess \
  --policy-document file://streamtime-policy.json
aws iam attach-user-policy --user-name streamtime \
  --policy-arn arn:aws:iam::<account-id>:policy/StreamtimeFleetAccess
```

### Create the access key

Streamtime uses a long-lived access key that belongs to an IAM user.
Temporary credentials expire and can't carry a fleet through its life.

In a dedicated account, create the user and give it administrator access
first:

```bash
aws iam create-user --user-name streamtime
aws iam attach-user-policy --user-name streamtime \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

With the exact policy, you created the user above. Then create its key:

```bash
aws iam create-access-key --user-name streamtime
```

- **Store it safely.** AWS shows the secret once. Keep it in your secrets
  manager until you [register the account](#register-the-cloud-account).
- **Rotate it.** Create a second key, save it with **Edit Credentials** on the
  cloud account, confirm a fleet operation works, then deactivate and delete
  the old key.
- **Keep it valid while fleets exist.** Streamtime uses this key to update and
  delete them.

### What Streamtime checks first

When you create a fleet, and before it creates anything, Streamtime checks
that:

- the key is valid;
- the key can create EKS clusters and IAM roles;
- the key can create a VPC, or read your existing one;
- the key can create S3 buckets, when you name a logs bucket, and that name is
  available;
- your VPC, if you chose one, has at least 50 free IP addresses and subnets of
  the type the cluster needs.

If a permission is missing, Streamtime refuses to create the fleet and names
the action. Add it to the IAM user's policy, then try again. These checks use
`iam:SimulatePrincipalPolicy`, so keep that permission, and keep the checked
actions allowed on all resources (`"Resource": "*"`), as in the policy above.

### Choose a network

| | Streamtime-managed VPC (default) | Your own VPC |
|---|---|---|
| **What you create first** | Nothing | A VPC that meets the [requirements](#bring-your-own-vpc) |
| **How to choose it** | Leave **VPC ID** empty | Enter its ID in **VPC ID** |
| **On fleet delete** | Removed with the fleet | Stays in your account |

A Streamtime-managed VPC spans 2 to 4 availability zones. With **Public
Cluster** on, it has public subnets only. With it off, it also has private
subnets and one NAT gateway.

Networks can optionally be managed separately from fleets. See
[streamtime_network]({{ site.baseurl }}/terraform/network/).

#### Bring your own VPC

Your VPC must be in the fleet's region and have:

- **DNS:** both **DNS resolution** and **DNS hostnames** turned on.
- **Availability zones:** subnets in at least two zones that EKS supports.
- **Subnets:** Public and private subnets for a public cluster, private subnets for a private cluster.
- **Public IP addresses:** **Auto-assign public IPv4 address** turned on for
  public subnets, so nodes placed there can reach the internet and join the
  cluster.
- **Internet gateway:** attached to the VPC, with a `0.0.0.0/0` route in the
  public subnets' route table.
- **NAT gateway:** Private subnets must have a `0.0.0.0/0` route to a NAT gateway
  so that nodes can pull container images, access AWS services, and reach
  required external endpoints.
- **Load balancer tags:** `kubernetes.io/role/elb=1` on public subnets and
  `kubernetes.io/role/internal-elb=1` on private subnets.
- **Free IP addresses:** at least 50, or Streamtime refuses to create the
  fleet. Plan for far more, as shown in [How many free IP addresses](#how-many-free-ip-addresses).

**How Streamtime picks subnets.** A subnet is *public* when its route table
has a route to an internet gateway, and *private* otherwise. A subnet with no
route table of its own follows the VPC's main route table. A public cluster
uses **all** the VPC's public subnets, and a private cluster **all** its
private subnets, so keep subnets you don't want used in another VPC.

#### How many free IP addresses

Every node and every pod takes an address from its subnet. EKS also keeps
spare addresses on each node so new pods start quickly. Budget by node, using
the most a node of each size holds:

| Node size | Addresses to budget per node |
|---|---|
| `large` | 30 |
| `xlarge` and bigger | 60 |

These figures are a rough guide worked out from node sizes. Real use is often
lower.

**The fleet.** A fleet starts with six `large` nodes: three for shared
services and three for workloads. Budget **about 250** addresses. That covers
the nodes, the cluster's control plane, load balancers, and the extra nodes
EKS adds for a short time while it updates them. On a Shared fleet with more
than 15 Kafka Units, add 30 for every 5 Kafka Units above 15.

**Each Kafka cluster.**

- **Shared tenancy:** the cluster runs on the fleet's workload nodes, which
  the fleet budget already covers. Add **about 10** for its load balancer.
- **Isolated or Dedicated tenancy:** the cluster gets its own nodes, one per
  broker. A cluster has one broker per Kafka Unit, and at least 3 in
  production organizations. Budget this per broker:

  | Workload | 30 per broker | 60 per broker |
  |---|---|---|
  | Apache Kafka, Confluent Platform | up to 8 Kafka Units | more than 8 Kafka Units |
  | Redpanda | up to 5 Kafka Units | more than 5 Kafka Units |
  | WarpStream | — | all sizes |

  Then add one broker's worth for scaling up, and about 10 for the load
  balancer.

For example, an Isolated Apache Kafka cluster of 6 Kafka Units has 6 brokers:
6 × 30 + 30 + 10 = **220** addresses. Add that to the fleet's 250, and the
VPC needs about **470** free addresses.

Nodes are spread across the subnets Streamtime uses, so give each subnet its
share: divide the total by the number of availability zones, and round up.

#### Bring your own key (BYOK)

You can optionally provide a customer-managed AWS KMS key during fleet creation
to encrypt supported infrastructure and storage resources.

Your KMS key must meet the following requirements:

- **Key type:** An enabled, symmetric, customer-managed key that supports
  encryption and decryption.
- **Account and region:** The key must belong to the same AWS account and region
  as the fleet.
- **Key policy:** Must allow the required IAM delegation for Streamtime to use
  the key.
- **IAM permissions:** The AWS provider IAM principal must have
  `kms:DescribeKey`, `kms:GetKeyPolicy`, `kms:CreateGrant` and
  `iam:SimulatePrincipalPolicy` permissions in addition to the existing fleet
  provisioning permissions.
- **Configuration:** Provide the full KMS key ARN in the
  **Encryption key (optional)** field during fleet creation. Aliases are not
  supported.
- **Encryption coverage:** EKS secrets, EC2 root volumes, EBS persistent volumes,
  fleet logs, managed tiered storage buckets for Confluent Kafka, Strimzi and
  Redpanda, and the Flink state bucket. SSE-KMS and S3 Bucket Keys are enabled
  for supported managed buckets.
- **Key lifecycle:** The key can only be configured during fleet creation and
  cannot be changed afterward. Fleet deletion preserves the customer-managed key
  and shared Auto Scaling KMS grant.
- **Backward compatibility:** If no key is provided, the existing provisioning
  and encryption behaviour remains unchanged.

Customer-supplied S3 buckets retain their existing encryption configuration.

Do not disable or delete the KMS key while active fleets or other AWS
resources depend on it.

#### Private clusters

With **Public Cluster** off, the Kubernetes API is reachable only from inside
the VPC and load balancers are internal. Two network paths must exist
**before** you create the fleet:

1. **Streamtime to the VPC**, to install the Agent through the private
   Kubernetes API. Use a VPN, VPC peering or similar, or a Tailscale subnet
   router in the VPC that advertises its address range to the Streamtime host.
2. **The Agent to Streamtime**, to fetch its work. Use your own network path or
   Tailscale, set up under [Connectivity]({{ site.baseurl }}/bring-your-own/connectivity/).

---

{% capture before_create %}
## Create your fleet and Kafka cluster

### Fleet settings

**Placement Configuration**

- **Account**: the cloud account you registered.
- **Region**: `us-east-1` or `us-west-2`.

**Advanced Configuration**

- **VPC ID**: your VPC, or leave it empty for a Streamtime-managed one.
- **VPC CIDR**: the address range of a new VPC (`10.0.0.0/16`,
  `10.3.0.0/16`, the default, or `172.16.0.0/16`).
- **Availability Zones**: 2 to 4 (default 3).
- **Public Cluster**: whether the Kubernetes API is reachable from the
  internet (on by default). See [Private clusters](#private-clusters).
- **VPC Tags**: extra tags for the VPC and subnets Streamtime creates.
- **Logs Storage Bucket Name**: optional; Streamtime generates a unique
  name when it's empty.
- **Instance Type**: optional; by default node types follow the fleet's
  sizing.

### What Streamtime creates in your account

| Resource | Created for |
|---|---|
| EKS cluster, add-ons and node groups | Running the fleet |
| Two security groups (`<fleet>-eks-control-plane-sg`, `<fleet>-eks-worker-node-sg`) | Cluster and node traffic |
| IAM roles for the cluster and nodes | EKS and EC2 |
| An IAM identity provider for the cluster, and [in-cluster roles](#roles-used-inside-the-cluster) | Short-lived access for in-cluster components |
| S3 bucket | The fleet's logs |
| S3 bucket `st-<id>-<fleet>-flink-state`, made with the first Flink cluster | Flink checkpoints and savepoints, a folder per cluster |
| An IAM role per Flink cluster, under `/streamtime/flink-state/` | Lets that cluster reach only its own folder |
| VPC, subnets, route tables, internet gateway, and a NAT gateway with its Elastic IP for private clusters | Only with a Streamtime-managed VPC |
| Load balancers and EBS volumes | Created from inside the cluster as workloads need them |

Resources are tagged with `FleetId`, so you can find a fleet's resources in
AWS. The Flink cluster roles are tagged `streamtime:fleet` (the fleet) and
`streamtime:purpose` set to `flink-state`.
{% endcapture %}

{% capture before_status %}
### Create a Kafka cluster

Once the fleet is **Healthy**, create a Kafka cluster on it. See
[Apache Kafka]({{ site.baseurl }}/workloads/streaming/apache-kafka/#create-a-cluster)
or another [streaming workload]({{ site.baseurl }}/workloads/streaming/).
To manage fleets as code, see [Terraform]({{ site.baseurl }}/terraform/).

---

## Operate and update

### Roles used inside the cluster

After the fleet exists, in-cluster components don't use your access key. They
use short-lived credentials from IAM roles for service accounts (IRSA):

| Role | Used by | Can do |
|---|---|---|
| `<fleet>-streamtime-agent` | The Agent, cluster autoscaling and fleet logs | Manage node groups and S3 buckets, scale nodes, and manage IAM users, access keys and policies |
| `<fleet>-ebs-csi` | The storage driver | Create, attach and delete EBS volumes and snapshots |
| `stf-<id>-<cluster>`, one per Flink cluster | That cluster's Flink pods | Read, write and delete objects in the cluster's own folder of the Flink state bucket, and, on a fleet with a customer-managed KMS key, use the key only through S3 for that bucket |

{: .warning }
The Agent's role **can manage IAM in the account**: it can create users and
access keys, and create policies and attach them to roles. Anyone with
administrator access to the fleet's Kubernetes cluster can use that role. This
is one reason a [dedicated account](#choose-how-streamtime-accesses-your-account)
is recommended.

{% endcapture %}

{% capture before_delete %}
## Remove resources

{: .warning }
**Deletes are permanent.** Follow this order: **Kafka clusters first, then the
fleet, then the cloud account.** Wait for each step to finish before you start
the next.

| Delete | Permanently lost | What stays |
|---|---|---|
| **1. [Kafka cluster]({{ site.baseurl }}/workloads/streaming/apache-kafka/#delete-the-cluster)** | Its topics, messages and configuration. Copy or replicate what you need first | The fleet |
| **2. Fleet** | The EKS cluster, nodes and everything on them; the fleet's IAM roles and policies; its logs and logs bucket; its Flink state bucket and any Flink cluster roles left; a Streamtime-managed VPC | Your own VPC, its subnets and gateways, and the fleet's two security groups in it |
| **3. Cloud account** | Streamtime's copy of the access key | Everything in AWS, including the IAM user and its key |

After deleting a fleet that used your own VPC, remove
`<fleet>-eks-control-plane-sg` and `<fleet>-eks-worker-node-sg` if you no longer
need them. To confirm nothing is left, search AWS for the `FleetId` tag. After
removing the cloud account, deactivate and delete its access key in IAM.

{% endcapture %}

{% capture credentials %}{"aws_access_key": "<access-key-id>", "aws_access_secret": "<secret-access-key>"}{% endcapture %}
{% capture placement %}{"account": "<cloud-account>", "region": "us-east-1"}{% endcapture %}
{% capture advanced %}{"aws_vpc_cidr": "10.3.0.0/16", "aws_az_count": 3}{% endcapture %}
{% include fleet-tasks.md provider="aws" name="AWS" id="aws" fleet="payments-east" credentials=credentials placement=placement advanced=advanced shots="aws" heading="###" before_create=before_create before_status=before_status before_delete=before_delete %}
