# 📚 Glossário A–Z — AZ-305 Termos Essenciais

**60+ entradas referenciadas dos domínios oficiais. Cada termo linkado a documentação oficial.**

---

## A

**API Gateway:** Serviço que gerencia, protege e monitora APIs. Em Azure: [Azure API Management](https://learn.microsoft.com/azure/api-management/api-management-overview).

**App Service:** Plataforma PaaS para hospedar web apps, mobile backends, RESTful APIs. Gerenciado, auto-scaling. [Docs](https://learn.microsoft.com/azure/app-service/overview).

**Application Gateway:** Load balancer Layer 7 (HTTP/HTTPS) com roteamento baseado em URL. [Docs](https://learn.microsoft.com/azure/application-gateway/overview).

**Availability Set:** Agrupamento lógico de VMs em multiple fault domains. Reduz downtime em manutenção. [Docs](https://learn.microsoft.com/azure/virtual-machines/availability-set-overview).

**Availability Zone (AZ):** Datacenter fisicamente separado dentro de uma região. Multi-AZ = redundância local. [Docs](https://learn.microsoft.com/azure/availability-zones/az-overview).

**Azure Advisor:** Serviço de recomendações: custo, segurança, performance. [Docs](https://learn.microsoft.com/azure/advisor/advisor-overview).

**Azure Backup:** Serviço centralizado de backup para VMs, storage, databases. [Docs](https://learn.microsoft.com/azure/backup/backup-overview).

**Azure CLI:** Ferramenta CLI cross-platform para gerenciar Azure (`az` command). [Docs](https://learn.microsoft.com/cli/azure/).

**Azure Entra ID:** Rebranding de "Azure AD" — serviço identidade nativa cloud. [Docs](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-whatis).

**Azure Key Vault:** Serviço de armazenamento seguro para secrets, certificates, keys. [Docs](https://learn.microsoft.com/azure/key-vault/general/overview).

**Azure Load Balancer:** Load balancer Layer 4 (TCP/UDP). Distribuição tráfego entre VMs. [Docs](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview).

**Azure Monitor:** Plataforma de observabilidade: métricas, logs, alertas. [Docs](https://learn.microsoft.com/azure/azure-monitor/overview).

**Azure Policy:** Serviço de governança: define e enforça regras de conformidade. [Docs](https://learn.microsoft.com/azure/governance/policy/overview).

**Azure Resource Manager (ARM):** Serviço de deploy e gerenciamento de recursos Azure. [Docs](https://learn.microsoft.com/azure/azure-resource-manager/management/overview).

**Azure Storage:** Serviço de armazenamento escalável: blobs, queues, tables, files. [Docs](https://learn.microsoft.com/azure/storage/common/storage-introduction).

**Azure Virtual Network (VNet):** Rede privada isolada em Azure. Base para conectividade de recursos. [Docs](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview).

---

## B

**Backup RPO:** Recovery Point Objective — quanto tempo de dados você pode perder. [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery).

**Blob Storage:** Armazenamento de objetos não-estruturados (imagens, vídeos, logs). [Docs](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-overview).

**Business Continuity and Disaster Recovery (BCDR):** Estratégias para manter negócio operacional após falha. [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery).

---

## C

**Compute:** Recursos de processamento: VMs, App Service, Functions, AKS, Containers. [Docs](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree).

**Cosmos DB:** Banco de dados NoSQL distribuído, escalável, multi-model. [Docs](https://learn.microsoft.com/azure/cosmos-db/introduction).

---

## D

**Data Disk:** Disco adicional anexado a VM (além de OS Disk). [Docs](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview).

**Disaster Recovery:** Capacidade de restaurar após desastre. RTO/RPO objetivos. [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery).

---

## E

**Encryption at Rest:** Dados codificados em disco/storage. [Docs](https://learn.microsoft.com/azure/security/fundamentals/encryption-atrest).

**ExpressRoute:** Conexão dedicada, privada entre on-premises e Azure. [Docs](https://learn.microsoft.com/azure/expressroute/expressroute-introduction).

---

## F

**Failover:** Comutação automática para sistema redundante em caso de falha. [Docs](https://learn.microsoft.com/azure/azure-sql/database/failover-group-overview).

**Fault Domain:** Grupo de hardware compartilhando fonte de energia/network. [Docs](https://learn.microsoft.com/azure/virtual-machines/availability-set-overview).

---

## G

**Geo-Redundant Storage (GRS):** Replicação para região secundária (~15min RPO). [Docs](https://learn.microsoft.com/azure/storage/common/storage-redundancy).

**Governance:** Políticas, conformidade, auditoria de recursos. [Docs](https://learn.microsoft.com/azure/governance/policy/overview).

---

## H

**High Availability (HA):** Capacidade de serviço continuar operando apesar falhas. [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery).

---

## I

**Identity:** Conceito: quem você é (user, service principal, managed identity). [Docs](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-whatis).

**Infrastructure as Code (IaC):** Definir infraestrutura em código (JSON, YAML, etc). [Docs](https://learn.microsoft.com/azure/azure-resource-manager/templates/overview).

---

## K

**Kubernetes:** Orquestrador de containers open-source. Em Azure: AKS. [Docs](https://learn.microsoft.com/azure/aks/intro-kubernetes).

**Key Vault:** Repositório seguro para secrets, certificates, keys. [Docs](https://learn.microsoft.com/azure/key-vault/general/overview).

---

## L

**Load Balancer:** Distribui tráfego entre múltiplas instâncias. [Docs](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview).

**Locally Redundant Storage (LRS):** Replicação em múltiplas fault domains (mesma datacenter). [Docs](https://learn.microsoft.com/azure/storage/common/storage-redundancy).

---

## M

**Managed Disk:** Disco gerenciado pela Azure. Abstração, melhor integração VMs. [Docs](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview).

**Managed Identity:** Identidade automática para Azure resources. Sem senhas no código. [Docs](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/overview).

**Management Group:** Agrupamento acima de subscriptions. [Docs](https://learn.microsoft.com/azure/governance/management-groups/overview).

---

## N

**Network Security Group (NSG):** Firewall em nível subnet/NIC. [Docs](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview).

---

## P

**Platform as a Service (PaaS):** Azure gerencia OS, middleware. [Docs](https://learn.microsoft.com/training/modules/describe-cloud-service-types/).

**Policy (Azure Policy):** Serviço para definir regras de conformidade. [Docs](https://learn.microsoft.com/azure/governance/policy/overview).

---

## R

**RBAC (Role-Based Access Control):** Principal + Role + Scope. [Docs](https://learn.microsoft.com/azure/role-based-access-control/overview).

**Recovery Point Objective (RPO):** Tempo máximo aceitável de perda de dados. [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery).

**Recovery Time Objective (RTO):** Tempo máximo aceitável de downtime. [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery).

**Region:** Área geográfica. Azure tem 60+ regiões. [Docs](https://learn.microsoft.com/azure/availability-zones/az-overview).

**Resource Group:** Container lógico para recursos. [Docs](https://learn.microsoft.com/azure/azure-resource-manager/management/manage-resource-groups-portal).

---

## S

**SQL Database:** Banco relacional PaaS em Azure. [Docs](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview).

**Storage Account:** Recurso container para Blob, Queue, Table, File Storage. [Docs](https://learn.microsoft.com/azure/storage/common/storage-account-overview).

**Subnet:** Divisão lógica de VNet. [Docs](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview).

**Subscription:** Unidade de faturamento em Azure. [Docs](https://learn.microsoft.com/azure/cost-management-billing/manage/create-subscription).

---

## T

**Tenant:** Espaço de identidades isolado em Azure AD (Entra ID). [Docs](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-whatis).

**Traffic Manager:** Serviço de DNS-based routing global. [Docs](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-overview).

---

## V

**Virtual Machine (VM):** Compute IaaS — sistema operacional + apps. [Docs](https://learn.microsoft.com/azure/virtual-machines/overview).

**Virtual Machine Scale Set (VMSS):** Conjunto de VMs idênticas com auto-scaling. [Docs](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview).

**Virtual Network (VNet):** Rede privada em Azure. [Docs](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview).

**VPN Gateway:** Serviço para conectar on-premises a Azure via VPN. [Docs](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways).

---

**Referência:** [Microsoft Learn](https://learn.microsoft.com)
