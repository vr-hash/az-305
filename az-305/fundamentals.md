# 🧮 Fundamentals — Pré-Requisitos Azure (Obrigatório se Diagnóstico < 30%)

**Duração:** ~90 minutos (15–30 min por bloco)  
**Objetivo:** Dominar conceitos absolutos antes de iniciar domínios

---

## 📋 Checklist "Você Sabe?"

Para cada conceito abaixo, responda SIM ou NÃO. Se NÃO, siga o link oficial de aprendizado.

| # | Conceito | Você Sabe? | Tempo | Link Oficial |
|---|----------|-----------|-------|---------------|
| 1 | O que é Git (repositório, commit, branch) | ☐ | 20 min | [Git Basics - Microsoft Learn](https://learn.microsoft.com/training/modules/intro-to-git/) |
| 2 | YAML: syntax arrays, dictionaries | ☐ | 15 min | [YAML in Azure Pipelines](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema) |
| 3 | HTTP status codes (200, 400, 401, 404, 500) | ☐ | 10 min | [REST API Basics](https://learn.microsoft.com/rest/api/azure/) |
| 4 | JSON: objects, arrays, nesting | ☐ | 15 min | [Azure Resource Manager Templates](https://learn.microsoft.com/azure/azure-resource-manager/templates/overview) |
| 5 | Conceito: Subscription, Resource Group, Resource | ☐ | 20 min | [Azure Fundamentals Path](https://learn.microsoft.com/training/paths/azure-fundamentals/) |
| 6 | Conceito: Region, Availability Zone (AZ) | ☐ | 15 min | [Azure Regions & AZs](https://learn.microsoft.com/azure/availability-zones/az-overview) |
| 7 | Conceito: VNet, Subnet, IP addressing (CIDR) | ☐ | 25 min | [Virtual Network Overview](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview) |
| 8 | Conceito: Identity (Tenant, User, Service Principal) | ☐ | 20 min | [Azure AD Fundamentals](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-whatis) |
| 9 | Conceito: Role-Based Access Control (RBAC) | ☐ | 15 min | [RBAC Overview](https://learn.microsoft.com/azure/role-based-access-control/overview) |
| 10 | Azure CLI basics (`az resource list`, `az login`) | ☐ | 15 min | [Azure CLI Quickstart](https://learn.microsoft.com/cli/azure/get-started-with-azure-cli) |
| 11 | PowerShell basics (scripts, variables, cmdlets) | ☐ | 15 min | [PowerShell for Azure](https://learn.microsoft.com/powershell/azure/new-azureps-module-az) |
| 12 | Conceito: IaaS, PaaS, SaaS (diferenças) | ☐ | 10 min | [Cloud Service Models](https://learn.microsoft.com/training/modules/describe-cloud-service-types/) |
| 13 | Ferramentas: Portal Azure, CLI, PowerShell (quando usar) | ☐ | 15 min | [Azure Tools Overview](https://learn.microsoft.com/azure/developer/azure-developer-tools-overview) |
| 14 | Conceito: Tags, Naming conventions em Azure | ☐ | 10 min | [Azure Naming Conventions](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/naming-and-tagging) |
| 15 | Conceito: SKU, Pricing tiers (o que diferencia) | ☐ | 10 min | [Azure Pricing Overview](https://azure.microsoft.com/pricing/) |

---

## 📚 Trilhas Oficiais Recomendadas (em Ordem)

### **Trilha 1: Azure Fundamentals (Path, ~2h)**
[Azure Fundamentals Learning Path](https://learn.microsoft.com/training/paths/azure-fundamentals/)

- Descrever cloud computing
- Descrever arquitetura Azure
- Descrever serviços Azure
- Descrever gerenciamento e governança

### **Trilha 2: Azure Administrator Associate (Path, ~6h)**
[Az-104 Learning Path](https://learn.microsoft.com/training/paths/az-104-administrator/)

- Gerenciar identidades e acesso
- Implementar e gerenciar storage
- Computar
- Virtualização

### **Trilha 3: Git Essentials (Module, ~30 min)**
[Introduction to Git](https://learn.microsoft.com/training/modules/intro-to-git/)

### **Trilha 4: YAML & Scripting (Modules, ~1h)**
[Azure DevOps YAML Pipelines](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema)  
[Azure PowerShell](https://learn.microsoft.com/powershell/azure/overview)

---

## 🎯 Sessão Rápida: Conceitos Críticos (Read Once, Never Forget)

### **1. Tenant vs Subscription vs Resource Group**

```
Microsoft Entra (Azure AD) Tenant
  └─ "Espaço de identidades" de uma organização
     └─ Subscription 1 (recursos + faturamento)
        ├─ Resource Group "Production"
        │  ├─ VM web-01
        │  ├─ SQL Database db-main
        │  └─ Storage Account logs
        └─ Resource Group "Dev"
           ├─ VM web-test
           └─ Storage Account backups
```

**Lembre:** Tenant = identidades; Subscription = faturamento; RG = organização. 1 Tenant pode ter N Subscriptions.

[Docs: Tenant & Subscription](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-get-started)

---

### **2. Region vs Availability Zone**

```
Region: East US
  ├─ Availability Zone 1 (física datacenter A)
  ├─ Availability Zone 2 (física datacenter B)
  └─ Availability Zone 3 (física datacenter C)

VM redundância:
  - Single AZ = falha = downtime
  - Multi-AZ (3 réplicas, AZ 1, 2, 3) = 1 falha = online
  - Multi-Region (East US + West US) = región falha = online
```

**Lembre:** AZ = redundância local, Region = redundância geográfica. Multi-AZ melhor que nada; Multi-Region melhor para DR.

[Docs: Availability Zones](https://learn.microsoft.com/azure/availability-zones/az-overview)

---

### **3. VNet, Subnet, CIDR**

```
VNet: 10.0.0.0/16 (65536 IPs: 10.0.0.0 até 10.0.255.255)
  ├─ Subnet "Web": 10.0.1.0/24 (256 IPs: 10.0.1.0–10.0.1.255)
  │  └─ VMs: 10.0.1.4, 10.0.1.5, ... (primeiros 4, últimos 1 reservados)
  └─ Subnet "DB": 10.0.2.0/24 (256 IPs: 10.0.2.0–10.0.2.255)
     └─ SQL DB: 10.0.2.4
```

**CIDR (Classless Inter-Domain Routing):**
- `/16` = 65536 hosts (16 bits livres)
- `/24` = 256 hosts (8 bits livres)
- `/32` = 1 host (0 bits livres, host específico)

**Lembre:** VNet = rede privada isolada; subnets = divisões lógicas; CIDR = notação de range IP.

[Docs: VNet Planning](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)

---

### **4. RBAC — Quem Acessa O Quê**

```
RBAC Assignment:
  ├─ Security Principal (quem?): User alice@contoso.com
  ├─ Role (o quê?): "Storage Blob Data Reader"
  └─ Scope (onde?): Storage Account "logs"

Resultado: Alice pode LER blobs em "logs", nada mais.
```

**Tipos de Roles:**
- **Viewer** (leitura)
- **Contributor** (read + create + modify)
- **Owner** (full + delegates)
- **Custom** (ações específicas)

**Lembre:** RBAC = princípio do menor privilégio. Assign específico (não "Owner" para tudo).

[Docs: RBAC Overview](https://learn.microsoft.com/azure/role-based-access-control/overview)

---

### **5. IaaS, PaaS, SaaS**

| Modelo | Você Gerencia | Azure Gerencia | Exemplo |
|--------|---------------|----------------|----------|
| **IaaS** | App, Data, Runtime, OS | Network, Storage, Compute | Azure VM |
| **PaaS** | App, Data | Runtime, OS, Middleware, Network | App Service |
| **SaaS** | Usuários | Tudo | Microsoft 365, Dynamics |

**Lembre:** Mais você controla = mais você gerencia (esforço); mais Azure gerencia = menos overhead.

[Docs: Cloud Service Models](https://learn.microsoft.com/training/modules/describe-cloud-service-types/)

---

### **6. Azure CLI vs PowerShell vs Portal**

| Ferramenta | Caso de Uso | Exemplo |
|-----------|------------|----------|
| **Portal** | Exploração, troubleshooting visual | Clicar para criar VM |
| **Azure CLI** (Bash/Python-friendly) | Scripts cross-platform, automation | `az vm create ...` |
| **PowerShell** | Scripts Windows, integração .NET | `New-AzVM ...` |
| **ARM Templates** | Infraestrutura como código, repetibilidade | JSON declarativo |

**Lembre:** CLI = lean, PowerShell = rico; ARM Templates = IaC; Portal = human-friendly.

[Docs: Azure Tools](https://learn.microsoft.com/azure/developer/azure-developer-tools-overview)

---

## 🧪 Exercícios Rápidos (Hande-On Mini)

### **Exercício 1: Criar VNet com 2 Subnets (Portal, 10 min)**

1. [Portal Azure](https://portal.azure.com) → "Create a resource" → "Virtual Network"
2. Criar VNet: `vnet-lab` (10.0.0.0/16)
3. Subnets: `subnet-web` (10.0.1.0/24) e `subnet-db` (10.0.2.0/24)
4. Criar
5. ✅ Você viu: VNet, Subnets, CIDR em ação

[Guided: Create VNet](https://learn.microsoft.com/azure/virtual-network/quick-create-portal)

---

### **Exercício 2: Listar Recursos via CLI (5 min)**

```bash
# Login
az login

# Listar subscriptions
az account list

# Listar VMs na subscription atual
az vm list --output table

# Listar VNet específica
az network vnet show --resource-group my-rg --name vnet-lab
```

[Docs: Azure CLI](https://learn.microsoft.com/cli/azure/get-started-with-azure-cli)

---

### **Exercício 3: Atribuir RBAC (Portal, 10 min)**

1. Portal → "Storage Account" (existente ou crie)
2. "Access Control (IAM)" → "+ Add role assignment"
3. Role: "Storage Blob Data Reader"
4. Assign to: Seu usuário (ou grupo)
5. Salvar
6. ✅ Você viu: RBAC em ação

[Guided: RBAC Assignment](https://learn.microsoft.com/azure/role-based-access-control/role-assignments-portal)

---

## 🎓 Depois de Completar

✅ Checklist Fundamentals Completo:

- [ ] Completei Azure Fundamentals Learning Path
- [ ] Entendo Tenant vs Subscription vs RG
- [ ] Diferencio Region vs Availability Zone
- [ ] Posso calcular CIDR (e.g., 10.0.0.0/24 = 256 hosts)
- [ ] Entendo RBAC (Principal, Role, Scope)
- [ ] Consigo usar Azure CLI (`az login`, `az vm list`)
- [ ] Diferenço IaaS, PaaS, SaaS em cenário
- [ ] Completei 3 exercícios rápidos acima

**Próximo:** Voltar para [`study-plan.md`](study-plan.md) e iniciar Domain 1

---

**Fontes Oficiais Exclusivamente Utilizadas:**
- [Microsoft Learn](https://learn.microsoft.com)
- [Azure Docs](https://learn.microsoft.com/azure/)
- [Azure CLI Reference](https://learn.microsoft.com/cli/azure/)
