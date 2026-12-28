# Deploying the 2048 Game on Amazon EKS

## Objective
Create an Amazon EKS cluster with a managed node group, run a containerised web game as a Kubernetes Pod, and reach it from the internet through a LoadBalancer Service.

## Use case (example scenario)
A small team wants to try Kubernetes on AWS before moving a real web application to it. They use the 2048 game as a simple test workload to practise cluster setup, deployment, public access and cleanup. This is a learning lab, not a client or production project.

## Architecture
```mermaid
flowchart LR
    User([User browser]) -->|HTTP 80| LB[Classic Load Balancer]
    subgraph VPC[Default VPC]
        LB --> SVC
        subgraph EKS[EKS worker nodes: 2 x t3.medium]
            SVC[Service: mygame-svc] --> POD[Pod: 2048-pod]
        end
    end
    CS[AWS CloudShell] -->|kubectl| CP[EKS control plane]
    CP --> EKS
    CP --> CW[CloudWatch Logs]
    IAM[IAM cluster and node roles] -.-> CP
    IAM -.-> EKS
```

## Final result
![2048 game served through the load balancer](screenshots/83-game-running.png)

## AWS services used
Amazon EKS, Amazon EC2, Elastic Load Balancing, AWS IAM, Amazon VPC, AWS CloudShell, Amazon CloudWatch Logs

## Prerequisites
- An AWS account and permission to create EKS, EC2 and IAM resources
- Basic knowledge of containers and Kubernetes
- A budget: the EKS control plane, nodes and load balancer are billed while they run

## Step-by-step guide

<details>
<summary><b>Stage 1. IAM roles</b></summary>

**AWS console home before starting**

![AWS console home before starting](screenshots/01-console-home.png)

**Open IAM from console search**

![Open IAM from console search](screenshots/02-search-iam.png)

**IAM Roles page, Create role**

![IAM Roles page, Create role](screenshots/03-iam-roles-create.png)

**Trusted entity type: AWS service**

![Trusted entity type: AWS service](screenshots/04-cluster-role-trusted-entity.png)

**Use case: EKS - Cluster**

![Use case: EKS - Cluster](screenshots/05-cluster-role-use-case.png)

**AmazonEKSClusterPolicy attached**

![AmazonEKSClusterPolicy attached](screenshots/06-cluster-role-policy.png)

**Name the role and review its trust policy**

![Name the role and review its trust policy](screenshots/07-cluster-role-name.png)

**Confirm the policy and create the role**

![Confirm the policy and create the role](screenshots/08-cluster-role-create.png)

**Cluster role created**

![Cluster role created](screenshots/09-cluster-role-created.png)

**Start the node role**

![Start the node role](screenshots/10-node-role-create.png)

**Trusted entity type: AWS service**

![Trusted entity type: AWS service](screenshots/11-node-role-trusted-entity.png)

**Use case: EC2**

![Use case: EC2](screenshots/12-node-role-use-case.png)

**Select AmazonEKSWorkerNodePolicy**

![Select AmazonEKSWorkerNodePolicy](screenshots/13-node-role-worker-policy.png)

**Select ECR FullAccess (broader than needed)**

![Select ECR FullAccess (broader than needed)](screenshots/14-node-role-ecr-full-policy.png)

**Search for AmazonEKS_CNI_Policy**

![Search for AmazonEKS_CNI_Policy](screenshots/15-node-role-cni-policy.png)

**Search for ECR ReadOnly (not in the final role summary)**

![Search for ECR ReadOnly (not in the final role summary)](screenshots/16-node-role-ecr-readonly-policy.png)

**Name the node role and review trust policy**

![Name the node role and review trust policy](screenshots/17-node-role-name.png)

**Final policies: ECR FullAccess, CNI, WorkerNode**

![Final policies: ECR FullAccess, CNI, WorkerNode](screenshots/18-node-role-review.png)

**Node role created**

![Node role created](screenshots/19-node-role-created.png)

</details>

<details>
<summary><b>Stage 2. EKS cluster</b></summary>

**Open EKS from console search**

![Open EKS from console search](screenshots/20-search-eks.png)

**Clusters page, Create cluster**

![Clusters page, Create cluster](screenshots/21-eks-create-cluster.png)

**Custom configuration with Auto Mode off**

![Custom configuration with Auto Mode off](screenshots/22-cluster-custom-config.png)

**Name, IAM role, version 1.33, standard support**

![Name, IAM role, version 1.33, standard support](screenshots/23-cluster-name-version.png)

**Admin access on, authentication mode EKS API**

![Admin access on, authentication mode EKS API](screenshots/24-cluster-access.png)

**ARC zonal shift disabled**

![ARC zonal shift disabled](screenshots/25-cluster-zonal-shift.png)

**Default VPC, subnets, IPv4**

![Default VPC, subnets, IPv4](screenshots/26-cluster-networking.png)

**Endpoint access: public and private**

![Endpoint access: public and private](screenshots/27-cluster-endpoint.png)

**All five control plane log types on**

![All five control plane log types on](screenshots/28-cluster-logging.png)

**Select add-ons**

![Select add-ons](screenshots/29-cluster-addons.png)

**Rest of add-on list**

![Rest of add-on list](screenshots/30-cluster-addons-next.png)

**VPC CNI add-on version**

![VPC CNI add-on version](screenshots/31-addon-settings-cni.png)

**Pod Identity Agent version**

![Pod Identity Agent version](screenshots/32-addon-settings-pod-identity.png)

**Review cluster settings**

![Review cluster settings](screenshots/33-cluster-review.png)

**Review add-on versions and create**

![Review add-on versions and create](screenshots/34-cluster-addons-review.png)

**Cluster status: Creating**

![Cluster status: Creating](screenshots/35-cluster-creating.png)

**Cluster status: Active**

![Cluster status: Active](screenshots/36-cluster-active.png)

</details>

<details>
<summary><b>Stage 3. Node group</b></summary>

**Open the cluster**

![Open the cluster](screenshots/37-open-cluster.png)

**Compute tab, Add node group**

![Compute tab, Add node group](screenshots/38-add-node-group.png)

**Node group name and IAM role**

![Node group name and IAM role](screenshots/39-node-group-name-role.png)

**Keep default labels, taints and tags**

![Keep default labels, taints and tags](screenshots/40-node-group-labels-next.png)

**AL2023, On-Demand, t3.medium, 30 GiB**

![AL2023, On-Demand, t3.medium, 30 GiB](screenshots/41-node-group-compute.png)

**Desired 2, minimum 2, maximum 4**

![Desired 2, minimum 2, maximum 4](screenshots/42-node-group-scaling.png)

**Max unavailable 1, node auto repair on**

![Max unavailable 1, node auto repair on](screenshots/43-node-group-update-repair.png)

**Select subnets**

![Select subnets](screenshots/44-node-group-subnets.png)

**Review name and role**

![Review name and role](screenshots/45-node-group-review.png)

**Review subnets and create**

![Review subnets and create](screenshots/46-node-group-review-network.png)

**Node group status: Creating**

![Node group status: Creating](screenshots/47-node-group-creating.png)

**Node group status: Active**

![Node group status: Active](screenshots/48-node-group-active.png)

</details>

<details>
<summary><b>Stage 4. Connect from CloudShell</b></summary>

**Open CloudShell**

![Open CloudShell](screenshots/49-search-cloudshell.png)

**Check which identity is in use (root here)**

![Check which identity is in use (root here)](screenshots/50-caller-identity.png)

**Point kubectl at the cluster**

![Point kubectl at the cluster](screenshots/51-update-kubeconfig.png)

**Two nodes are Ready**

![Two nodes are Ready](screenshots/52-get-nodes.png)

**Update CloudShell packages**

![Update CloudShell packages](screenshots/53-yum-update.png)

**Update finished**

![Update finished](screenshots/54-yum-update-complete.png)

**nano is already installed**

![nano is already installed](screenshots/55-install-nano.png)

</details>

<details>
<summary><b>Stage 5. Deploy the pod</b></summary>

**Open the pod manifest**

![Open the pod manifest](screenshots/56-open-pod-manifest.png)

**Paste the Pod definition**

![Paste the Pod definition](screenshots/57-pod-manifest-editor.png)

**Back at the prompt after saving**

![Back at the prompt after saving](screenshots/58-pod-manifest-saved.png)

**Check the saved manifest**

![Check the saved manifest](screenshots/59-pod-manifest-check.png)

**Create the pod**

![Create the pod](screenshots/60-apply-pod.png)

**Pod is Running, with its node and IP**

![Pod is Running, with its node and IP](screenshots/61-get-pods-wide.png)

**Pod details**

![Pod details](screenshots/62-describe-pod.png)

**Pod events: scheduled, pulled, started**

![Pod events: scheduled, pulled, started](screenshots/63-describe-pod-events.png)

</details>

<details>
<summary><b>Stage 6. Expose with a LoadBalancer Service</b></summary>

**Open the Service manifest**

![Open the Service manifest](screenshots/64-open-service-manifest.png)

**Paste the Service definition**

![Paste the Service definition](screenshots/65-service-manifest-editor.png)

**Save the file in nano**

![Save the file in nano](screenshots/66-save-service-manifest.png)

**Create the Service**

![Create the Service](screenshots/67-apply-service.png)

**Service has an external load balancer address**

![Service has an external load balancer address](screenshots/68-get-services.png)

**Check the saved manifest**

![Check the saved manifest](screenshots/69-service-manifest-check.png)

**Endpoints, ports and load balancer events**

![Endpoints, ports and load balancer events](screenshots/70-describe-service.png)

</details>

<details>
<summary><b>Stage 7. Verify</b></summary>

**Apply the pod manifest again**

![Apply the pod manifest again](screenshots/71-reapply-pod.png)

**Pod status and placement**

![Pod status and placement](screenshots/72-verify-pods-wide.png)

**Pod is Running**

![Pod is Running](screenshots/73-verify-get-pods.png)

**Pod details again**

![Pod details again](screenshots/74-verify-describe-pod.png)

**List Services**

![List Services](screenshots/75-verify-services.png)

**curl returns the game HTML**

![curl returns the game HTML](screenshots/76-curl-load-balancer.png)

**End of the HTML response**

![End of the HTML response](screenshots/77-curl-response-end.png)

**One load balancer, type: classic**

![One load balancer, type: classic](screenshots/78-load-balancer-console.png)

**List namespaces**

![List namespaces](screenshots/79-get-namespaces.png)

**external-dns add-on ReplicaSet**

![external-dns add-on ReplicaSet](screenshots/80-external-dns-replicaset.png)

**Game Service and its address**

![Game Service and its address](screenshots/81-get-game-service.png)

**Open the load balancer address**

![Open the load balancer address](screenshots/82-browser-address.png)

**Final result: game open in the browser**

![Final result: game open in the browser](screenshots/83-game-running.png)

**Game played through to Game over**

![Game played through to Game over](screenshots/84-game-played.png)

**Last 100 log lines from the pod**

![Last 100 log lines from the pod](screenshots/85-pod-logs.png)

</details>

<details>
<summary><b>Stage 8. Cleanup</b></summary>

**Delete the pod**

![Delete the pod](screenshots/86-delete-pod.png)

**Delete the Service, which removes its load balancer**

![Delete the Service, which removes its load balancer](screenshots/87-delete-service.png)

**Terminate node instances (not needed, see Cleanup)**

![Terminate node instances (not needed, see Cleanup)](screenshots/88-terminate-instances.png)

**Confirm termination**

![Confirm termination](screenshots/89-confirm-terminate.png)

**Delete the node group**

![Delete the node group](screenshots/90-delete-node-group.png)

**Type the node group name to confirm**

![Type the node group name to confirm](screenshots/91-confirm-delete-node-group.png)

**Delete the cluster**

![Delete the cluster](screenshots/92-delete-cluster.png)

**Type the cluster name to confirm**

![Type the cluster name to confirm](screenshots/93-confirm-delete-cluster.png)

</details>

## Commands
```bash
aws sts get-caller-identity
aws eks update-kubeconfig --region us-east-1 --name <cluster-name>
kubectl get nodes

kubectl apply -f manifests/2048-pod.yaml
kubectl apply -f manifests/2048-svc.yaml

kubectl get pods -o wide
kubectl describe pod 2048-pod
kubectl get svc
kubectl describe svc mygame-svc
kubectl logs --tail=100 2048-pod
curl http://<load-balancer-dns>
```

## Security choices
- Separate IAM roles for the control plane and the worker nodes
- Cluster authentication through EKS access entries (EKS API mode)
- All control plane log types enabled

**What I would change for production**
- Use an IAM role or IAM Identity Center user instead of the root user
- Give nodes ECR read-only access instead of full access
- Use a custom VPC with nodes in private subnets
- Restrict or disable the public API endpoint
- Serve the application over HTTPS
- Use a trusted, version-pinned image, for example from Amazon ECR

## Cleanup
1. `kubectl delete -f manifests/2048-svc.yaml` (removes the load balancer)
2. `kubectl delete -f manifests/2048-pod.yaml`
3. Delete the node group. This terminates its instances, so manual termination is not needed.
4. Delete the cluster.
5. Delete the two IAM roles and the cluster's CloudWatch log group if no longer needed.

## Key learnings
- A managed node group supplies the compute; EKS runs the control plane.
- A Service finds Pods by label, so the selector must match the Pod label.
- A plain LoadBalancer Service created a Classic Load Balancer here, not an Application Load Balancer.
- A standalone Pod is not recreated if deleted. A Deployment would handle that.
- Node group size limits alone do not scale on demand; that needs a node autoscaler.
