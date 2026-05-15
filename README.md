# 🎓 AZ-305: Designing Microsoft Azure Infrastructure Solutions

**Kit de Preparação Completo para Iniciantes (pt-BR)**

---

## 📋 Informações do Exame

| Atributo | Valor |
|----------|-------|
| **Código** | AZ-305 |
| **Nome** | Designing Microsoft Azure Infrastructure Solutions |
| **Vendor** | Microsoft |
| **Duração** | 120 minutos |
| **Questões** | 40–60 (50 no simulado) |
| **Passing Score** | 700/1000 |
| **Custo** | $165 USD |
| **Validade** | 3 anos |
| **Pré-requisito** | Recomendado: AZ-104 (Azure Administrator) |

---

## 🎯 Distribuição por Domínio

| Domínio | Peso | Horas | Questões (50) |
|--------|------|-------|---------------|
| 1. Identity, Governance, Monitoring | 25–30% | 8–10h | 12–15 |
| 2. Data Storage Solutions | 20–25% | 6–8h | 10–12 |
| 3. Business Continuity | 15–20% | 5–6h | 7–10 |
| 4. Infrastructure Solutions | 30–35% | 10–12h | 15–18 |
| **TOTAL** | 100% | **60h** | **50** |

---

## 🚀 Como Usar Este Kit (Roteiro Dia 0 → Dia 30)

### **Dia 0 — DIAGNÓSTICO INICIAL (Obrigatório, ~60 min)**

1. Abra [`diagnostic.md`](diagnostic.md)
2. Responda todas 25 questões diagnósticas
3. Auto-corrija-se e registre score por domínio
4. **Resultado:** Arquivo `score_per_domain.txt` (seu baseline)

**Por quê?** O plano de estudo adapta-se ao seu nível. Não pule este passo.

---

### **Dia 0.5 — PRIMER (Condicionado, ~90 min se score < 30% em pré-requisitos)**

1. Abra [`fundamentals.md`](fundamentals.md)
2. Para cada conceito, verifique se já domina (sim/não)
3. Para "não", siga o link oficial no `<<VENDOR_LEARNING_PLATFORM>>`
4. Tempo estimado por bloco: 15–30 min cada

**Por quê?** Se você não domina Git, YAML, HTTP, JSON, conceitos Azure básicos, não conseguirá acompanhar.

---

### **Dia 1 → Dia 28 — ESTUDO CALIBRADO (2h/dia)**

1. Abra [`study-plan.md`](study-plan.md)
2. Siga o cronograma dia-a-dia:
   - **Manhã (1h):** Ler domínio + conceitos-chave
   - **Tarde (45 min):** Lab (guided no início, speedrun depois)
   - **Noite (15 min):** Flashcards diários
3. A cada 3–4 dias: simulado parcial
4. A cada erro: registrar em [`mistake-log.md`](mistake-log.md)

---

### **Dia 29 → Dia 30 — REVISÃO FINAL**

1. Executar `simulado.html` completo (50 questões, 120 min)
2. Revisar [`mistake-log.md`](mistake-log.md) (padrões de erro)
3. Reler [`pegadinhas.md`](pegadinhas.md) (TOP 20 armadilhas)
4. Descansar bem

---

## 📁 Estrutura do Kit

```
az-305/
├── README.md                    # Este arquivo
├── diagnostic.md                # 🆕 Diagnóstico Dia 0 (25 questões)
├── fundamentals.md              # 🆕 Primer: pré-requisitos
├── glossary.md                  # 🆕 Termos A–Z (40+ entradas)
├── concept-map.md               # 🆕 Mapa Mermaid de relações
├── study-plan.md                # Cronograma calibrado 30 dias
├── domains/
│   ├── 01-identity.md           # Domain 1: Identity, Governance, Monitoring
│   ├── 02-data-storage.md       # Domain 2: Data Storage
│   ├── 03-continuity.md         # Domain 3: Business Continuity
│   └── 04-infrastructure.md     # Domain 4: Infrastructure
├── cheatsheet.md                # Tabelas referência rápida
├── pegadinhas.md                # TOP 20 armadilhas + heurísticas
├── exam-strategy.md             # Passes, gestão de tempo, flags
├── mock-exam-plan.md            # Cronograma simulados
├── simulado.html                # 🆕 Simulado interativo (50 questões)
├── flashcards.md                # 🆕 TOP 50 Q/A (frente/verso)
├── flashcards.csv               # 🆕 Export Anki-compatível
├── mistake-log.md               # 🆕 Template rastreamento de erros
└── labs/
    ├── 01-identity/
    │   ├── README-guided.md
    │   ├── README-speedrun.md
    │   └── script.ps1
    ├── 02-storage/
    │   ├── README-guided.md
    │   ├── README-speedrun.md
    │   └── deploy.json
    ├── 03-backup-dr/
    │   ├── README-guided.md
    │   ├── README-speedrun.md
    │   └── failover-test.sh
    └── 04-infrastructure/
        ├── README-guided.md
        ├── README-speedrun.md
        └── vm-deploy.json
```

---

## ⚙️ Setup Inicial (15 min)

### 1. Clone este repositório

```bash
git clone https://github.com/vr-hash/az-305.git
cd az-305
```

### 2. Ferramentas Recomendadas

- **IDE:** VS Code + extensão Azure Tools
- **Flashcards:** Anki (gratuito) – importe `flashcards.csv`
- **Notas:** OneNote, Obsidian, ou markdown local
- **CLI:** Azure CLI (`az`) instalado localmente

### 3. Conta Azure para Labs

- [Criar Free Trial](https://azure.microsoft.com/free/) (12 meses + $200 USD)
- Labs foram calibrados para custo mínimo

---

## 📚 Fontes Oficiais (EXCLUSIVAS)

Este kit referencia **APENAS** fontes oficiais Microsoft:

- [Microsoft Learn](https://learn.microsoft.com)
- [Azure Docs](https://learn.microsoft.com/azure/)
- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [Azure SDK & Tools](https://learn.microsoft.com/azure/developer/)

**❌ Proibido:** Cursos Udemy/Coursera, YouTube, blogs, "dumps" de questões, repositórios comunitários não-oficiais.

---

## 🎯 Checklist Pré-Exame

### **Véspera (24h antes)**

- [ ] Revisar [`pegadinhas.md`](pegadinhas.md) (30 min)
- [ ] Flashcards diários (15 min)
- [ ] Descansar bem (8h de sono)
- [ ] ❌ Não estudar depois das 20:00
- [ ] ❌ Não resolver novos labs

### **Dia da Prova (120 min)**

- [ ] Chegar 30 min antes
- [ ] Revisar notas de estratégia (`exam-strategy.md`)
- [ ] Toilete antes (sem pausas durante prova)
- [ ] Trazer ID com foto
- [ ] Ler CADA questão 2x
- [ ] Flag ambíguas (volta no Pass 3)
- [ ] Último 5 min: Revelar flagadas

---

## 🆘 Suporte

- **Dúvidas técnicas:** Consulte link oficial de cada seção
- **Bugs no simulado:** Abra issue em GitHub
- **Erro em flashcard:** PRs bem-vindas
- **Forma correta:** Sempre link `learn.microsoft.com`, nunca terceiros

---

## 📖 Como Este Kit Funciona para Iniciantes

### Princípio 1: Diagnóstico Antes de Planejar
Não há "um plano" genérico. O `diagnostic.md` calibra o seu nível real (não autoavaliação) em cada domínio, ajustando profundidade e tempo.

### Princípio 2: Não Pule Fundamentos
Se você não domina YAML, HTTP, conceitos básicos Azure, o primer (`fundamentals.md`) vem antes de tudo. Economia de tempo: aprender conceitos certos agora = menos confusão depois.

### Princípio 3: Scaffolding Progressivo
Labs começam **guiados** (explicações, por quê?, troubleshooting) e evoluem para **speedrun** (retenção, desafios). Você sai sabendo, não apenas fazendo.

### Princípio 4: Vocabulário Centralizado
`glossary.md` e `concept-map.md` definem a linguagem antes de explorar domínios. Primeira menção de termo novo em qualquer arquivo → referência ao glossário.

### Princípio 5: Active Recall Obrigatório
- `flashcards.md` + `flashcards.csv`: 15 min/dia, rotação
- `mistake-log.md`: após cada simulado, registre padrões
- Sem active recall = 40% retenção; com recall = 80%

---

## 📞 Próximos Passos

1. **👉 [Comece pelo Diagnóstico](diagnostic.md)** (Dia 0, 60 min)
2. Então siga [`study-plan.md`](study-plan.md) (Dia 1+)
3. Labs em modo guiado (Dia 1–10)
4. Modo speedrun (Dia 15–28)
5. Simulados e mistake-log (Dia 10–30)

---

**Criado:** 15 May 2026  
**Versão:** 1.0 (pt-BR, Iniciante)  
**Status:** ✅ Completo e Executável
