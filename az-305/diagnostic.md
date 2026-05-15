# 🔍 Diagnóstico Inicial — AZ-305 (Dia 0)

**Tempo:** ~60 minutos  
**Questões:** 25 (5 pré-requisitos + 5×4 por domínio)  
**Objetivo:** Calibrar seu plano de estudo conforme nível real

---

## 📋 Instruções

1. **Responda todas 25 questões** — sem consultar docs
2. **Auto-corrija:** Use tabela de respostas abaixo
3. **Calcule score por domínio:** Preencha `score_per_domain.txt`
4. **Adaptações ao plano:**
   - Score **0–40%** em domínio → +50% tempo, modo aprofundado
   - Score **41–70%** em domínio → tempo padrão
   - Score **71–100%** em domínio → -30% tempo, ênfase em pegadinhas
5. **Se score geral < 40% em Pré-Requisitos:** Executar [`fundamentals.md`](fundamentals.md) antes de domínios

---

## ❓ Questões

### **BLOCO 0 — Pré-Requisitos Azure (5 questões)**

**Q1:** Qual é o escopo máximo de um RBAC role assignment em Azure?
- A) Subscription
- B) Management Group
- C) Resource Group
- D) Ambos B e A, dependendo do escopo

**Resposta:** D | **Por quê?** RBAC pode ser atribuído em qualquer nível: Management Group (múltiplas subscriptions), Subscription, Resource Group ou Resource individual. [Docs](https://learn.microsoft.com/azure/role-based-access-control/scope-overview)

---

**Q2:** Em Azure, qual é a diferença principal entre Storage Account e Managed Disk?
- A) Managed Disk é apenas para VMs, Storage Account para qualquer aplicação
- B) Storage Account é mais caro
- C) Ambos são equivalentes, apenas naming
- D) Managed Disk requer replicação manual

**Resposta:** A | **Por quê?** Managed Disks são blocos de armazenamento gerenciados (abstraídos) ligados a VMs. Storage Accounts são para blobs, queues, tables, files. [Docs](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)

---

**Q3:** O que faz um Azure Resource Group?
- A) Controla acesso de usuários
- B) Agrupa recursos para gerenciamento, faturamento e permissões
- C) Fornece backup automático
- D) Escalabilidade automática

**Resposta:** B | **Por quê?** RG é um container lógico para organizar, faturar e gerenciar acesso. [Docs](https://learn.microsoft.com/azure/azure-resource-manager/management/overview)

---

**Q4:** Em YAML (usado em Azure Pipelines), qual sintaxe é válida para um array?
- A) `items: [apple, banana, orange]`
- B) `items:\n  - apple\n  - banana\n  - orange`
- C) Ambas A e B são válidas
- D) Nenhuma das anteriores

**Resposta:** C | **Por quê?** YAML suporta arrays em flow (colchetes) e block (hífen) style. [Docs](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema)

---

**Q5:** Qual é o HTTP status code para "recurso não encontrado"?
- A) 400 Bad Request
- B) 401 Unauthorized
- C) 404 Not Found
- D) 500 Internal Server Error

**Resposta:** C | **Por quê?** 404 = recurso inexistente. 400 = solicitação malformada, 401 = não autenticado, 500 = erro servidor. [Docs](https://learn.microsoft.com/rest/api/azure/)


---

### **DOMAIN 1 — Identity, Governance, Monitoring (5 questões)**

**Q6:** Uma empresa precisa dar acesso a um grupo de usuários a um storage account específico. Qual ferramenta Azure usar?
- A) Network Security Groups (NSGs)
- B) Role-Based Access Control (RBAC)
- C) Azure Policy
- D) Key Vault

**Resposta:** B | **Por quê?** RBAC controla "quem acessa o quê". NSGs controlam tráfego rede, Policy governa conformidade, Key Vault protege segredos. [Docs](https://learn.microsoft.com/azure/role-based-access-control/overview)

---

**Q7:** Qual é a diferença entre Azure AD (Entra ID) **Tenant** e **Subscription**?
- A) São a mesma coisa
- B) Tenant é identidades, Subscription é recursos + faturamento
- C) Tenant é antigo, Subscription é novo
- D) Nenhuma diferença significativa

**Resposta:** B | **Por quê?** Tenant (Azure Entra) gerencia usuários/grupos/apps. Subscription (Azure Resource Manager) organiza e fatura recursos. [Docs](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-whatis)

---

**Q8:** Você precisa auditar todas as mudanças em recursos Azure de uma empresa. Qual serviço usar?
- A) Azure Monitor
- B) Azure Activity Log (Azure Audit Log)
- C) Application Insights
- D) Log Analytics

**Resposta:** B | **Por quê?** Activity Log registra todas as operações de gerenciamento (create, update, delete). Monitor/App Insights = app performance; Log Analytics = análise. [Docs](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log)

---

**Q9:** Uma organização exige que todos os storage accounts tenham encryption habilitada. Como enforçar isso?
- A) Usar RBAC para proibir usuários
- B) Criar uma política com Azure Policy
- C) Pedir para usuários habilitarem manualmente
- D) Usar Azure Advisor

**Resposta:** B | **Por quê?** Azure Policy permite criar regras de conformidade automáticas e mandatórias. [Docs](https://learn.microsoft.com/azure/governance/policy/overview)

---

**Q10:** Qual ferramenta Azure exibe recomendações de custo e segurança?
- A) Azure Advisor
- B) Azure Monitor
- C) Azure Security Center
- D) Azure Blueprints

**Resposta:** A | **Por quê?** Advisor fornece recomendações de custo, segurança, performance e disponibilidade. [Docs](https://learn.microsoft.com/azure/advisor/advisor-overview)


---

### **DOMAIN 2 — Data Storage Solutions (5 questões)**

**Q11:** Qual tipo de banco de dados Azure é melhor para dados altamente estruturados com relações complexas?
- A) Azure Cosmos DB
- B) Azure SQL Database
- C) Azure Data Lake Storage
- D) Azure Table Storage

**Resposta:** B | **Por quê?** SQL Database = relacional, ACID, schema rigidez. Cosmos = NoSQL, escalabilidade. Data Lake = big data, files. Table Storage = key-value. [Docs](https://learn.microsoft.com/azure/sql-database/sql-database-technical-overview)

---

**Q12:** Você precisa armazenar 100 TB de logs históricos raramente acessados. Qual é a tier mais econômica?
- A) Azure Blob Storage Hot
- B) Azure Blob Storage Cool
- C) Azure Blob Storage Archive
- D) Premium Block Blob

**Resposta:** C | **Por quê?** Archive = custo mínimo, latência de acesso alta (horas). Cool = custo baixo, latência média. Hot = acesso frequente. [Docs](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)

---

**Q13:** Qual configuração de replicação oferece melhor RPO (Recovery Point Objective) em Azure Storage?
- A) LRS (Locally Redundant Storage)
- B) GRS (Geo-Redundant Storage)
- C) RA-GRS (Read-Access GRS)
- D) GZRS (Geo-Zone-Redundant Storage)

**Resposta:** A ou D (A = RPO=0 mesma datacenter; D = RPO=0 múltiplas zonas+regiões) | **Por quê?** LRS = replicação síncrona local (RPO~0). GRS/RA-GRS = async para região secundária (RPO=15min). [Docs](https://learn.microsoft.com/azure/storage/common/storage-redundancy)

---

**Q14:** Um aplicativo precisa acessar dados em SQL Database com latência mínima. Onde colocar a VM (aplicação)?
- A) Qualquer região, desde que tenha internet
- B) Mesma região + subnet que SQL Database
- C) Região oposta para redundância
- D) Não importa, SQL Database é global

**Resposta:** B | **Por quê?** Mesma região (e idealmente subnet via VNet) reduz latência de rede. Regiões opostas = latência alta, custos de egress. [Docs](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)

---

**Q15:** Qual é o máximo de throughput por partição em Azure Cosmos DB?
- A) 1 GB
- B) Sem limite
- C) 10 GB por segundo
- D) Ilimitado com elastic scale

**Resposta:** B (com qualificação: sem limite com escalabilidade automática em RU/s) | **Por quê?** Cosmos DB escala horizontalmente por partições (sharding). Limite teórico: ilimitado em RU/s provisioning. [Docs](https://learn.microsoft.com/azure/cosmos-db/partition-data)


---

### **DOMAIN 3 — Business Continuity (5 questões)**

**Q16:** Qual é a diferença entre RTO (Recovery Time Objective) e RPO (Recovery Point Objective)?
- A) São sinônimos
- B) RTO = tempo para recuperar; RPO = dados até quando estão seguros
- C) RTO = dados, RPO = tempo
- D) RTO é para backup, RPO para disaster recovery

**Resposta:** B | **Por quê?** RTO = quanto tempo leva para voltar online. RPO = quanto tempo de dados perco (ex: RPO=1h = último backup era 1h atrás). [Docs](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery)

---

**Q17:** Uma empresa executa SQL Database com replicação GRS. Qual é o RTO mínimo em failover automático?
- A) 1 minuto
- B) 30 segundos
- C) Instantâneo
- D) 15 minutos ou mais

**Resposta:** A (típico 1–2 minutos com auto-failover) | **Por quê?** GRS sem failover automático pode levar horas. SQL Database com auto-failover groups = ~60–120s. [Docs](https://learn.microsoft.com/azure/azure-sql/database/high-availability-sla)

---

**Q18:** Qual serviço Azure é melhor para backup centralizado de múltiplos storage accounts?
- A) Azure Backup
- B) Storage Account replication
- C) Manual snapshots
- D) Blob versioning

**Resposta:** A | **Por quê?** Azure Backup gerencia backups centralizados, cross-region, com política de retenção. [Docs](https://learn.microsoft.com/azure/backup/backup-overview)

---

**Q19:** Você precisa de um plano de disaster recovery com RPO < 5 min e RTO < 30 min. Qual opção?
- A) Backup mensal
- B) Geo-Redundant Storage + Transaction Logs frequency
- C) Log shipping ou replicação síncrona
- D) Backup diário + manual restore

**Resposta:** C | **Por quê?** RPO < 5min exige replicação contínua (log shipping, Always On). Backups não atendem RPO tão curto. [Docs](https://learn.microsoft.com/azure/azure-sql/database/business-continuity-high-availability-disaster-recovery-hadr-overview)

---

**Q20:** Uma VM falha em Production. Qual recurso Azure permite failover automático?
- A) Azure Load Balancer
- B) Azure Availability Set ou Availability Zone
- C) Azure Traffic Manager
- D) Nenhum garante failover automático sem preparação

**Resposta:** D (qualificação: B reduz downtime; A/C precisam de app awareness) | **Por quê?** Availability Set distribui VMs, reduz downtime mas não é automático. Traffic Manager = routing, não failover VM. [Docs](https://learn.microsoft.com/azure/virtual-machines/availability)


---

### **DOMAIN 4 — Infrastructure Solutions (5 questões)**

**Q21:** Uma aplicação web precisa escalar de 2 para 10 VMs conforme demanda. Qual usar?
- A) VM Scale Set (VMSS) com auto-scaling
- B) Load Balancer manual
- C) Múltiplas VMs estáticas
- D) API Management

**Resposta:** A | **Por quê?** VMSS com auto-scaling regras adapta-se automaticamente à carga. [Docs](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)

---

**Q22:** Qual é a principal vantagem de Managed Disk vs Storage Account blobs para VMs?
- A) Custo mais baixo
- B) Abstração gerenciada, melhor integração com VMs
- C) Melhor performance
- D) Backup automático

**Resposta:** B | **Por quê?** Managed Disk = Azure gerencia subjacente, melhor integração, sem conta storage para gerenciar. [Docs](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)

---

**Q23:** Uma empresa on-premises quer estender rede para Azure com baixa latência. Qual escolher?
- A) VPN Site-to-Site
- B) ExpressRoute
- C) VPN Point-to-Site
- D) Ambos A e B estão corretos

**Resposta:** B (latência minimizada) ou D (depende de escala e budget) | **Por quê?** ExpressRoute = latência < 10ms, dedicado, caro. VPN = latência média, genérico, barato. [Docs](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)

---

**Q24:** Qual tipo de identidade é melhor para um App Service acessar Key Vault sem senhas?
- A) Connection string em web.config
- B) Managed Identity (System-Assigned)
- C) Service Principal com secrets
- D) Access key direto

**Resposta:** B | **Por quê?** Managed Identity = sem senhas, renovação automática, melhor segurança. [Docs](https://learn.microsoft.com/azure/app-service/overview-managed-identity)

---

**Q25:** Em um VMSS com 5 VMs rodando web app, como atualizar código sem downtime?
- A) Parar VMSS, atualizar imagem, reiniciar
- B) Usar Azure DevOps + deployment strategy blue-green ou canary
- C) SSH em cada VM e update manual
- D) Reimagem via "Update Instances" VMSS

**Resposta:** B (ou D como tática tática) | **Por quê?** Blue-green/canary = zero downtime. Reimagem = reduz downtime mas não zero. [Docs](https://learn.microsoft.com/azure/devops/pipelines/release/approvals/gates)


---

## 📊 Tabela de Auto-Correção

| Questão | Resposta | Link |
|---------|----------|------|
| Q1 | D | [RBAC Scope](https://learn.microsoft.com/azure/role-based-access-control/scope-overview) |
| Q2 | A | [Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview) |
| Q3 | B | [Resource Group](https://learn.microsoft.com/azure/azure-resource-manager/management/overview) |
| Q4 | C | [YAML Arrays](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema) |
| Q5 | C | [HTTP Status](https://learn.microsoft.com/rest/api/azure/) |
| Q6 | B | [RBAC Overview](https://learn.microsoft.com/azure/role-based-access-control/overview) |
| Q7 | B | [Tenant vs Subscription](https://learn.microsoft.com/azure/active-directory/fundamentals/active-directory-whatis) |
| Q8 | B | [Activity Log](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log) |
| Q9 | B | [Azure Policy](https://learn.microsoft.com/azure/governance/policy/overview) |
| Q10 | A | [Azure Advisor](https://learn.microsoft.com/azure/advisor/advisor-overview) |
| Q11 | B | [SQL Database](https://learn.microsoft.com/azure/sql-database/sql-database-technical-overview) |
| Q12 | C | [Storage Tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview) |
| Q13 | A/D | [Redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy) |
| Q14 | B | [VNet](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview) |
| Q15 | B | [Cosmos DB Partition](https://learn.microsoft.com/azure/cosmos-db/partition-data) |
| Q16 | B | [RTO/RPO](https://learn.microsoft.com/azure/well-architected/service-guides/virtual-machines/business-continuity-disaster-recovery) |
| Q17 | A | [SQL HA/DR](https://learn.microsoft.com/azure/azure-sql/database/high-availability-sla) |
| Q18 | A | [Azure Backup](https://learn.microsoft.com/azure/backup/backup-overview) |
| Q19 | C | [HADR](https://learn.microsoft.com/azure/azure-sql/database/business-continuity-high-availability-disaster-recovery-hadr-overview) |
| Q20 | D | [VM Availability](https://learn.microsoft.com/azure/virtual-machines/availability) |
| Q21 | A | [VMSS](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview) |
| Q22 | B | [Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview) |
| Q23 | B | [ExpressRoute](https://learn.microsoft.com/azure/expressroute/expressroute-introduction) |
| Q24 | B | [Managed Identity](https://learn.microsoft.com/azure/app-service/overview-managed-identity) |
| Q25 | B | [Blue-Green Deployment](https://learn.microsoft.com/azure/devops/pipelines/release/approvals/gates) |

---

## 📈 Seu Score

**Preencha conforme você responde:**

```
Pré-Requisitos (Q1–Q5): ___ / 5
Domain 1 (Q6–Q10): ___ / 5
Domain 2 (Q11–Q15): ___ / 5
Domain 3 (Q16–Q20): ___ / 5
Domain 4 (Q21–Q25): ___ / 5

TOTAL: ___ / 25 (___%) 

Adaptações:
- Pré-Req < 30%? → Executar fundamentals.md (90 min)
- Domain score < 40%? → +50% tempo para este domínio
- Domain score 41–70%? → Tempo padrão
- Domain score > 70%? → -30% tempo, ênfase pegadinhas
```

---

**Próximo:** Siga [`study-plan.md`](study-plan.md) com sua adaptação de score
