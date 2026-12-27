# Sand | AWS platform plan

**Target** · A private GitHub monorepo and a small AWS environment for practicing enterprise deployment patterns on **$100/month**. The example build costs about **$70/month** in US East (N. Virginia).

**Status** · Architecture proposal. The paths below describe the repository to build. No infrastructure has been deployed.

[API traffic](#api-traffic) · [Networking](#networking) · [Repository](#repository) · [Delivery](#delivery) · [State and secrets](#state-and-secrets) · [Budget](#budget) · [Acceptance checks](#acceptance-checks)

## API traffic

Use **API Gateway HTTP API** as the public entry point. Choose a backend per route. The example below shows two routes to illustrate the choices. The initial budget uses EC2 for both.

```mermaid
flowchart TD
    Client["API client"] -->|HTTPS| Gateway["API Gateway HTTP API"]
    Gateway -->|"/customers"| Link["VPC Link"]
    Link -.->|Discover IP and port| Map["AWS Cloud Map"]
    Gateway -->|"/orders"| Function["Lambda"]
    subgraph VPC["Sand VPC"]
        Link -->|Private HTTP integration| VM["EC2 API service"]
        Function -->|VPC attachment| ENI["Lambda network interface"]
        VM -->|TCP 5432| DB["PostgreSQL"]
        ENI -->|TCP 5432| DB
    end
```

- **EC2** — Register the service's private IP and port in Cloud Map. API Gateway uses discovery to select a backend. Keep registrations current during replacement and deregister unhealthy targets. Allow the application port from the VPC Link security group. This design avoids a dedicated load balancer.
- **Lambda** — Use the native API Gateway integration. Attach the function to private subnets for database access. Limit concurrency to protect the database connection budget.
- **Public access** — Require authorization on application routes, set throttles and log request IDs. Choose the JWT issuer with the application team. Keep direct access to private services restricted.
- **PostgreSQL** — Select one implementation per OLTP deployment. Allow TCP 5432 from approved workload and migration sources. Give each service its own database role.

| OLTP option | Terraform provisions | Configuration and operations |
|---|---|---|
| EC2 | VM, encrypted EBS, instance profile, security group | Ansible installs PostgreSQL, configures access and ships backups to S3 |
| RDS PostgreSQL | DB instance, subnet group, parameter group, backups | Use service settings and SQL migrations. Start with Single-AZ and Standard Database Insights |
| Aurora PostgreSQL | Cluster, compute, subnet and parameter groups | Use cluster settings and SQL migrations. Verify actual idle time before relying on auto-pause |

Expose a consistent database endpoint, port and secret reference to applications. Changing the infrastructure stack requires a separate data migration, validation and cutover plan.

## Networking

**One public EC2 instance, one EC2 network interface, two independent roles.** Linux handles outbound NAT. WireGuard provides optional developer access over a virtual tunnel. API Gateway handles public API traffic independently of this VM. Nginx is deferred.

```mermaid
flowchart TD
    App["Private app or runner"] -->|Default route| Edge
    Laptop["Developer laptop"] -->|WireGuard UDP 51820| EIP
    subgraph Public["Public subnet in AZ A"]
        Edge["edge01 · one ENI · 10.10.0.10"]
        Edge -->|Forward and masquerade| Out["Same ENI · public subnet route"]
        Edge -->|Tunnel interface wg0| VPN["VPN forwarding policy"]
    end
    Out --> IGW["Internet Gateway"]
    IGW -->|Source translated to Elastic IP| Internet["Internet"]
    EIP["Elastic IP via Internet Gateway"] --> Edge
    VPN -->|Approved destinations only| Services["Private APIs and PostgreSQL"]
```

### Why one NIC works

For an outbound request, the private subnet sends the packet to the edge ENI. Linux changes the source from the workload IP to **10.10.0.10** and forwards it back through that ENI. The public subnet's default route now applies. The internet gateway translates the edge private address to its Elastic IP. Connection tracking reverses the translations for replies.

| Subnet purpose | AZ A | AZ B | Default route |
|---|---|---|---|
| Public | `10.10.0.0/24` | `10.10.1.0/24` | Internet gateway |
| Management | `10.10.10.0/24` | `10.10.11.0/24` | Edge ENI |
| Applications | `10.10.20.0/24` | `10.10.21.0/24` | Edge ENI |
| Database | `10.10.30.0/24` | `10.10.31.0/24` | Only for self-managed hosts needing outbound access |

All tables retain the VPC local route for `10.10.0.0/16`. Private subnet tables serving VPN clients also route `10.250.0.0/24` to the edge ENI. Use a free S3 gateway endpoint for associated private route tables. Check for home network overlap before fixing these ranges.

| Owner | Edge responsibilities |
|---|---|
| Terraform | Create the public subnet attachment, Elastic IP, security group and routes. Disable source/destination checking on the edge interface |
| Ansible | Enable persistent IPv4 forwarding, configure nftables, install WireGuard and manage approved peer public keys |
| Developer | Generate a unique key pair locally. Keep the private key on the workstation. Route only approved AWS ranges through the VPN |

Permit UDP 51820 from approved developer addresses where practical. Separately allow the private subnet traffic that must traverse NAT. Use a default-deny forwarding policy with explicit rules for established replies, approved egress and permitted VPN flows. Masquerade only internet-bound workload traffic. Preserve VPN source addresses for database and application rules. Keep inbound SSH closed.

**Failure boundary.** One edge VM is a single point of failure for VPN and internet egress. Traffic between VPC subnets normally bypasses the edge, so enforce workload isolation with security groups. Use SSM Session Manager for administration. The edge reaches SSM through its own internet route. Private hosts using NAT can lose SSM access if the edge fails. Keep a tested edge rebuild procedure.

## Repository

Environment paths select reusable stacks and supply values. Each stack groups Terragrunt units. Each unit wraps a Terraform module and owns a distinct state key.

```mermaid
flowchart TD
    E["iac/envs/sand/database/oltp/"] -->|Select one stack| S["iac/stacks/database/postgresql-ec2/"]
    S --> U["iac/units/compute/ec2/"]
    S --> D["iac/units/storage/ebs/"]
    S --> G["iac/units/networking/security-group/"]
    U --> M["iac/modules/compute/ec2/"]
    D --> B["iac/modules/storage/ebs/"]
    G --> N["iac/modules/networking/security-group/"]
```

| Repository path | Purpose |
|---|---|
| `iac/bootstrap/` | State bucket, GitHub OIDC provider and initial deployment roles |
| `iac/modules/` | Terraform modules organized under networking, IAM, security, compute, storage, database and CI/CD |
| `iac/units/` | Reusable Terragrunt wrappers with module sources, dependencies and defaults |
| `iac/stacks/` | Landing zone, edge, CI/CD, ingress, database and application compositions |
| `iac/envs/root.hcl` | Shared backend, provider and naming configuration |
| `iac/envs/sand/env.hcl` | Account, region, CIDRs, tags and environment defaults |
| `iac/envs/sand/landing-zone/` | VPC, subnets, base route tables, internet gateway, endpoint, IAM and budget alerts |
| `iac/envs/sand/edge/` | Edge VM, ENI, Elastic IP and dependent routes |
| `iac/envs/sand/cicd/` | VPC-connected CodeBuild project, security group, webhook and artifact resources |
| `iac/envs/sand/database/oltp/` | Select PostgreSQL on EC2, RDS or Aurora |
| `iac/envs/sand/apps/<service>/` | Select EC2 or Lambda per service |
| `iac/envs/sand/ingress/` | HTTP API, routes, authorizers and optional VPC Link and Cloud Map |
| `ansible/roles/` | Reusable common, linux_routing, nftables, nat, wireguard, postgresql, pgbackrest and app_server roles |
| `ansible/playbooks/` | Compose roles in edge.yml, nat.yml, wireguard.yml, postgresql.yml and app-server.yml |
| `ansible/inventories/sand.aws_ec2.yml` | Discover hosts from Terraform-managed EC2 tags |
| `ansible/envs/sand/` | Per-environment values under edge/, database/oltp/ and apps/ |
| `database/migrations/` | Versioned SQL changes independent of infrastructure and OS releases |
| `apps/` | Developer-owned source, tests and packaging. Internal layout left open |
| `.github/workflows/` | Plan, apply, configuration, build, deploy, migration and smoke-test workflows |

Use `terragrunt.stack.hcl` at each environment deployment path to reference the catalog stack. Keep generated units out of Git. Changing a shared module or role should trigger checks for its consumers, even if no environment files changed.

### Ansible example

```mermaid
flowchart TD
    Values["ansible/envs/sand/edge/"] --> Play["ansible/playbooks/edge.yml"]
    Inventory["EC2 inventory by tag"] --> Play
    Play --> NAT["roles/nat"]
    Play --> WG["roles/wireguard"]
    NAT --> FW["roles/nftables"]
    WG --> FW
    FW --> Host["sand-edge-01"]
```

Tag the same instance with `Environment=sand`, `Nat=true` and `WireGuard=true`. Explicitly load the environment files in each playbook. Render the complete firewall policy from shared inputs, validate it before applying, and keep a rollback copy. Running either role alone must preserve the other role's rules. Splitting the roles later requires new infrastructure, routing and inventory tags.

## Delivery

**GitHub-hosted runners can provision the entire landing zone.** They call AWS control-plane APIs using short-lived OIDC credentials. Direct SQL connections and private endpoint tests use an ephemeral runner inside the VPC.

```mermaid
flowchart TD
    Bootstrap["1 · Local administrator · iac/bootstrap"] --> Base["2 · GitHub-hosted · landing-zone and edge"]
    Base --> Nat["3 · GitHub-hosted · Ansible via SSM"]
    Nat --> Runner["4 · GitHub-hosted · CodeBuild project"]
    Runner --> Infra["5 · GitHub-hosted · database and apps"]
    Infra --> Config["6 · Private CodeBuild · VM configuration"]
    Config --> SQL["7 · Private CodeBuild · migrations"]
    SQL --> Deploy["8 · Deploy artifact and publish routes"]
    Deploy --> Test["9 · Private and public smoke tests"]
```

| Job | Runner | Execution details |
|---|---|---|
| Format and validate | GitHub `ubuntu-slim` | Short jobs only. Use `ubuntu-latest` for heavier checks |
| Plan and apply | GitHub `ubuntu-latest` | Separate plan and apply roles. Serialize changes per environment and state key |
| Edge bootstrap and recovery | GitHub `ubuntu-latest` | Use Ansible over `amazon.aws.aws_ssm`. Verify outbound connectivity before starting private jobs |
| VM configuration | Ephemeral AWS CodeBuild | Run Ansible with dynamic inventory and SSM. Skip host configuration for managed databases and Lambda |
| Migrate and test privately | Ephemeral AWS CodeBuild | Grant only required database and API access. Run migrations once per release |
| Build and publish | GitHub `ubuntu-latest` | Publish versioned artifacts to S3 or images to ECR. Promote the same artifact across environments |
| Release | GitHub-hosted or CodeBuild | Use AWS APIs for Lambda, SSM for EC2 and CodeBuild for private validation |

The CodeBuild project persists. Each job receives a fresh runner in a management subnet and uses NAT to reach GitHub. Restrict privileged jobs to trusted workflows and branches. Never execute untrusted pull-request code with private network access or deployment credentials.

**First deployment.** The edge VM must have a working SSM agent, instance profile and public egress before the private runner exists. Create the Ansible transfer bucket during bootstrap or landing-zone deployment. For Lambda, publish an initial package before creating the function. For EC2, register targets only after health checks pass. Run backward-compatible schema migrations before switching application traffic.

## State and secrets

| Resource | Policy |
|---|---|
| Terraform state | Private encrypted S3 bucket, versioning, public access blocked, narrowly scoped IAM and deletion protection |
| State locking | Terraform S3 backend with `use_lockfile = true`. Grant lock-object permissions separately from state deletion |
| Ansible transfers | Separate private encrypted S3 bucket for temporary SSM transfers. Disable versioning here and expire abandoned objects |
| AWS authentication | GitHub OIDC trust restricted to the intended repository and branch. Use distinct deployment and runtime roles |
| Configuration | Parameter Store Standard for ordinary values and SecureString for small secrets |
| Rotation | Secrets Manager for credentials requiring rotation, including optional RDS-managed master credentials |

Create the backend once with a trusted administrator, migrate bootstrap state into S3 and verify it before removing local copies. Derive keys from stable logical unit paths such as `sand/database/oltp/ec2/terraform.tfstate`. Keep generated directory names out of keys. Treat state and saved plans as sensitive. Pass secret references through Terraform and retrieve values at runtime.

## Budget

Illustrative monthly USD for 730 hours in `us-east-1`, Linux ARM64 on demand, light usage, no Spot or introductory credits. Two application hosts and one self-managed database are sizing examples. The two-AZ subnet layout leaves room to expand. Initial compute stays in one AZ.

| Item | Assumption | USD/month |
|---|---|---:|
| NAT and WireGuard | t4g.micro, 8 GB gp3, one public IPv4 | 10.42 |
| API compute | Two t4g.small instances plus 40 GB gp3 total | 27.72 |
| PostgreSQL | One t4g.small plus 30 GB gp3 total | 14.66 |
| API Gateway HTTP API | 100,000 small requests | 0.10 |
| Cloud Map and DNS | Planning allowance | 2.00 |
| GitHub Actions | Within included compute | 0.00 |
| CodeBuild | 500 small x86 minutes with 100 included | 2.00 |
| State, transfer bucket and artifacts | S3 and ECR allowance | 2.00 |
| Secrets | Five Secrets Manager entries | 2.00 |
| Logging and monitoring | CloudWatch allowance | 5.00 |
| Backups | Storage allowance | 4.00 |
| **Estimated monthly spend** | | **69.90** |
| **Remaining under $100** | | **30.10** |

The EC2 database line includes **$12.26 compute**. For managed PostgreSQL, replace that entire line with about **$13.98** for Single-AZ RDS db.t4g.micro (1 GiB) or **$25.66** for db.t4g.small (2 GiB), each with 20 GB gp3 and Standard Database Insights. Reprice Aurora separately using expected active hours, capacity, storage and I/O.

Allow for transfer charges, burst CPU credits, log growth, requests, tax and domain registration. Set actual-spend notifications at $50, $75 and $90 and a forecast alert at $100. Alerts do not cap spending.

## Acceptance checks

- [ ] Confirm the AWS account and region, remote state recovery, locking and restricted GitHub OIDC trust.
- [ ] Reboot the edge host. From a private VM, verify the outbound source is the edge Elastic IP and SSM reconnects.
- [ ] Verify a VPN client can reach an approved service, cannot reach a restricted port and retains its normal internet route.
- [ ] Run a second Ansible deployment and confirm no unexpected changes. Reapply NAT alone and confirm WireGuard remains reachable.
- [ ] Run a private migration and smoke test. Verify the CodeBuild runner terminates and the database has no public endpoint.
- [ ] Verify unauthorized API calls fail, authorized calls succeed and a replaced EC2 target is discovered.
- [ ] Restore PostgreSQL into an isolated target and validate a query. Test edge recovery before depending on the VPN.
- [ ] Compare the first week's actual AWS charges with the budget and remove unused resources.

## Reference documentation

- [AWS NAT instances](https://docs.aws.amazon.com/vpc/latest/userguide/work-with-nat-instances.html) · [Internet gateway address translation](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) · [WireGuard](https://www.wireguard.com/quickstart/)
- [HTTP API private integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html) · [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/)
- [Terragrunt units](https://docs.terragrunt.com/reference/hcl/blocks/unit/) · [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [Ansible SSM connection](https://docs.ansible.com/projects/ansible/latest/collections/amazon/aws/aws_ssm_connection.html)
- [GitHub OIDC on AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [CodeBuild runners](https://docs.aws.amazon.com/codebuild/latest/userguide/action-runner-overview.html)
- [AWS Pricing Calculator](https://calculator.aws/) · [VPC](https://aws.amazon.com/vpc/pricing/) · [RDS PostgreSQL](https://aws.amazon.com/rds/postgresql/pricing/) · [CodeBuild](https://aws.amazon.com/codebuild/pricing/) · [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
