# AWS Solution Architect - Associate

## SAA-C03 Exam Alignment
AWS Certified Solutions Architect - Associate (SAA-C03), Exam Guide Revision 1.1, published October 29, 2026.

Exam format:
* 65 questions: 50 scored and 15 unscored
* 130 minutes
* Minimum passing score: 720
* Multiple-choice or multiple-response questions
* No penalty for guessing

Content domains:
* Domain 1: Design Secure Architectures - 30%
* Domain 2: Design Resilient Architectures - 26%
* Domain 3: Design High-Performing Architectures - 24%
* Domain 4: Design Cost-Optimized Architectures - 20%

The exam is scenario-based. Start by identifying security, availability, performance, recovery, and cost requirements, then select the AWS services and configurations that satisfy them.

## AWS Global Infrastructure
* An Availability Zone (AZ) is one or more discrete data centers, each with redundant power, networking and connectivity housed in separate facilities
* A Region is a physical location in the world which consists of two or more Availability Zones (AZ)
* Edge Locations are endpoints for AWS which are used for content caching. Typically consists of CloudFront, Amazon's Content Delivery Network (CDN)

## IAM
### 101
* Manages access to users and resources in an AWS account
* Allows for shared access to the AWS account by multiple users
* Granular permissions using JSON policy
* Identity Federation (Active Directory, Facebook, LinkedIn, etc.)
* Multi-factor authentication (enable at least for root account)
* Provide temporary access for users / devices and services where necessary
* Default access is No Access
* Roles are Global
* You can attach / detach roles to running EC2 instances

### Authorization and Authentication
* Users, Groups, Roles, Policy Documents (JSON)
* Universal so not region dependent
* Root account has complete access
* New users have no access
* Programmatic access via Access Key ID and Secret Access Key. Shared only at creation so save them for SDK, CLI and API use. Cannot be used for console access.
* Console access via user and password
* Multi-factor and password policy can be enabled
    * Always enable MFA for root user
    * Users have to enable their own MFA
* Use groups to organize access
* Roles can be assigned to users or groups
* IAM policies are JSON documents granting permissions to users to access resources
* Managed policies are created by AWS and cannot be edited
* Custom policies can be created
* Inline policies are attached directly to the user
* IAM Identity Center provides centralized workforce identity and permission sets across AWS accounts
* Organizations use service control policies (SCPs) to set permission guardrails for member accounts
* Resource-based policies can grant access across accounts; identity policies and resource policies must both allow actions where applicable
* Use the principle of least privilege and role-based access; protect root credentials and require MFA

## Cognito
Decentralized managed authentication system for your mobile, desktop or web application
* User pools allow users to authenticate using an identity provider (IdP), such as Google, before granting access to applications
    * Uses JWT to persist authentication
* Identity pools provide temporary AWS credentials to access services e.g. S3
* Web identity federation exchanges identity and security information between the IdP and the application
* OIDC is a type of identity provider which uses OAuth
* SAML is a type of identity provider which is used for SSO (Single Sign-on)

## EC2
Amazon Elastic Compute Cloud reduces the time required to obtain and boot new server instances. Scale up and down quickly. Pay only for what you need.
* Termination protection is off by default
* Root EBS is removed automatically by default on instance termination
* An instance profile attaches a role to an instance and allows it to perform tasks against AWS devices based on access
* Choose an instance family and size based on CPU, memory, storage, network, and acceleration requirements
* EC2 Hibernation can preserve in-memory state for faster restart when supported

### Pricing Options
* On Demand - pay a fixed rate by the hour no commitment
    * Good for low cost no upfront payment
    * Short term, spiky or unpredictable workloads that cannot be interrupted
    * Applications still in testing
* Reserved - provides a capacity reservation with a big discount over a period of typically 1 or 3 years
    * Predictable and steady usage applications
    * Standard and Convertible Reserved Instances have different exchange and modification flexibility
* Spot - provides unused EC2 capacity at substantial discounts
    * Require applications with flexible start and end times
    * Must be interruptible
    * Lowest cost
    * Great for large capacity
    * EC2 interrupts instances when capacity or constraints require it
    * AWS sends a Spot interruption notice before an interruption
    * Handle interruption gracefully; do not use Spot for workloads that cannot tolerate interruption
* Dedicated - Your own hosts but comes at a premium price
    * Good for regulatory requirements that do not allow for multi-tenant virtualization
* Savings Plan
    * You commit to using $X/hour of compute and this gets you a price lower than On Demand
    * Applies to a specific instance family
    * No region restrictions
    * Three types
        * Compute savings plan applies to EC2, Lambda and Fargate regardless of family, size, AZ, region, OS or tenancy
        * EC2 instance savings plan applies to EC2 but a specific family and region
        * SageMaker savings plan just for sagemaker

### EBS Backed
* Persistent
* Attach and reattach (root requires outage)
* Data remains if volumes are stopped
* Default is to delete the volumes if instances are terminated
* Volume must be in the same AZ as the EC2 instance
* To encrypt a root device you can take a snapshot and then copy it and select encrypt then create an AMI from it to boot EC2 instances in different regions
* Stop instance before taking a root volume snapshots to ensure consistency
* Cannot share encrypted snapshots
* Volumes restored from encrypted snapshots are also encrypted

### Instance Backed
* Not persistent (ephemeral)
* Not for long term data
* Data is deleted when terminated (no stop option)
* Cannot be stopped
* If the virtualization host fails your VM and instance store data are lost to termination
* Launched from templates stored in S3 so a little slower to launch

### Metadata
* Instance Metadata Service (IMDS) provides instance-specific configuration and temporary credentials at `http://169.254.169.254`
* IMDSv2 is session-oriented and should be required for EC2 instances
* Obtain a session token with a PUT request and set the token TTL:
    * `TOKEN=$(curl -X PUT -H "X-aws-ec2-metadata-token-ttl-seconds: 21600" "http://169.254.169.254/latest/api/token")`
* Use the token for subsequent metadata and user-data requests:
    * `curl -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data"`
    * `curl -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/user-data"`
* IMDSv2 protects against common SSRF and open-proxy metadata access; keep the hop limit at 1 when possible
* Require IMDSv2 in the launch template or instance settings, and monitor or deny IMDSv1 fallback
* Instance roles and instance profiles are the recommended way to provide temporary AWS credentials to applications
* Do not place secrets or credentials in user data; user data is visible through metadata and should not contain sensitive values

### Placement Groups
* Clustered placement groups
    * Instance grouped in a single availability zone with low network latency and high throughput
    * Only certain instance types can be configured for this
    * Single AZ
* Spread placement groups
    * Instances placed on distinct underlying hardware
    * Used to separate instances of the same application on different physical hardware
    * Can span multiple AZs
    * Cannot neither be merged nor moved into a new placement group
* Partition placement groups
    * Spreads instances across logical partitions such that the groups of instances in one partition do not share underlying hardware with groups of instances in a different partition
    * Useful for partitioned workloads e.g. Hadoop, Cassandra, Kafka

## Amazon Machine Images (AMI)
Region specific templates from which to generate new EC2 instances
* Can be copied to other regions which generates unique IDs per region
* Can create from running or stopped instances
* AWS, community or marketplace AMI are available
* Can be shared with other accounts or made public

## Resource Manager
Allows you to share resources with other individual accounts that are in an Organization or Organization Unit (OU). For Example
* Dedicated hosts, transit gateways, subnets, license configurations, etc.
* Allows sharing of resources across the accounts in an OU
* Eliminates duplicate resources across accounts leading to optimized costs

## License Manager
Manage software licenses and set rules that mirror the terms of your licensing agreement with the vendor so you can remain compliant

## Service Catalog
Allows organizations to create and manage catalogs of IT services that are approved for use.
* Presents users with a simply portal from which to get an IT service
* Integrates with popular ITSM software
* Endpoint available in VPC provided by PrivateLink
* Create a product portfolio to share with other AWS accounts

## Auto Scaling Groups (ASG)
* Launch configuration specifies the AMI, Instance size, IAM role, bootstrap script, etc. Answers the question of what each EC2 instance launched should look like
* Autoscaling group specifies how many instances are launched, which network they are launched in and on which subnet (it applies this intelligently). Specifically a load balancer, health check and grace period. Also apply scaling policies beyond the initial settings for growning and shrinking. Notifications can be sent via SNS for launch, terminate and associated failures
* Launch configurations cannot be edited but you can clone an existing and then change it
* Launch templates are versioned and can be used to create launch configurations
* Target scaling policy scales when the target value of a metric is breached
* Simple scaling policy when an alarm is breached
* Scaling policy with steps allows you to put a time interval or steps during which the alarm must be breached
* Desired capacity is how many instances you typically want in your ASG
* Health checks can be run against the EC2 instances or ELB (application checks)
* ASG uses the specified launch configuration when starting new EC2 instances
* Cool down period ensures that the autoscaling policy does not take further action during this time window to prevent thrashing
* Use lifecycle hooks to put instances in a wait state so you can perform custom activities before terminating an instance. Default time is 1 hour
* You can specify a base number of EC2 instances using On-Demand or Reserved Instances and then scale out using Spot instances
* AWS Auto Scaling can manage scaling across multiple scalable resources and application components
* Use dynamic scaling for changing demand and predictive scaling when demand patterns are known

## EBS
Elastic Block Storage that is attached to EC2 instances
* Size can be changed on the fly
* Use RAID 0 to virtually increase IOPS limits
* Must be in the same AZ as the EC2 instance (latency issue)
* Move AZ/region using snapshot and copy
* Change to encrypted by taking a snapshot and copy (set encryption flag)
* Volume Types
    * General Purpose (gp2 / gp3)
        * Bootable
        * Larger gp2 volumes have greater throughput
        * gp3 does not need a size increase to increase throughput (throughput independent of size)
        * Use for low latency apps with IOPs less than 16000
    * Provisioned IOPS (io1 / io2)
        * Bootable
        * I/O intensive applications e.g. NoSQL
        * Use for IOPs greater than 16000
    * Throughput Optimized (st1)
        * Not bootable
        * Log processing
        * Data warehousing
        * Big data
    * Cold HDD (sc1)
        * Lowest cost infrequently accessed
        * Not bootable
    * Magnetic (standard)
        * Low cost
        * Low performance
        * Bootable
        * Cannot be modified for performance
* Snapshots
    * Can copy across regions and AZs
    * Create AMI from a root disk snapshot to launch in new AZ or region
    * Point in time copy stored in S3
    * Only changed blocks (incremental) are stored in S3
    * Automatically encrypted if volumes are restored from encrypted volumes
    * Cannot share encrypted volumes (KMS key issue)
    * Application consistent snapshot options for RAID
        * Freeze the file system
        * Unmount the volume
        * Shutdown the EC2 instance

## CloudWatch
* EC2 Basic / Standard monitoring (5 minute interval / free tier)
* EC2 Detailed monitoring ( 1 minute / paid service)
* Can create dashboards and alarms (sent via SNS topics) which requires confirmation
* High resolution metrics allow you to have custom metrics under 1 minute as low as every 1 second
* CloudWatch metrics can be visualized in CloudWatch Dashboards
* CloudWatch EC2 metrics
    * CPU Usage
    * Disk Performance
    * Network Usage
    * Status Checks
* Memory usage and disk space utilization are not included by default and require CloudWatch Agent installation
* Amazon EventBridge enables event-driven responses to AWS resource state changes and third-party events
    * You can use lambda functions to respond to the state changes
* CloudWatch Logs used to aggregate, monitor and store logs
    * Requires an agent installed to send the logs
    * Stored indefinitely
    * Logs are stored in log groups. A log group is a group of log streams that share the same retention, monitoring, and access control settings. You can define log groups and specify which streams to put into each group. There is no limit on the number of log streams that can belong to one log group. 
    * You can stream custom logs. A log stream is a sequence of log events that share the same source. Each separate source of logs in CloudWatch Logs makes up a separate log stream.
* Use scripts or CloudWatch Agent to send custom metrics
* CloudWatch Logs supports centralized aggregation, metric filters, alarms, and retained log management
* Amazon EventBridge uses event buses and rules to route AWS service events and SaaS events to targets
* AWS X-Ray provides distributed tracing and service maps for analyzing application latency and errors

## CloudTrail
Monitor API calls and actions made on an AWS account
* Per AWS account and per region (recommended to enabled in all)
* Consolidate to S3 for paying account or dedicated account for logs
* Can log all API calls to AWS (since everything uses an API call)
* Includes the source of the call, when, who and what was done
* Logs for 90 days in Event history
* Beyond 90 days store the logs in S3 and process with AWS Athena
* Can be enabled in multiple regions in a single account in single click
* Can be enabled in multiple accounts in an organization in a single click
* Logs can be encrypted via KMS
* Log file validation can be enabled to prevent tampering
* CloudTrail events can be sent to CloudWatch
* Data events are high volume and expensive to enable
* Management events are management operations performed in the account
* Governance, compliance, operational and risk auditing are keyword triggers

## Elastic Load Balancers (ELB)
Load Balancers spread load across resources to provide services. The ELB does not terminate unhealthy instances just stops traffic going to it if configured and the health check fails
* Cross zone load balancing allows you to distribute the workload across all instances evenly. When not enabled the workload is distributed evenly at the availability zone level
* Cannot span regions
* Supports SSL via AWS Certificate Manager
* Autoscaling groups are associated to the ELB by means of the target group
* Request routing based on
    * Path
    * Header
    * Type of request e.g. GET
* Application Load Balancer (ALB)
    * Layer 7 (application aware)
    * Best suited for HTTP & HTTPS
    * Sticky sessions
    * Supports Web Access Firewall (WAF) attachment
* Network Load Balancer (NLB)
    * Best for TCP traffic where extreme performance is required
    * Can handle UDP traffic
    * Layer 4
    * Has no rules capability
* Gateway Load Balancer (GWLB)
    * Operates at Layer 3 and distributes traffic to third-party or AWS virtual appliances
    * Best for transparent network inspection, firewalls, and intrusion detection
* Select ALB for HTTP/HTTPS path, host, or header routing
* Select NLB for TCP/UDP connections, static IP addresses, or ultra-low latency
* Select GWLB to insert or scale a network appliance in a traffic inspection path
* Classic Load Balancer (being deprecated)
    * Not recommended for use
    * Sticky sessions
        * Bind a user session to a specific instance because of session information
    * HTTP & HTTPS traffic
    * Not recommended for new deployments
    * 504 Gateway Timeout - means it is having a hard time reaching the down stream resource e.g. EC2 web application
    * X-Forward-For (XFF) header allows you to see the originating IP address of the person making the request
    * Use the DNS name as there is no public IP address released by AWS
    * Layer 4 & 7 but not as advanced as the ALB
    * Has no rules capability

## Elastic File System (EFS)
* Storage capacity shrinks and grows as needed
* Pay per GB used
* Available over NFSv4
* Can be shared across multiple EC2 instances in the same VPC
* Scale to petabytes
* Thousands of concurrent connections
* File-based, POSIX-compatible storage
* Read after write consistency
* EC2 security group must allow NFS access to the EFS security group to mount the shared 
* Storage classes and lifecycle policies can move infrequently accessed data to lower-cost tiers

## FSx for Windows File Server
Provides fully managed shared storage built on Windows server
* Replaces on premise Windows File Servers using the FSx File Gateway for low latency access

## FSx for Lustre
Provides fully managed shared storage with the scalability and performance of the popular Lustre file syste
* Useful for machine learning and high performance computing



## Lambda
Cheap, serverless, and autoscaling compute service where you upload your code and create functions as a service. Handles scaling, operating systems, patching, etc. This is event driven or in response to HTTP requests
* Lambda Languages
    * C#, Node.js, Go, Java, Python, Ruby, Powershell
* Lambda Triggers
    * API Gateway, EventBridge, CloudWatch Logs, Kinesis, S3, SNS, SQS, DynamoDB Streams, ALB, and other supported event sources
* Each call invokes a new Lambda function (1 event = 1 function)
* Lambda functions can trigger other Lambda function(s)
* Good for short running tasks
* Pricing
    * Number of requests
    * Duration of execution
    * Memory assigned
* Limits
    * A function can run for up to 15 minutes
    * Size ephemeral storage and memory as needed within current service quotas
    * Lambda in a VPC needs NAT gateways or endpoints for internet or AWS private-network access as appropriate
* No servers
* Period of delay during the cold start (server startup and code copy). Pre-Warm to workaround
* Continuous scaling out
* Super cheap

## AWS CLI and SDK
AWS SDK provides API libraries for integrating AWS services into your applications
* Programmatic access must be enabled
* Use `aws configure` to setup CLI environment profiles in `~/.aws/credentials`
* SDK available for the following:
    * C++, Go, Java, Javascript, .NET, Node.js, PHP, Python, Ruby

## VPC
Logical datacenter in AWS
* 1 subnet = 1 availability zone
* Security groups are stateful
* Security groups do not span VPCs
* One internet gateway per VPC
* Configure route tables between subnets
* Launch EC2 into subnet of choice

### Network Access Control Lists (NACL)
* New NACL default is DENY everything
* Default NACL allows everything
* Can use one NACL for multiple subnets
* Subnet must have exactly 1 NACL assigned, the default is assigned if none is added
* Rules are evaluated in numerical order (lowest first)
* Separate inbound and outbound rules
* Has DENY rule which security groups lack
* Network Access Control Lists (NACLs) are stateless (must open ports explicitly, remember ephemeral ports)
* Allow ephemeral ports for outbound
* Useful for blocking inbound traffic

### Security Groups
* Acts as a firewall at the instance level
* A network interface can reference multiple security groups
* Security group rules are allow rules only
* Can allow IP, IP range or another security group
* All outbound allowed by default except when programmatically created
* All inbound blocked by default (no rule)
* Stateful (allowed inbound traffic is also allowed to return out)
* Changes are immediately effective
* There is no deny just allow
* Allows take precedence

### Default VPC
* All subnets are Internet Accessible
* EC2 instances have public and private address

### VPC flow logs 
* Allow you to capture the traffic sent and received by a network interface within the VPC
* Stores the source and destination IP addresses
* Can be done at VPC, subnet or NIC level
* Cannot tag flow log
* Cannot enable flow logs on peer VPC unless it is in your account
* Cannot change the configuration of a flow log after creation
* Can be sent to either S3 or CloudWatch Logs
* Amazon core infrastructure services (DNS, DHCP, Windows license, metadata address, etc.) are not included

### VPC Peering
* Route traffic between VPC in same or different accounts
* No single point of failure or bandwidth limitations
* Cannot use the same or overlapping IP address (CIDR) block
* No transitive peering. Must be directly peered
* Cannot route direct connect or internet traffic. No edge routing

### Nat Instances
* Replaced by redundant NAT Gateway (paid AWS managed service per AZ)
* Must disable source and destination traffic checking so that it can forward traffic from other instances
* Must be in a public subnet
* Instance size is determined by traffic processed
* Must have a path from private subnet to NAT instance to get out

### NAT Gateways
* AWS-managed NAT for private subnets
* Place one NAT gateway in a public subnet in each AZ for high availability
* NAT gateways are zonal; no cross-AZ failover dependency is preferable for resilient designs
* A NAT gateway incurs data processing and hourly charges, while interface and gateway VPC endpoints can reduce traffic costs

### Bastion Hosts / Jump Boxes
* Used to securely administer EC2 instances in private subnets via SSH / RDP
* Must be hardened
* Do not store private keys use SSH Forwarding
* Replaced by Systems Manager (SSM) agent to provide access

### VPC Endpoints
* Keep traffic for AWS services in the AWS network
* Two types
    * Interface endpoint
        * Costs money
        * Uses an Elastic Network Interface (ENI) with private IP (Powered by AWS PrivateLink)
        * Supports many AWS services
    * Gateway endpoint
        * Free
        * Route table entry
        * Supports with S3 and DynamoDB
* AWS PrivateLink provides private IP connectivity to supported AWS services and customer applications

## Direct Connect
Dedicated network line from on premise / co-location to AWS
* Reduces data costs
* Increases reliability
* Increases bandwidth
* 1GBps - 10GBps
* Takes time to implement the circuit
* Use redundant Direct Connect locations and/or a VPN for resilient production connectivity
* Site-to-Site VPN provides encrypted connectivity over the internet and is faster to deploy
* Direct Connect is for private, higher-capacity, or more predictable network transport, not inherently internet encryption

## S3
### 101
Key value based object store
* S3 is object-based storage allows you to upload and download files
* Files can be 0bytes - 5TB
* There is unlimited storage available
* Files are stored in buckets
* File names are the keys and the file data are the objects
* S3 bucket names are universal. That is they must be unique globally
* S3 provides strong read-after-write consistency for objects and listings after successful writes and deletes

### Buckets
* Universal namespace
* Upload an object to S3 receive HTTP 200 code
* Types
    * S3 - Standard
        * Availability 99.9%
        * Durability 99.999999999% (11 9's)
    * S3 - Intelligent Tiering
        * Uses ML to anaaylze object use and apply the best storage class based on cost and access frequency 
    * S3 - Infrequent Access
        * Availability 99.9%
        * Durability 99.999999999% (11 9's)
        * Paid retrieval but quick
        * Cheap if you access less than once per month
        * 30 days old & minimum size charged 128KB to transfer from standard
    * S3 - One Zone Infrequent Access
        * Availability 99%
        * Durability 99.999999999% (11 9's)
        * Single AZ
        * Paid retrieval
    * S3 Glacier Instant Retrieval: archive storage with millisecond retrieval
    * S3 Glacier Flexible Retrieval: minutes to hours for retrieval
    * S3 Glacier Deep Archive: lowest-cost archive storage for long-lived infrequently accessed data
    * S3 on Outposts: object storage for AWS Outposts workloads
* Control access to buckets with either bucket ACL or bucket policy (JSON granular)
* By default buckets are private and all objects stored inside them are private
* Delete markers are replicated
* Deleting individual versions or delete markers will not be replicated
* Presigned URL are created with the CLI and grant temporary timed access to an object or objects

### Cross Region Replication
* Versioning must be enabled on source and target
* Regions must be unique
* Replicates new and updated objects after rules are enabled
* Replication Time Control can provide predictable replication time for eligible objects
* Use S3 Batch Replication to replicate existing objects or retry objects that previously failed

### Versioning
* Stores all version of an object (including all writes even if you delete the object)
* Great for backups
* If the current version is deleted the previous version is presented as the object
* You can apply permissions per version
* Once enabled, versioning cannot be disable, only suspended
* Integrates with lifecycle rules
* Versioning has multi-factor (MFA) integration to confirm deletes, providing additional security
    * Only the root account using the CLI can delete the object with MFA enabled
    * MFA delete can only be enabled from the CLI

### Lifecycle Management
* Can be used in conjunction with versioning
* Can be applied to current and previous versions
* Transition rules use minimum storage duration and object size constraints for the target storage class
* Storage classes include S3 Standard-IA, One Zone-IA, Intelligent-Tiering, Glacier Instant Retrieval, Glacier Flexible Retrieval, and Glacier Deep Archive
* Lifecycle rules can expire current objects or permanently delete noncurrent versions and incomplete multipart uploads

### Transfer Acceleration
* Uses CloudFront Edge locations to speed up file transfers with S3
* Uses AWS backbone to speed up upload once it reaches CloudFront
* Uses new URL e.g. bucketname.s3.accelerate.amazonaws.com

### Static Websites
* Policy to make the entire bucket public
* Websites that require database access cannot be hosted with S3 (unless you make calls to the API Gateway and Lamda)
* Scales automatically
* Sample URL bucketname.s3-websie-us-east-1.amazonaws.com (for website enabled)

### Security and Encryption
* New buckets are private
* Send access logs to separate S3 bucket for object requests
* Bucket policies are bucket wide vs. ACL which can go to the object level
* Encryption
    * Client side encryption
    * Server side encryption
        * Amazon S3 Managed Keys (SSE-S3 / SSE-AES256)
        * KMS (SSE-KMS)
        * Customer Provided Keys (SSE-C)
    * In Transit
        * SSL/TLS

### S3 Glacier
* Glacier Instant Retrieval provides millisecond retrieval for archive data that is rarely accessed
* Glacier Flexible Retrieval offers Expedited, Standard, and Bulk retrieval options
* Glacier Deep Archive provides the lowest-cost storage with retrieval measured in hours

## Athena
Interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL. Simply point to your data in Amazon S3, define the schema, and start querying using standard SQL.
* Serverless
* Process unstructured, semi-structured and unstructured data
    * CSV, JSON, Avro, Apache Parquet and Apache ORC
* Integrates with Amazon Quick for visualization
* Best for when data is in S3 and you do not want to manage infrastructure

## Glue
Serverless data integration service that makes it easy to discover, prepare, and combine data for analytics, machine learning, and application development
* Supports data in other services e.g. Aurora, RDS MySQL, RDS Oracle, RDS PostgreSQL, RDS SQL Server, RedShift, DynamoDB and S3
* Use AWS Glue Data Catalog for metadata discovery and AWS Glue jobs or crawlers to prepare data for analytics

## AWS Lake Formation
Centralized permissions and governance for data lakes stored primarily in Amazon S3
* Integrates with the AWS Glue Data Catalog
* Supports column-, row-, and table-level access controls for compatible analytics engines
* Use for governed data lake access instead of maintaining separate, inconsistent S3 and database policies

## Amazon EMR and AWS Batch
* Amazon EMR runs managed Hadoop, Spark, Hive, Presto, and other big-data frameworks
* Use EMR for large-scale distributed processing of data on EC2 or serverless compute
* AWS Batch efficiently schedules and runs many containerized batch jobs and can dynamically provision EC2 or Fargate capacity
* Use Batch for job scheduling and dependency management; use EMR for big-data processing frameworks

## Amazon Managed Streaming for Apache Kafka (MSK)
* Managed Apache Kafka clusters for event streaming and decoupling applications
* Use MSK when an application requires Kafka APIs or cannot be migrated directly to Kinesis
* Amazon Kinesis is AWS-native and simpler to operate; MSK is appropriate for existing Kafka ecosystems

## Storage Gateway
Connects an on-premises software appliance (Virtual Machine supporting VMware ESXi or Microsoft Hyper-V) with cloud-based storage.
* Gateway type
    * File Gateway (NFS/SMB): Stores files as objects in S3 with local on-premise cache for low latency access of recently accessed data
    * Volume Gateway (iSCSI): Block storage in S3 with point-in-time backups as EBS snapshots
        * Stored volumes 1-16TB: Primary data on-premise
        * Cached volumes 1-32TB: Stored on AWS cached on-premise
    * Tape Gateway (VTL): Back up data to S3 and archive to Glacier using existing tape rotation process

## Datasync
Secure, online service that automates and accelerates moving data between on premises and AWS storage servics. Can copy between NFS, SMB, Hadoop, Snowcone, S3, EFS, FSx and FSx Lustre

## AWS Backup
Centralized backup service for supported AWS resources
* Supports backup policies, schedules, retention, cross-account and cross-Region copies, and centralized monitoring
* Use backup vault policies and encryption to protect recovery points

## Disaster Recovery
Choose a strategy based on recovery time objective (RTO), recovery point objective (RPO), cost, and operational complexity
* Backup and restore: lowest cost, longest recovery time
* Pilot light: core systems remain running while most environment components are restored
* Warm standby: a reduced-scale but fully functional environment runs continuously
* Multi-site active-active: highest availability and shortest recovery time, with higher cost and complexity
* RPO defines the maximum acceptable data loss measured backward in time
* RTO defines the maximum acceptable time for recovery after a disruption
* Route 53 health checks, replication, backups, and infrastructure automation determine whether the measured RPO and RTO can be met

## Elastic Beanstalk
Select a platform for your code, upload it (zip file including the .config files in the .ebextensions folder) and AWS provisions and operates the application infrastructure
* Based on CloudFormation
* Use S3 if application code exceeds 512MB
* Provisions
    * ELB
    * ASG
    * EC2 instances
    * Monitoring
    * Blue / Green deployments available
    * Security to rotate RDS passwords
    * Supports docker deployments for custom applications
* Environments supported
    * Java, .NET, PHP, Node.js, Python, Ruby, Go and Docker

## Security Token Service
Provides limited temporary access to AWS resources
* Via federation typically Active Directory
* No IAM user needed
* Uses SAML
* Identity broker - Service that allows you to take identity from point A and federate or join it to point B
* Identity store - think Active Directory, Facebook or Google login stores
* Identities - user of a service
Provides
* Access key
* Secret key
* Duration - time authentication is valid
* Token
Sequence of events
* User -> Application -> Identity Broker -> Identity Store (LDAP) -> AWS STS -> Application -> AWS Service -> AWS IAM -> Temporary access to AWS service

## AWS Secrets Manager
Stores, rotates, retrieves, and manages application secrets
* Integrates with IAM for fine-grained access control
* Supports rotation for supported AWS and custom database credentials
* Prefer Secrets Manager for secrets that require management and rotation; use Systems Manager Parameter Store for parameter configuration and lower-cost secret storage options

## AWS KMS
Creates and controls cryptographic keys used to protect AWS resources and application data
* AWS managed keys simplify common service encryption use cases
* Customer managed keys provide key policies, grants, rotation, and auditability
* Envelope encryption encrypts data with a data key that is encrypted by a KMS key
* Resource permissions alone are insufficient; both the IAM policy and key policy must allow an action when required

## AWS Certificate Manager (ACM) and TLS
* ACM provisions, manages, renews, and deploys public or private TLS certificates for supported AWS services
* Use ACM certificates with supported load balancers, CloudFront, API Gateway, and other integrated services
* TLS protects data in transit; configure applications and endpoints to redirect HTTP to HTTPS and require modern protocols
* DNS validation is preferred for most public certificates because it supports automation and renewal

## AWS CloudHSM
* Provides single-tenant, customer-managed hardware security modules
* Use when applications require dedicated HSMs or cryptographic keys outside KMS-managed key stores
* AWS KMS is generally simpler for AWS-native encryption; CloudHSM is appropriate for compliance or application requirements that KMS cannot meet

## AWS Directory Service
* AWS Managed Microsoft AD supports managed Active Directory domains and directory-aware applications
* AD Connector forwards directory requests to an existing on-premises Active Directory
* Simple AD is a low-cost standalone directory for basic use cases
* Use IAM Identity Center or IAM roles to provide federated access rather than embedding directory credentials in applications

## AWS Security and Compliance Services
* AWS Security Hub provides a consolidated security posture and supports findings from supported AWS services
* AWS Firewall Manager centrally administers WAF, Shield Advanced, security groups, and Network Firewall across organizations
* AWS Artifact provides access to AWS compliance reports and agreements
* AWS Config evaluates resource configuration and compliance against rules and can detect configuration drift

## AWS WAF, Shield, and Network Firewall
* AWS WAF filters and inspects web requests using managed, IP, geographic, rate-based, and custom rules
* AWS Shield Standard provides automatic DDoS protection for AWS resources
* AWS Shield Advanced provides expanded DDoS protection, cost protection, and AWS DDoS Response Team support
* AWS Network Firewall provides managed stateful and stateless network inspection for VPC traffic

## GuardDuty
Threat detection service that continuously monitors AWS accounts, the data stored in S3 and workloads for malicious activity using machine learning, anomaly detection, threat intelligence 
* Utilizes data from the services below without you enabling them
    * CloudTrail Events
    * VPC Flow Logs
    * DNS Logs
* Starts working immediately
* No performance penalty
* Does not retain events or logs
* Detects
    * Reconnaissance e.g. port scanning
    * Instance compromise
    * Account compromise
    * S3 bucket compromise
* Trigger automated actions via Lambda
* Option to provide your own threat intelligence

## Macie
Discover and protect sensitive data in S3 by classifying the data and security along with the access controls in place then uses pattern matching and machine learning to detect sensitive data. Results are sent to Amazon EventBridge (CloudWatch Events)

## Inspector
Automated vulnerability management service that continually scans EC2 and container workloads for software vulnerabilities and unintended network exposure
* Requires SSM Agent for EC2 software scanning

## CloudFront Content Delivery Network
Content distribution network (CDN) that makes web / video content load faster by providing a cache closer to the user
* Edge location is the location where the content is cached. Separate from regions and AZ
* Origin is all the files that the CDN will distribute. Can be S3 bucket, EC2 instances, ELB instance, Route53 or non AWS file store
* Distribution is the name given to a collection of Edge locations
* Edge locations can be written to (process uploads)
* Objects are cached for a TTL
* Cache can be cleared / invalidated but there is a charge
* Origin can be a folder in an S3 bucket, EC2, ELB
* S3 origins should use Origin Access Control (OAC) instead of public bucket access
* All HTTP methods are supported via the distribution including PUT and POST
* Restrict view access via using signed URLs and signed cookies
* Can further protect using WAF (Web Application Firewall)
* CNAMES can be specified
* OAC and signed URLs or signed cookies can restrict access to CloudFront content
* SSL can be a custom certificate
* Content can be restricted by geography
* Types of distributions
    * RTMP / RTP for video streaming
    * Static website hosting
* Lambda@Edge allows you to pass the select requests and responses to Lambda

## Global Accelerator
Improves the performance of user traffic by up to 60% by using the AWS global network infrastructure
* Customer is provide 2 global static IP addresses to serve as entry points to their applications
* Automatically re-routes the traffic to the nearest healthy available application endpoint

## AWS Snow Family
Provides offline data migration and edge compute.
* Snowcone is portable for small-scale edge and migration workloads
* Snowball Edge provides local block or object storage and can run EC2 or Lambda workloads
* Snowmobile moves extremely large datasets using a ruggedized data-transfer vehicle

## Route 53
### 101
Domain Name System (DNS) translates IP addresses to human readable friendly names and vice versa
* IPv4 uses a 32-bit address space
* IPv6 uses a 128-bit address space
* Name servers have the DNS records for a domain
* Domain registrar 3rd party used to register domains
* Start of Authority (SOA) contains information about the DNS zone and associated records
* ELBs provide names and never IP addresses
* A records convert directly to an IP address
* CNAME records convert to another name which can then be converted to an IP address
* Time to Live (TTL) is the time the DNS record will be cached for. Reduce the TTL to propagate changes quickly
* Alias records can be used with naked domain names and CNAME records cannot e.g. m.example.com can have an ALIAS of example.com but not a CNAME
* Alias records are better / faster because AWS automatically reflects ELB and other service IP address changes
* Alias records can point directly to AWS resources by name and automatically gets updated
* Uses health checks to determine if your application is healthy and use that in routing traffic

### Route53 Resolver
Used in hybrid environments to route DNS queries between your VPC and on premise networks
* Inbound and outbound
* Inbound only allows queries into your VPC based on an endpoint
* Outbound allows queries to your on premise network

### Policies
Traffic flow visual editor allows you to create different policies and version them
* Simple Routing (default)
    * Returns all the IP addresses in the policy in random order
    * Single or multiple IP addresses
* Weighted Routing
    * Returns the IP address response based on a weighted / fractional value specified
    * Multiple records
    * Blue / Green deployments to send fractional amounts of traffic
* Latency Routing
    * Records created per region
    * DNS query determines which regions have records and which region has the lowest latency for the requester
* Failover Routing
    * Used for Active / Passive setups
    * Uses health check to validate the primary / active node health
    * Returns the IP address of the passive node when the active node health check fails
* Geolocation Routing
    * Routed by location in the world you are coming from
* Geoproximity Routing
    * Can only be created by Traffic Flow editor
    * You can create proximities around each region and then set boundaries for routing to each region
* Multivalue Routing
    * Randomly returns multiple IP addresses up to 8 so if the first is not available the client software will try the rest
* Route 53 health checks can remove unhealthy endpoints from DNS responses
* Combine failover routing with health checks for active/passive architectures
* Geolocation routing selects a response based on the user's location
* Geoproximity routing supports bias-based geographic traffic distribution
* Geoproximity routing also supports bias-based routing; use it for geographic traffic distribution or gradual regional changes

## Databases
### 101
* RDS (OLTP) - Relational DB Types - Tables, rows, fields
    * MySQL
    * MS SQL Server
    * Oracle
    * Aurora
    * MariaDB
    * PostgreSQL
* NoSQL/JSON
    * DynamoDB
* RedShift (Data Warehousing)
* Elasticache (In memory caching)
    * In memory caching used to deploy, operate and scale performance of web applications
        * Memcache
        * Redis

### RDS
* Automated backups
    * Enabled by default
    * Restore to any point (to a second) within retention period
    * Retention period 1-35 days
    * Daily snapshots & transaction logs
    * Backups free to the size of the database
    * Stored in S3
    * IO suspended during backup window
    * Customer sets backup window
    * Deleted when you delete the DB (take a user initiated backup i.e. a snapshot to preserve a database copy)
* Snapshots
    * User initiated
    * Stored until you delete it
* Restores
    * Creates a new database with new name
* Encryption at rest with KMS
    * To encrypt, copy the snapshot with the encryption enabled then restore the snapshot to a new database
* Replication
    * Multi-AZ
        * Replicates the database synchronously to another AZ
        * Primary failures move the name to the secondary database in the next AZ automatically as a part of the failover process
        * Used for HA
        * Supported by Aurora, SQL Server, MySQL, PostgreSQL, MariaDB & Oracle
        * Supports read replicas
        * Single endpoint name (see automatic name move)
        * Automated backups are taken from the standby
        * Must be in the same region
        * Standby cannot be used as the engine is inactive
        * Upgrades take place on the primary instance
    * Read replicas
        * Replicated asynchronously
        * Send read requests to read replicas to improve performance
        * Not for DR
        * Replica limits vary by database engine and region
        * Can be used with Multi-AZ
        * Automated backups must be enabled
        * Supported by MySQL, MariaDB, PostgreSQL & Aurora
        * Can also have read replicas but watch latency
        * Each replica has unique endpoint name
        * Can be prompted to master (must rebuild replication out manually)
        * Extendable to cross-AZ and cross-region

### DynamoDB
NoSQL database
* Name value pair must not exceed 400KB
* Millisecond access times
* SSD Storage
* Across 3 facilities in a region
* Global tables allows you to span regions
* Row = Item
* Eventually consistent model (default and best performance)
* Strongly consistent model available (use when read required 1 second after write)
* Expensive for large number of writes, cheap for large number of reads
* Read / Write capacity units is the important metric. Scales dynamically as you make the changes
* Query non-primary key attributes using secondary indices
* DynamoDB supports on-demand and provisioned capacity modes
* DynamoDB Streams can trigger Lambda for change-event processing
* Global tables provide active-active replication across selected Regions

### RedShift
Online Analytical Processing (OLAP / Data Warehousing) to analyze massive amounts of data
* Single node (160GB)
* Multi node
    * Leader node - client connection (no charge)
    * Compute nodes (charge), up to 128
    * Data automatically distributed across nodes
* Columnar data storage reduces IO
    * Stores data together as columns rather than rows
    * Reduces IO since only the column is fetched rather than entire row
    * Allows for easy compression
* Charged for compute nodes, data transfer and backup
* Encrypted in transit via SSL
* Encrypted at rest with KMS or CloudHSM keys
* Loaded from S3, Elastic Map Reduce, DynamoDB
* Handles own keys or via KMS
* Does not require indexes
* Operates in a single AZ
* Keeps 3 copies (original, replica and backup in S3)
* Uses Massively Parallel Processing (MPP) to distribute queries and loads
* Two node types
    * Dense compute (dc): high compute performance but less storage
    * Dense storage (ds): lots of storage

### Purpose-Built Databases
* Amazon DynamoDB: key-value and document workloads requiring scale and low latency
* Amazon Aurora: MySQL- or PostgreSQL-compatible relational workloads
* Amazon RDS: managed commercial and open-source relational engines
* Amazon ElastiCache: in-memory caching and session or real-time data structures
* Amazon DocumentDB: MongoDB-compatible document workloads
* Amazon Neptune: graph workloads
* Amazon Keyspaces: Apache Cassandra-compatible workloads

### Elasticache
Caches are optimized for fast retrieval with the trade off that the data is not durable
* Great for reducing read stress on a database that is not changing frequently
* Best in the same VPC to avoid latency
* Memcache is a single AZ solution
    * Multi-threaded
    * Simple, fast key/value store
    * Great for caching HTML fragments
* Redis supports replication and optional Multi-AZ for cache availability
    * Replication
    * Snapshots
    * Advanced data structures
    * Very good for leaderboards, geospatial data or unread notifications
* Cluster mode and read replicas can improve Redis scalability and availability

### Aurora
* MySQL & PostgreSQL compatible
* Commercial DB at minimal cost
* Keeps 2 copies in each AZ across 3 AZ
* Up to 15 replicas
* Can span multiple regions with Aurora Global Database
* Backups and failover are handled automatically
* Aurora Serverless v2 scales capacity for intermittent or variable workloads

### Aurora Serverless
Automatically starts and scales up to application needs and is good for infrequent, intermittent and unpredictable workloads

### RDS Proxy
Fully managed database proxy that pools and shares database connections
* Reduces stress on database engines during application bursts
* Improves availability for some failover scenarios and integrates with IAM and Secrets Manager
* Use for applications that open many database connections or frequently recreate connections

### Database Migration Service
Helps to migrate database to AWS quickly and securely by allowing the source database to remain fully operational during the migration.
* Replication can be one time or ongoing
* Homogeneous migrations move between compatible database engines
* Heterogeneous migrations move between different database engines
* Replication to S3 to build data lakes
* Replication to RedShift to build data warehouses
* DMS performs data migration and ongoing replication
* Schema Conversion Tool (SCT)
    * Converts database schemas for heterogeneous migrations
    * Use DMS to move data after or alongside the SCT conversion
    * SCT does not perform ongoing row-level replication

## Simple Queuing Service (SQS)
Distributed queue system for message awaiting processing (always a pull based system). Used for application integration
* Great way to decouple application components
* Messages can contain from 1 byte up to 256KB of data
* Messages can stay from 1 minute to 14 days (default is 4 days)
* Visibility timeout is the amount of time a message is hidden from the queue after being picked up for processing
* Default visibility timeout is 30 seconds with a minimum of 0 seconds and a maximum of 12 hours. Configure based on the time to process each message
* Messages will be processed at least once
* Short polling (default) returns immediately even when no messages are in the queue
    * Use only if you need the message right away
* Long polling checks periodically and only returns a response when a message exists or timeout is reached
    * Reduces costs since it reduces the number of polls
* Queue types
    * Standard queue - best effort ordering
    * FIFO queue - guaranteed ordering
        * Limited to 300 transactions / second

## Messaging and Eventing
* Amazon SNS provides push-based fanout to multiple subscribers
* Amazon SQS provides durable pull-based decoupling and buffering
* Amazon MQ provides managed Apache ActiveMQ or RabbitMQ for migrating applications that use broker protocols
* Amazon EventBridge provides event routing using rules and event buses

## CloudFormation
Used to automate the provisioning of resources in AWS
* Written in JSON or YAML
* If error encountered during a deploy a ROLLBACK_IN_PROGRESS state will be assumed
* Templates larger than 51,200 bytes have to be loaded from S3 not direct upload
* NestedStacks allows you to break larger templates into smaller ones
* A template MUST have at least 1 resource
* Supports drift detection at the StackSet
* Does not check drift of default values
* AWS Config also has a rule to help detect drift in StackSets
* Components of a CloudFormation Template
    * Metadata extra information about template
    * Description describe the template purpose
    * Parameters allows users to pass information into template
    * Transforms apply macros
    * Outputs are exported from the current stack for import into other stacks
    * Mappings map keys to values for use like a lookup table
    * Resources define what to provision
    * Conditions determine where resources are created and with which attributes

## Simple Notification Service (SNS)
Setup operate and publish/push messages from the cloud to subscriber via topics or other applications for integration
* Platform application endpoint (mobile push), Text (SMS), email (text or JSON), SQS, Lambda or HTTP endpoint (webhooks)
* Instant push no polling
* Topics can be encrypted using a KMS key
* Stored across multiple AZs

## AWS Step Functions
Serverless workflow orchestration for coordinating distributed applications and microservices
* Standard workflows provide durable, exactly-once workflow execution with audit history
* Express workflows provide high-volume, event-driven, short-duration execution
* Supports sequential, parallel, retry, catch, and wait patterns

## API Gateway
Managed service to publish, maintain, monitor and secure APIs at scale
* API caching improves performance by storing response for a specified TTL
* Web pages need the same origin policy so use cross-origin resource sharing (CORS) to address
    * Allows restricted from different domains
    * Setup using HTTP headers
    * Client enforces CORS
* Throttle requests to prevent attacks. 10000 requests/s by default
* Publish multiple versions of your API using stages with a unique URL
* You have to deploy using the Deploy API action
* Resources are your URL and can have children
* You can use a custom domain
* Same origin policy helps to prevent cross site scripting (XSS) attacks
* Log results using CloudWatch
* API Gateway cache your responses to API calls within a TTL
* Integration types
    * Lambda
    * HTTP
    * Mock
    * AWS Service
    * VPC Link

## Kinesis
Collecting, processing and analyzing streaming data generated continuously from thousands of sources, sending small data records simultaneously (stock prices, social network data, etc.). Typically in real-time.
* Makes it easy to analyze and process streaming data
* Producers send data to streams which are then accessed to by consumers
* Great way to bring big data (news logs, social media feeds) into the AWS cloud for consumption by RedShift for business intelligence or Elastic Map Reduce for big data processing
* Core services
    * Streams
        * 24 hour default to seven day (168 hours) retention
        * Retention can be extended up to 365 days
        * Uses shards
        * Lots of consumers
        * Consumers have to be manually added
        * Runs all the time so expensive
    * Firehose
        * No data retention
        * Cheaper
        * Transformed and sent to another service
        * Sends data to S3
        * No need to worry about consumers
        * No shards
        * Single consumer
    * Analytics
        * Run SQL queries of data in Kinesis
        * Needs Kinesis Data Streams/Firehose as input & output
    * Video Streams
        * Ingests video and audio encoded data
        * Consumers SageMaker and Rekognition

## Elastic Container Service (ECS)
Build, test and deploy applications quickly using containers
* Highly reliable
* Infinitely scalable
* Standardized into containers
* Smaller than virtualization (no redundant software needed so higher density)
* Benefits
    * Consistent delivery
    * No worries about dependencies as they are bundled in the container
    * Better resource management
    * Very portable
    * Microservice
* Components
    * Docker image (readonly)
    * Docker container (launched from the image)
    * Layers / Union File System
    * Dockerfile
    * Docker engine
    * Docker client
    * Docker registry / Store / Hub
* Amazon EC2 Container Registry (ECR) is the AWS Docker Registry
* Amazon ECS runs containers on EC2 or AWS Fargate
* Amazon EKS provides managed Kubernetes control planes
* Amazon ECR stores, manages, and deploys container images
* Task definitions
    * Required to run Docker containers
    * Task definitions contain instructions
    * Parameters for running CPU, memory, links to other containers
    * JSON format
    * Network Configuration
    * Startup commands for application
    * Environmental variables
* Auto scales if a task fails
* ECS Clusters
    * Default cluster provided per region
    * Contains different instance types
    * Only one cluster
    * IAM restricts access
* ECS Scheduler
    * Handles ELB registration
    * Container agent installed automatically on special ECS AMI (no windows)
    * EC2 instances use IAM roles to access ECS etc.
    * Access to EC2 for ECS is allowed
* ECS runs containers with EC2 for control or Fargate for serverless infrastructure management
* EKS runs Kubernetes workloads and is appropriate when Kubernetes APIs or ecosystem tooling are required
* Lambda is usually simpler for short-lived event-driven functions that fit its runtime model
* Use Fargate for containers when no EC2 host management is required

## Active Directory Integration
* SAML authentication supported
* ADFS -> AD -> SAML -> AssumeRolewithSAML -> Temporary credentials assigned

## AWS Organizations (All features or consolidated billing)
Account management service that enables you to consolidate multiple AWS accounts to centrally manage them via policies
* Automate AWS account creation and management
* Control access to AWS Services (service control polices)
* Consolidate billing
    * Paying account manages linked accounts at the organization level broken out by accounts
    * Linked accounts are independent (20 limit)
    * Volume pricing
    * Easier to track charges
    * Reserved EC2 instances
        * Will use all available reserved instances in the linked accounts before going to on demand pricing
* Always multifactor root account with strong & complex password
* Paying account for billing only no resource deployment
* Enable monitoring on the paying account for billing alerts to include all linked account data
* Manage all features
* Groupd accounts into Organizational Units (OU) which you can then apply policies to. Typically the separation is based on infrastructure access and security
* **Control Tower** can help you to get a Landing Zone setup quickly with Organizations with **Config** rules and service control policies to provide guardrails in each account

## AWS Cost Management
* AWS Cost Explorer helps visualize and analyze AWS spending and forecasts
* AWS Budgets sets custom cost, usage, or reservation alerts
* AWS Cost and Usage Report provides detailed cost and usage data for analysis
* Cost allocation tags and linked accounts support chargeback and cost attribution
* Compute Savings Plans and EC2 Instance Savings Plans provide different commitment flexibility
* Compute Savings Plans offer broad flexibility across EC2, Lambda, and Fargate
* EC2 Instance Savings Plans offer larger savings for commitment to a specific instance family and Region
* Use Reserved Instances for predictable steady-state capacity when reservation terms match the workload
* Use Spot for interruptible workloads that can tolerate instance replacement
* Minimize public, cross-Region, and cross-AZ transfer costs by placing resources appropriately and using VPC endpoints
* Compare one shared NAT gateway with zonal NAT gateways for cost, availability, and single-AZ failure behavior
* Use storage lifecycle rules and appropriate S3 storage classes to reduce long-term object storage cost
* Right-size compute and database resources using utilization metrics and cost-and-usage data

## AWS Support
* Basic
* Developer
* Business
* Enterprise

## Cross Account Access
* Work productively in multiple AWS accounts
* Users groups, roles and policies to achieve
* Needs both account numbers

## Tagging
* Uses key value pairs
* Is metadata for resources
* Tags can be inherited
* Case sensitive
* Very important for pricing allocation

## Resouce Groups
* Makes it easy to group resources based on tags assigned e.g. Region, Name or Project
* Classic Resource Groups are global
* AWS Systems Manager Groups are per region and you can run commands against them

## Well Architected Framework
### Business Benefits
* Zero upfront infrastructure investment
* Just in time infrastructure
* More efficient resource utilization
* Usage based costing
* Reducted time to market

### Technical Benefits
* Scriptable infrastructure for automation aka. Infrastructure as Code
* Auto-scaling
* Proactive scaling
* Efficient development lifecycle
* Improved testability
* Disaster recovery and business continuity
* Overflow traffic to the cloud

### Design Principles
* Design for failure
* Decouple the components think SQS
* Elasticity (time-based, event-based or auto-scaling metric based)

### General Principles
* Stop guessing capacity
* Test systems at production scale (quick & cheap with cloud)
* Automate to make experimentation easier
* Allow for evolutionary architectures
* Data-driven architectures
* Simulate important days for testing

### 5 pillars of Architecture
* Operational Excellence
    * Automate change execution and responses
    * Plan changes and account for operational events
    * Perform operations with code
    * Align operations to business objectives
    * Make regular small incremental changes
    * Test for response to unexpected events
    * Learn from past events and failures
    * Keep standard operating procedures updated
    * Standardize and automate operations
    * Avoid downtime and large changes
    * Centralize and automate monitoring
* Cost optimization
    * Use to reduce operating costs to a minimum and use the cost savings for other business activity
    * Transparent assignment of cost for clear expenditure allocation
    * Use managed services to reduce cost of ownership
    * Trade capital expense for operating expense
    * Benefit from the economies of scale (in short use the cloud)
    * Stop spending on data center operations (see economies of scale)
    * Definition
        * Match supply to demand (serverless, autoscaling)
        * Use cost effective resources
        * Expenditure awareness (provision in seconds, use tags to track costs, turn off what is not in use, budgets and billings alerts)
        * Optimizing over time (investigate new services and resources to see if it works better for you)
* Security
    * Apply security at all levels
    * Enable traceability
    * Automate responses to security events
    * Focus on securing your system (shared responsibility model)
    * Automate security best practices
    * Definition
        * Data protection
            * Versioning
            * Never moves the data to other regions without your permission
            * Encrypt at rest and in motion
            * Rotate keys
        * Privilege management
            * Role-based access
            * Access Control Lists
            * Password management policies
            * Multifactor Authentication is a must
        * Infrastructure protection
            * Secure the VPC
            * AWS handles the physical infrastructure protection
        * Detective controles
            * Use AWS Config, CloudTrail and CloudWatch
* Performance Efficiency
    * Using compute resources efficiently to meet requirements
        * Democratize advanced technologies
        * Go global in minutes
        * Use serverless architectures
        * Experiment more often
        * Definition
            * Compute
            * Storage
            * Database
            * Space-time tradeoff
* Reliability
    * System recovers from infrastructure failure or service disruption
        * Test recovery
        * Automatically recover from failure
        * Scale horizontally to increase availability
        * Stop guessing capacity
    * Definition
        * Foundations - think service limits
        * Change management - effect on application and infrastructure
        * Failure management - assume everything will fail
