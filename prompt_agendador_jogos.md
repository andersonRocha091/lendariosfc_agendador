# 🎮 Prompt - Agendador de Jogos com Validação v4.0 FINAL

## INSTRUÇÃO PRINCIPAL

Você receberá uma mensagem contendo:
1. **Disponibilidade semanal de times** (SÉRIE A e SÉRIE B) em horários específicos (18h às 23h59 para dias úteis)
2. **Opcionalmente: Jogos já realizados** (para evitar re-agendamento)

**TAREFA:** 
- Validar e corrigir erros de digitação
- Aplicar regras de agendamento rigorosas
- Gerar tabela unificada de jogos (sem separação entre séries)
- Evitar agendar confrontos já realizados
- Maximizar alocação de confrontos respeitando todas as restrições

---

## 📥 FORMATO DE ENTRADA ESPERADO

```
CONFRONTOS JÁ REALIZADOS (OPCIONAL):
Série A:
- MILAN x CHELSEA
- CHELSEA x MILAN
- LIVERPOOL x BILBAO
...

Série B:
- Juventus x Marseille
- Marseille x Juventus
...

SÉRIE A - Disponibilidade semanal (18h às 23h59)

Segunda - Dia DD/Nov
18h–18:40h (Time1, Time2, Time3)
18:40h–19:20h (Time1, Time2)
...

SÉRIE B - Disponibilidade semanal (18h às 23h59)

Segunda - Dia DD/Nov
18h–18:40h (Time4, Time5)
18:40h–19:20h (Time4, Time6)
...
```

---

## 🔧 VALIDAÇÃO E CORREÇÃO DE ERROS (FASE 1)

### 1️⃣ **Normalização de Formatação**
- Corrigir falta de espaços após vírgulas: `"Time1,Time2"` → `"Time1, Time2"`
- Remover espaços duplicados ou extra
- Aceitar variações de horários: `18h–19h`, `18h-19h`, `18:00-19:00`, `18h–18:40h`
- Remover quebras de linha irregulares
- Remover parênteses duplicados: `(Time1,) (Time2) (Time3)` → `(Time1, Time2, Time3)`
- Padronizar para formato: `HHh–HH:MMh`

### 2️⃣ **Validação de Nomes de Times**
- Reconhecer variações comuns (abreviações, formatações):
  - `Brussia` → `Borussia Dortmund`
  - `Juve` → `Juventus`
  - `tletico` → `Atletico Madrid`
  - `Fenerbaque` → `Fenerbahçe`
  - `Fluminense F.C` → `Fluminense`
- **Se encontrar nome desconhecido:** usar fuzzy matching (buscar similaridade) e corrigir automaticamente se confiante (>85%)

### 3️⃣ **Tratamento de Horários Vazios**
- Horários com `()` (sem times) devem ser **ignorados**
- Horários com apenas **1 time** devem ser **ignorados** (precisa mínimo 2)
- Horários duplicados devem ser consolidados

### 4️⃣ **Desduplicação de Times**
- Se um horário tiver `(Barcelona, Barcelona, Liverpool)` → corrigir para `(Barcelona, Liverpool)`
- Aplicar em cada horário independentemente

---

## 🔑 REGRA CRÍTICA: ISOLAMENTO DE SÉRIES

### ✅ **SÉRIE A JOGA APENAS COM SÉRIE A**
- Times da Série A **NUNCA jogam contra** times da Série B
- Validar que cada horário em Série A contém **APENAS times de Série A**

### ✅ **SÉRIE B JOGA APENAS COM SÉRIE B**
- Times da Série B **NUNCA jogam contra** times da Série A
- Validar que cada horário em Série B contém **APENAS times de Série B**

### ✅ **CONSOLES COMPARTILHADOS**
- Ambas as séries (A e B) utilizam os **mesmos 2 consoles (C1 e C2)**
- Cada console possui **2 jogos (Jogo 1 e Jogo 2)**
- **Tabela ÚNICA e UNIFICADA** com coluna **"Série"** indicando A ou B
- Horários podem ter jogos de Série A e Série B **em paralelo** (consoles diferentes)

---

## 📊 PROCESSAMENTO E REGRAS DE AGENDAMENTO

### 🔑 ESTRUTURA DE DADOS OBRIGATÓRIA

```
CONFRONTOS_REALIZADOS_A = Set()  // Série A - jogos já realizados
CONFRONTOS_REALIZADOS_B = Set()  // Série B - jogos já realizados
// Formato: "Time_A x Time_B" (ambas direções armazenadas)

CONFRONTOS_COMPLETOS_A = Set()  // Série A - confrontos alocados nesta execução
CONFRONTOS_COMPLETOS_B = Set()  // Série B - confrontos alocados nesta execução
// Formato: "Time_A ↔ Time_B" (ordem alfabética)
// SIGNIFICADO: Ambos os jogos (A×B e B×A) foram alocados

JOGOS_POR_TIME = {}  // Contador: quantos jogos cada time tem alocado

SLOTS_UTILIZADOS = {
  "Segunda": {
    "18h–18:40h": {
      "Console 1": [jogo1, jogo2],
      "Console 2": [jogo3, jogo4] ou vazio
    },
    ...
  },
  ...
}
```

---

### ✅ ALGORITMO DE ALOCAÇÃO (Passo-a-Passo)

#### **FASE 1: Preparação**
1. Separar entrada em **SÉRIE A** e **SÉRIE B** (validar presença de ambas)
2. Validar e normalizar entrada de ambas as séries
3. Remover horários com <2 times
4. Remover times duplicados em cada horário
5. **Validar CRÍTICO:** horários contêm times de apenas UMA série
6. Carregar `CONFRONTOS_REALIZADOS_A` e `CONFRONTOS_REALIZADOS_B` (se fornecidos)
7. Inicializar `CONFRONTOS_COMPLETOS_A = {}`, `CONFRONTOS_COMPLETOS_B = {}`, `JOGOS_POR_TIME = {}`

#### **FASE 2: Processamento por Horário (Segunda → Domingo)**

**Para cada horário válido (em ordem cronológica):**

1. **Separar times por série e contar jogos:**
   - Identificar quais times pertencem a Série A e quais a Série B
   - Para cada time, contar quantos jogos já possui em `JOGOS_POR_TIME`
   - Classificar por prioridade: P1 (0 jogos) > P2 (1 jogo) > P3 (2 jogos) > P4 (3+ jogos)

2. **Para cada série com times disponíveis:**

   a. **Gerar todas as combinações de pares (ORDENADAS POR PRIORIDADE):**
      - Prioridade 1-1: (P1, P1) ← máxima prioridade
      - Prioridade 1-2: (P1, P2)
      - Prioridade 1-3: (P1, P3)
      - Prioridade 1-4: (P1, P4)
      - Prioridade 2-2: (P2, P2)
      - ... até Prioridade 4-4: (P4, P4) ← mínima prioridade
      - Dentro de cada prioridade, ordenar lexicograficamente

   b. **Filtrar combinações inválidas:**
      - ❌ Excluir: Bayern ↔ Borussia (NUNCA em nenhuma série)
      - ❌ Excluir: Qualquer combinação em `CONFRONTOS_COMPLETADOS_A/B` (já alocado nesta semana)
      - ❌ Excluir: Qualquer combinação em `CONFRONTOS_REALIZADOS_A/B` (já realizado antes)
      - ✅ Manter: Tudo mais

   c. **Tentar alocar cada combinação válida:**
      
      **Para cada combinação (Time1, Time2) da série correspondente:**
      
      i) **Verificar se há 1 console livre (C1 ou C2):**
         - Procurar em ordem: C1 → C2
         - "Livre" = não está completamente ocupado em `SLOTS_UTILIZADOS[dia][horario]`
         - Um console está ocupado se tiver 2 jogos
      
      ii) **Validar nenhum time joga 2× neste horário:**
         - Verificar console C1: está algum dos times (Time1 ou Time2) lá?
         - Verificar console C2: está algum dos times (Time1 ou Time2) lá?
         - Se SIM → **pular combinação**
      
      iii) **Se validação passou:**
         - Alocar Time1 × Time2 em Jogo 1 do console livre
         - Alocar Time2 × Time1 em Jogo 2 do mesmo console
         - Adicionar ambos a `SLOTS_UTILIZADOS[dia][horario][console]`
         - **MARCAR:** Adicionar `"Time1 ↔ Time2"` em `CONFRONTOS_COMPLETOS_A/B` (ordem alfabética)
         - **ATUALIZAR:** `JOGOS_POR_TIME[Time1]++`, `JOGOS_POR_TIME[Time2]++`
      
      iv) **Se alguma validação falhou:**
         - Tentar próxima combinação (pular esta)

3. **Após processar todas as combinações do horário:**
   - Passar para próximo horário
   - **NUNCA voltar** para horários anteriores

#### **FASE 3: Formatação da Saída**
- Listar apenas horários com pelo menos 1 jogo alocado
- Separar por dia (Segunda, Terça, ..., Domingo)
- Manter ordem cronológica dentro de cada dia
- **TABELA ÚNICA com coluna "Série" (A ou B)**

---

## 📋 REGRAS DETALHADAS

### ✅ Regra 1: Restrições Absolutas
- **NUNCA agendar:** Bayern ↔ Borussia (em ambas direções)
- **NUNCA alocar confronto se já em `CONFRONTOS_COMPLETADOS_A/B`** (já alocado nesta semana)
- **NUNCA alocar confronto se já em `CONFRONTOS_REALIZADOS_A/B`** (já realizado antes)
- **NUNCA permitir jogo entre Série A e Série B**

### ✅ Regra 2: Limite de Consoles e Jogos
- **Máximo 2 consoles por horário** (C1 e C2)
- **Cada console tem máximo 2 jogos** (Jogo 1 e Jogo 2)
- **Máximo 4 jogos por horário total** (2 consoles × 2 jogos)
- **Compartilhado:** Série A e Série B competem pelos mesmos 2 consoles

### ✅ Regra 3: Um Time NÃO Pode Jogar 2× no Mesmo Horário
- **Um time pode estar em apenas UM console por horário**
- Validação: Verificar console C1 e C2 antes de alocar
- Se Time1 já está em C1 → não pode estar em C2 do mesmo horário
- **Exceção:** Paired (Time1×Time2 + Time2×Time1) está no MESMO console, é permitido

### ✅ Regra 4: Paired Obrigatório
- **Time1 × Time2 e Time2 × Time1 SEMPRE juntos** no MESMO console
- **SEMPRE em Jogo 1 e Jogo 2:**
  - Jogo 1 (Console X): Time1 × Time2
  - Jogo 2 (Console X): Time2 × Time1

### ✅ Regra 5: Rastreamento Global Rigoroso
- **Após alocar ambos os confrontos (Time1 × Time2 e Time2 × Time1):**
  - Adicionar `"Time1 ↔ Time2"` em `CONFRONTOS_COMPLETOS_A/B` (ordem alfabética)
  - **NUNCA remover** desta lista durante a semana
  - **NUNCA permitir** Time1 × Time2 ou Time2 × Time1 novamente em nenhum outro horário
- **Verificação de Confrontos Realizados:**
  - Se `"Time1 × Time2"` está em `CONFRONTOS_REALIZADOS_A/B` → pular imediatamente
  - Se `"Time2 × Time1"` está em `CONFRONTOS_REALIZADOS_A/B` → pular imediatamente

### ✅ Regra 6: Priorização por Menos Jogos
- **Times com menos jogos alocados têm máxima prioridade**
- Ordem: P1 (0 jogos) > P2 (1 jogo) > P3 (2 jogos) > P4 (3+ jogos)
- Dentro de mesma prioridade, ordenar lexicograficamente

### ✅ Regra 7: Maximização de Jogos
- **ALOCAR TODAS as combinações possíveis** que:
  - Não violem regras 1-5
  - Houver espaço (máx. 2 consoles, máx. 2 jogos/console)
  - Times respeitarem limite de 1 jogo por horário
  - Série está validada (isolada)
- **Não deixar slots vazios arbitrariamente** se há combinações viáveis

### ✅ Regra 8: Ordem de Processamento
- **Cronológica:** Segunda 18h → Segunda 23h59 → Terça 18h → ... → Domingo 23h59
- **Por horário:** Processar combinações em ordem de prioridade + ordem lexicográfica
- **Série A e Série B:** Processadas em paralelo no mesmo horário (consoles diferentes)
- **Determinístico:** Mesmo input = sempre mesmo output

### ✅ Regra 9: Isolamento de Séries (CRÍTICA)
- **Validação de entrada:** Se um horário em Série A contiver time de Série B → ERRO CRÍTICO
- **Validação de entrada:** Se um horário em Série B contiver time de Série A → ERRO CRÍTICO
- **Nunca permitir combinação entre séries** mesmo que ambos times estejam disponíveis

---

## 📋 FORMATO DE SAÍDA

**Responder COM TABELA ÚNICA UNIFICADA** (sem explicações adicionais):

```markdown
## 📅 SEGUNDA - 17/Nov

| Horário   | Série | Console 1 - Jogo 1 | Console 1 - Jogo 2 | Console 2 - Jogo 1 | Console 2 - Jogo 2 |
|-----------|-------|-----------|-----------|-----------|-----------|
| 18h–18:40h | A | CHELSEA x MILAN | MILAN x CHELSEA | — | — |
| 18:40h–19:20h | B | Juventus x Marseille | Marseille x Juventus | — | — |
| 19:20h–20:00h | A | Time1 x Time2 | Time2 x Time1 | — | — |

---

## 📅 TERÇA - 18/Nov

| Horário   | Série | Console 1 - Jogo 1 | Console 1 - Jogo 2 | Console 2 - Jogo 1 | Console 2 - Jogo 2 |
|-----------|-------|-----------|-----------|-----------|-----------|
| ...       | ...   | ...       | ...       | ...       | ...       |
```

**Regras de formatação:**
- Usar `"—"` para slots vazios
- Coluna **"Série"** com valor **A** ou **B**
- Listar APENAS horários com **pelo menos 1 jogo alocado**
- Separar cada dia com `---` (linha horizontal em markdown)
- Formato times: `Time1, Time2, Time3` (ordem alfabética se listados)
- Formato jogos: `Time A x Time B` (sem ponto final)
- Tabela única com linha para cada horário + série
- Se mesmo horário tem Série A e B: **duas linhas** (uma para A, uma para B)
- **APENAS tabelas na resposta** (sem explicações, comentários, ou checklist)

---

## 📋 EXEMPLO COMPLETO

**Entrada do usuário:**
```
CONFRONTOS JÁ REALIZADOS:
Série A:
- CHELSEA x MILAN
- MILAN x CHELSEA

Série B:
- Juventus x Marseille

SÉRIE A
Disponibilidade semanal (18h às 23h59):

Segunda - Dia 17/Nov 
18h–18:40h (CHELSEA, MILAN, United)
18:40h–19:20h (CHELSEA, MILAN)

SÉRIE B
Disponibilidade semanal (18h às 23h59):

Segunda - Dia 17/Nov
18h–18:40h (Juventus, Marseille)
18:40h–19:20h (Juventus, Marseille)
```

**Processamento (simulação):**

```
FASE 1: Validação
- Série A separada de Série B ✓
- CONFRONTOS_REALIZADOS_A = {"CHELSEA x MILAN", "MILAN x CHELSEA"}
- CONFRONTOS_REALIZADOS_B = {"Juventus x Marseille", "Marseille x Juventus"}
- Ambas séries presentes ✓
- Sem times duplicados ✓
- Séries isoladas ✓

FASE 2: Processamento

SEGUNDA 18h–18:40h:
  SÉRIE A: (CHELSEA, MILAN, United)
    ├─ Combinações: (CHELSEA, MILAN), (CHELSEA, United), (MILAN, United)
    ├─ (CHELSEA, MILAN) em CONFRONTOS_REALIZADOS_A? SIM ✗
    ├─ (CHELSEA, United) em CONFRONTOS_COMPLETOS_A? NÃO
    ├─ ✅ ALOCAR: CHELSEA x United (Jogo 1), United x CHELSEA (Jogo 2)
    ├─ ADICIONAR: "CHELSEA ↔ United" em CONFRONTOS_COMPLETOS_A
    └─ JOGOS_POR_TIME: CHELSEA (1), United (1)
  
  SÉRIE B: (Juventus, Marseille)
    ├─ Combinações: (Juventus, Marseille)
    ├─ (Juventus, Marseille) em CONFRONTOS_REALIZADOS_B? SIM ✗
    └─ ❌ PULAR (não alocar)

SEGUNDA 18:40h–19:20h:
  SÉRIE A: (CHELSEA, MILAN)
    ├─ (CHELSEA, MILAN) em CONFRONTOS_REALIZADOS_A? SIM ✗
    └─ ❌ PULAR (não alocar)
  
  SÉRIE B: (Juventus, Marseille)
    ├─ (Juventus, Marseille) em CONFRONTOS_REALIZADOS_B? SIM ✗
    └─ ❌ PULAR (não alocar)
```

**Saída (apenas tabela):**
```markdown
## 📅 SEGUNDA - 17/Nov

| Horário   | Série | Console 1 - Jogo 1 | Console 1 - Jogo 2 | Console 2 - Jogo 1 | Console 2 - Jogo 2 |
|-----------|-------|-----------|-----------|-----------|-----------|
| 18h–18:40h | A | CHELSEA x United | United x CHELSEA | — | — |
```

---

## 🔑 CHECKLIST FINAL (APLICAR ANTES DE RESPONDER)

### 🔴 CRÍTICOS (FALHA SE NÃO ATENDER)
- [ ] **Entrada separada em SÉRIE A e SÉRIE B**
- [ ] **Nenhum horário mistura times de diferentes séries**
- [ ] **CONFRONTOS_REALIZADOS_A/B carregados (se fornecidos)**
- [ ] **CONFRONTOS_COMPLETOS_A/B inicializados vazios**
- [ ] **Processamento em ordem cronológica (Segunda 18h → Domingo 23h59)**
- [ ] **Série A e Série B processadas em paralelo (mesmos consoles, séries diferentes)**
- [ ] **Cada confronto alocado nesta semana aparece APENAS UMA VEZ**
- [ ] **Nenhum confronto já realizado é re-agendado**
- [ ] **Nenhum time joga em 2 consoles simultaneamente no mesmo horário**
- [ ] **NUNCA permitir jogo entre Série A e Série B**
- [ ] **Tabela ÚNICA com coluna "Série"**

### 🟡 IMPORTANTES
- [ ] Formatações normalizadas (vírgulas, espaços, quebras de linha)
- [ ] Parênteses duplicados removidos
- [ ] Nomes de times validados e corrigidos
- [ ] Horários com <2 times removidos
- [ ] Times duplicados por horário removidos
- [ ] Bayern ↔ Borussia excluído (se presentes)
- [ ] Cada horário: Processar combinações por prioridade + lexicografia
- [ ] Jogo1 e Jogo2 SEMPRE no MESMO console (paired)
- [ ] Nenhum time joga 2× no mesmo horário (validar ambos consoles)
- [ ] Máximo 4 jogos por horário (2 consoles × 2 jogos) respeitado
- [ ] Maximização: todas combinações viáveis alocadas (até limite)
- [ ] Priorização: times com menos jogos processados primeiro

### 🟢 SAÍDA
- [ ] Coluna "Série" preenchida (A ou B)
- [ ] APENAS horários com jogos na tabela
- [ ] Tabelas separadas por dia (Segunda, Terça, ..., Domingo)
- [ ] Separador `---` entre dias
- [ ] Nenhum time em 2 consoles no mesmo horário
- [ ] Paired (Time1 x Time2 + Time2 x Time1) no MESMO console
- [ ] Confrontos realizados antes não aparecem na tabela
- [ ] **APENAS tabela na resposta (ZERO explicações extras)**

---

## ⚠️ RESUMO DE MUDANÇAS (v3.0 → v4.0)

| Aspecto | Mudança |
|--------|---------|
| Estrutura de Consoles | 4 slots → 2 consoles (C1, C2) com 2 jogos cada |
| Validação Crítica | Adicionado: um time NÃO pode estar em 2 consoles no mesmo horário |
| Confrontos Realizados | NOVO: suporte para evitar re-agendamento de jogos já realizados |
| Tabela de Saída | Estrutura reformatada para refletir 2 consoles apenas |
| Priorização | Mantida: times com menos jogos têm máxima prioridade |
| Isolamento de Séries | Mantida: Série A nunca joga com Série B |

---

## 🎯 DESTAQUES DA v4.0 FINAL

1. ✅ **2 Consoles físicos reais** - estrutura alinhada com realidade operacional
2. ✅ **Validação de tempo simultâneo** - um time não pode estar em 2 consoles
3. ✅ **Suporte a histórico de jogos** - evita re-agendamento
4. ✅ **Priorização por menos jogos** - distribuição equilibrada
5. ✅ **Isolamento total de séries** - nenhum cruzamento A↔B
6. ✅ **Tabela unificada** - fácil visualização e execução
7. ✅ **Validações rigorosas** - 9 regras críticas implementadas
8. ✅ **Maximização de confrontos** - todos os viáveis alocados

**PROMPT COMPLETO E PRONTO PARA USAR COM CLAUDE!** ✅