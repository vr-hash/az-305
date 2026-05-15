# 04 — Design Infrastructure Solutions (30–35%)

**Duração Recomendada:** 10–12 horas  
**Peso:** 30–35% do exame (~15–18 questões de 50)

---

## 🎯 Objetivos de Aprendizado

1. ✅ Projetar compute (VMs, App Service, containers)
2. ✅ Escolher storage (managed disks, tipos, caching)
3. ✅ Otimizar performance e custo
4. ✅ Integrar on-premises com Azure (hybrid)
5. ✅ Implementar scaling automático
6. ✅ Gerenciar identidades para recursos

---

## 📚 Conceitos-Chave

### 1. Compute Options — VMs, App Service, Functions, AKS

**Azure Virtual Machines (IaaS):**
- Total controle (SO, software, patches)
- Escalabilidade vertical (maior vCore) ou horizontal (VMSS)
- Imagens: Windows, Linux, SQL, etc
- Exemplo: "Preciso instalar software antigo" → VM

**App Service (PaaS):**
- Aplicações web gerenciadas (ASP.NET, Node, Python, Java)
- Auto-scaling built-in
- Staging slots, CI/CD integrado
- Exemplo: "App .NET moderna, pouco overhead" → App Service

**Azure Functions (Serverless):**
- Código sob demanda (Python, C#, Node, Java)
- Pay per execution
- Ideal para event-driven, batch jobs
- Exemplo: "Processar 1000 arquivos/mês de forma assíncrona" → Functions

**AKS (Containers):**
- Kubernetes gerenciado
- Orquestração de containers
- Auto-scaling via HPA (Horizontal Pod Autoscaler)
- Exemplo: "Microserviços em containers" → AKS

**Comparação:**

| Aspecto | VM | App Service | Functions | AKS |
|--------|----|----|-----------|-----|
| Controle | Total | Médio | Baixo | Alto |
| Escalabilidade | Manual/VMSS | Auto | Automática | Auto |
| Custo | Previsível | Previsível | Por uso | Previsível |
| DevOps Esforço | Alto | Médio | Baixo | Médio–Alto |

**Link:** [Compute Services Overview](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree)

---

### 2. Storage para VMs — Managed Disks

**Managed Disk Types:**

| Tipo | Performance | Use Case |
|------|-------------|----------|
| **Standard HDD** | Baixa (5–60 IOPS) | Dev/Test, logs |
| **Standard SSD** | Média (500–6000 IOPS) | Web, databases pequenas |
| **Premium SSD** | Alta (5000–20000 IOPS) | Production DBs, SAP |
| **Ultra Disk** | Muito alta (300000+ IOPS) | Latência crítica |

**Caching em Discos:**
- **Read Cache:** Melhora reads (SQL Server típico: 80% reads)
- **Write Cache:** Melhora writes (mas risco de data loss se falha)

**Sizing:**
```
VM D2s_v3 (2 vCPU, 8 GB RAM)
  OS Disk: 30 GB Premium SSD
  Data Disk 1: 1 TB Premium SSD (read cache)
  Data Disk 2: 2 TB Standard SSD (write cache)
```

**Link:** [Managed Disks Overview](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)

---

### 3. Virtual Machine Scale Sets (VMSS) — Escalabilidade Horizontal

**O que é?** Conjunto de VMs idênticas com auto-scaling baseado em métricas.

**Exemplo:**
```
VMSS "WebServers"
  ├─ Configuração: VM D2s_v3, 4 GB RAM, Ubuntu 20.04
  ├─ Min instances: 2
  ├─ Max instances: 10
  └─ Scale rule: Se CPU > 70% → adiciona 1 VM

Resultado:
  - Tráfego baixo (noite): 2 VMs
  - Tráfego alto (dia): até 10 VMs
  - Custo adapta-se à demanda
```

**Orquestração:**
- **Uniform:** Todas VMs idênticas (típico)
- **Flexible:** Diferentes tamanhos/configs (avançado)

**Link:** [VMSS Overview](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)

---

### 4. Storage Accounts — Para dados não-estruturados

Coberto em **Domain 2**, mas review:
- Replicação (LRS, ZRS, GRS, GZRS)
- Tiers (Hot, Cool, Archive)
- Encryption + Networking

**Link:** [Storage Account Overview](https://learn.microsoft.com/azure/storage/common/storage-account-overview)

---

### 5. Hybrid Azure — Conectar On-Premises

**Cenários:**
- Empresa com data center local quer migrar gradualmente
- Precisa de burst capacity (nuvem vs local)
- Compliance: dados sensíveis ficam on-prem, outros na nuvem

**3 Opções de Conectividade:**

| Opção | Latência | Bandwidth | Segurança | Custo |
|-------|----------|-----------|-----------|--------|
| **VPN Site-to-Site** | Médio (50–100ms) | 1–10 Gbps | Encriptado | Baixo |
| **ExpressRoute** | Baixo (< 10ms) | 50–100 Gbps | Dedicado | Alto |
| **Point-to-Site VPN** | Médio | Baixo (usuário) | Encriptado | Baixo |

**Arquitetura Típica:**
```
On-Premises Data Center
  ↓ (VPN ou ExpressRoute)
Azure VPN Gateway / ExpressRoute Circuit
  ↓
Azure VNet (10.0.0.0/16)
  ├─ Subnet Web (10.0.1.0/24) → VMs públicas
  └─ Subnet DB (10.0.2.0/24) → VMs privadas, SQL DB
```

**Link VPN:** [VPN Gateway](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)  
**Link ExpressRoute:** [ExpressRoute](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)

---

### 6. Escalabilidade Automática (Auto-Scale)

**Baseado em Métricas:**
```
Trigger: CPU > 75% por 5 min
Action: Adiciona 2 instâncias
Reverse: CPU < 25% por 10 min → Remove 1 instância
```

**Baseado em Schedule:**
```
Seg–Sex 08:00–18:00: Min 5 instâncias (horário comercial)
Seg–Sex 18:00–08:00: Min 2 instâncias (noite, economia)
Fim de semana: Min 1 instância (baixa demanda)
```

**Services com Auto-Scale:**
- VMSS (via VM scaleset rules)
- App Service (via App Service Plan autoscale)
- Azure Monitor (custom metrics)

**Link:** [Auto-Scale Overview](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview)

---

### 7. Managed Identity & Service Principal

**Sistema de autenticação para VMs/apps:**

- **System-Assigned:** Uma por recurso, deletada com recurso
- **User-Assigned:** Reutilizável, persiste

**Exemplo: VM acessa Key Vault**
```
1. VM criada com System-Assigned Identity
2. Code: new ManagedIdentityCredential() → auto-autentica
3. RBAC: "Key Vault Secrets User" role atribuída à Identity
4. Resultado: Sem password no código!
```

**Link:** [Managed Identities](https://learn.microsoft.com/azure/active-directory/managed-identities-azure-resources/overview)

---

## 📋 Checklist de Conceitos

- [ ] Consigo comparar VM vs App Service vs Functions em cenário
- [ ] Entendo managed disks: tipos, caching, IOPS
- [ ] Sou capaz de desenhar VMSS com regras de auto-scale
- [ ] Diferencio VPN vs ExpressRoute (latência, custo, segurança)
- [ ] Entendo diferença entre Site-to-Site, Point-to-Site VPN
- [ ] Conheço escalabilidade horizontal vs vertical
- [ ] Sou capaz de calcular RTO com VMSS + load balancer
- [ ] Entendo Azure API Management (para APIs)
- [ ] Sei diferenciar managed identity system vs user-assigned
- [ ] Conheço imagens customizadas (Shared Image Gallery)

---

## 🔗 Recursos Oficiais

| Tópico | Link |
|--------|------|
| Compute Decision Tree | [Link](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree) |
| VMs | [Link](https://learn.microsoft.com/azure/virtual-machines/overview) |
| App Service | [Link](https://learn.microsoft.com/azure/app-service/overview) |
| Functions | [Link](https://learn.microsoft.com/azure/azure-functions/functions-overview) |
| AKS | [Link](https://learn.microsoft.com/azure/aks/intro-kubernetes) |
| Managed Disks | [Link](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview) |
| VMSS | [Link](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview) |
| VPN Gateway | [Link](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways) |
| ExpressRoute | [Link](https://learn.microsoft.com/azure/expressroute/expressroute-introduction) |

---

**Próximo:** [`labs/04-infrastructure/README-guided.md`](../labs/04-infrastructure/README-guided.md)

**Flashcards:** Tags `#domain-4-infrastructure` em [`flashcards.md`](../flashcards.md)
