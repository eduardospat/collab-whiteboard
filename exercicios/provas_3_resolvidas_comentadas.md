# Provas 3 Resolvidas e Comentadas — 2023, 2024 e 2026 (Tópico 5)

> **ELC1079 — Arquitetura de Computadores "A" (Prof. Mateus Beck Rutzig — UFSM)**  
> Todas as tabelas e simulações abaixo foram **verificadas por script** e confrontadas linha a linha com as provas escaneadas em `materiais/prova3/`, apontando inclusive **pegadinhas e pequenas divergências** dos rascunhos escaneados para você não cair em nenhuma armadilha.

---

# PROVA 3 — 2023

## Questão 1 (2,0 pts) — CPI com Cache L1-I, L1-D e Write-Through

**Enunciado resumido:**  
- Processador MIPS com $\text{CPI}_{\text{base}} = 1{,}8$
- 2 caches L1 privadas: **Instruções** (92% hit $\Rightarrow$ **8% miss**) e **Dados** (97% hit $\Rightarrow$ **3% miss**)
- Tempo de acesso à Memória Principal = **130 ciclos**
- **40%** das instruções acessam a cache de dados (`LW` + `SW`)
- Política da cache de dados: **Write-Through**

**Resolução passo a passo:**
1. Como o enunciado não informa a divisão exata entre `LW` e `SW` dentro dos 40%, adotamos metade para cada (padrão aceito com nota 2,0/2,0 na prova):
   - $f_{\text{mem}} = 0{,}40 \implies f_{\text{LW}} = 0{,}20 \text{ e } f_{\text{SW}} = 0{,}20$ *(sempre escreva essa hipótese explicitamente na prova!)*.
2. **Stall da Cache de Instruções ($\text{\$I}$):**
   $$\text{CPI}_{\text{\$I}} = 1 \times 0{,}08 \times 130 = \mathbf{10{,}4}$$
3. **Stall da Cache de Dados ($\text{\$D}$):**
   - Por misses de leitura/escrita (buscar o bloco na MP): $0{,}40 \times 0{,}03 \times 130 = 1{,}56$
   - Pelo **Write-Through** (todo `SW` escreve na MP): $0{,}20 \times 130 = 26{,}0$
   $$\text{CPI}_{\text{\$D}} = 1{,}56 + 26{,}0 = \mathbf{27{,}56}$$
4. **CPI total do sistema:**
   $$\text{CPI}_{\text{sistema}} = 1{,}8 + 10{,}4 + 27{,}56 = \mathbf{39{,}76}$$

---

## Questão 2 (5,0 pts) — Simulação de Cache (4-way, 64 pal, 4 pal/bloco, LRU, Write-Back)

**Montagem da Cache (obrigatória na folha auxiliar!):**
- Capacidade: $64$ palavras | Bloco: $4$ palavras ($4 \times 4 = 16$ bytes/bloco)
- Nº de blocos: $64 / 4 = \mathbf{16\text{ blocos}}$
- Associatividade: **4-way** $\implies$ Nº de conjuntos: $16 / 4 = \mathbf{4\text{ conjuntos}}$ (`00, 01, 10, 11`)
- Divisão do endereço: `[Tag | 2 bits Índice | 2 bits MUX | 2 bits Byte Offset]`
- Substituição: **LRU** | Escrita: **Write-Back** (com bit `modified`)

**Tabela Completa de Acessos (19 acessos):**

| # | Acesso | Bloco (16B) | Conj. | Miss? | Hit? | Hit Loc. Esp.? | M.P. Leitura? | M.P. Escrita? | O que aconteceu na Cache |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `E Mem[8]` | `[0,4,8,12]` | 0 | **X** | | | **X** | | Entra no Conj 0 (Via 0), `M=1` |
| 2 | `L Mem[4]` | `[0,4,8,12]` | 0 | | **X** | **X** | | | Vizinho do `8`! |
| 3 | `L Mem[24]` | `[16,20,24,28]` | 1 | **X** | | | **X** | | Entra no Conj 1 (Via 0), `M=0` |
| 4 | `E Mem[124]` | `[112,116,120,124]` | 3 | **X** | | | **X** | | Entra no Conj 3 (Via 0), `M=1` |
| 5 | `L Mem[132]` | `[128,132,136,140]` | 0 | **X** | | | **X** | | Entra no Conj 0 (Via 1), `M=0` |
| 6 | `L Mem[52]` | `[48,52,56,60]` | 3 | **X** | | | **X** | | Entra no Conj 3 (Via 1), `M=0` |
| 7 | `E Mem[88]` | `[80,84,88,92]` | 1 | **X** | | | **X** | | Entra no Conj 1 (Via 1), `M=1` |
| 8 | `L Mem[68]` | `[64,68,72,76]` | 0 | **X** | | | **X** | | Entra no Conj 0 (Via 2), `M=0` |
| 9 | `E Mem[32]` | `[32,36,40,44]` | 2 | **X** | | | **X** | | Entra no Conj 2 (Via 0), `M=1` |
| 10 | `L Mem[48]` | `[48,52,56,60]` | 3 | | **X** | **X** | | | Vizinho do `52`! |
| 11 | `L Mem[136]` | `[128,132,136,140]` | 0 | | **X** | **X** | | | Vizinho do `132`! |
| 12 | `L Mem[28]` | `[16,20,24,28]` | 1 | | **X** | **X** | | | Vizinho do `24`! |
| 13 | `L Mem[56]` | `[48,52,56,60]` | 3 | | **X** | **X** | | | Vizinho do `52`! |
| 14 | `E Mem[36]` | `[32,36,40,44]` | 2 | | **X** | **X** | | | Vizinho do `32` (`M` continua `1`) |
| 15 | `E Mem[132]` | `[128,132,136,140]` | 0 | | **X** | | | | Mesmo `132` do miss #5 (Temporal!), seta `M=1` |
| 16 | `L Mem[68]` | `[64,68,72,76]` | 0 | | **X** | | | | Mesmo `68` do miss #8 (Temporal!) |
| 17 | `E Mem[32]` | `[32,36,40,44]` | 2 | | **X** | | | | Mesmo `32` do miss #9 (Temporal!), `M=1` |
| 18 | `L Mem[48]` | `[48,52,56,60]` | 3 | | **X** | **X*** | | | *No gabarito 10,0 marcou Loc. Esp. (não era a palavra `52` que trouxe o bloco).* |
| 19 | `L Mem[136]` | `[128,132,136,140]` | 0 | | **X** | **X*** | | | *Mesmo critério: `136` ≠ palavra `132` que gerou o miss.* |

> **Por que a coluna `M.P. Escrita?` ficou TODA VAZIA?**  
> Porque a cache é **4-way** (cabe até 4 blocos por conjunto) e o conjunto mais cheio (Conj 0) só recebeu **3 blocos** (`[0]`, `[128]`, `[64]`). Como **nenhum bloco precisou ser substituído**, nunca houve write-back para a Memória Principal!

---

## Questão 3 (1,5 pts) — Cálculos de Memória Virtual

**Dados:** Endereço virtual = 128 bits | Páginas = 16 KB ($2^{14}$ bytes) | Memória total = 128 GB (64 GB físicos + 64 GB virtuais/swap).

- **a) Total de páginas que a máquina pode armazenar:**
  $$\frac{128\text{ GB}}{16\text{ KB}} = \frac{2^{37}}{2^{14}} = 2^{23} = \mathbf{8.388.608\text{ páginas}}$$
- **b) No endereço virtual, bits para página e bits para deslocamento:**
  - Páginas (seguindo convenção do Slide 82 do Prof. Mateus): $\log_2(2^{23}) = \mathbf{23\text{ bits}}$ *(os outros $128 - 23 - 14 = 91$ bits ficam não utilizados)*.
  - Deslocamento dentro da página: $\log_2(16\text{ KB}) = \log_2(16384) = \mathbf{14\text{ bits}}$.
- **c) Máximo de páginas na Memória Principal (64 GB):**
  $$\frac{64\text{ GB}}{16\text{ KB}} = \frac{2^{36}}{2^{14}} = 2^{22} = \mathbf{4.194.304\text{ páginas}}$$
- **d) No endereço real (físico), bits para página e bits para deslocamento:**
  - Páginas físicas: $\log_2(2^{22}) = \mathbf{22\text{ bits}}$.
  - Deslocamento: **14 bits** *(sempre igual ao virtual!)*.

---

## Questão 4 (1,5 pts) — Teoria de Memória Virtual

- **a) Função e objetivo da TLB:** Cache em hardware (totalmente associativa) que guarda as traduções recentes `NPV → NPMP`. Objetivo: eliminar o acesso extra à RAM para consultar a Tabela de Páginas, reduzindo o tempo médio de acesso à memória.
- **b) Função da Tabela de Páginas:** Estrutura na RAM (uma por processo, no espaço do SO) indexada pelo `NPV` que traduz `NPV → NPMP` e informa (via bit de validade) se a página está na RAM ou no disco.
- **c) Passos a partir de um Page Fault detectado pela MMU:**
  1. MMU vê `V = 0` e gera exceção ao SO passando o `NPV` faltante.
  2. Se a RAM estiver cheia, o SO escolhe uma página vítima (algoritmo em SW); se modificada (`modified = 1`), grava-a no disco (Write-Back) e marca `V = 0` nela.
  3. SO localiza a página faltante no disco e a copia para a moldura livre na RAM.
  4. SO atualiza a Tabela de Páginas (`NPMP` novo e `V = 1`) e a TLB.
  5. Processo retoma e a instrução é reexecutada, obtendo o dado na RAM.

---

# PROVA 3 — 2024

## Questão 1 (3,0 pts) — CPI com Cache L1-I, L1-D e Write-Through

**Dados:** $\text{CPI}_{\text{base}} = 1{,}5$ | L1-I: 98% hit (**2% miss**) | L1-D: 93% hit (**7% miss**) | 37% acessam memória, e **50% destas são stores** ($f_{\text{SW}} = 0{,}37 \times 0{,}50 = 0{,}185$) | Penalidade MP = 80 ciclos | Write-Through.

- $\text{CPI}_{\text{\$I}} = 1 \times 0{,}02 \times 80 = \mathbf{1{,}6}$
- $\text{CPI}_{\text{\$D}} = (0{,}37 \times 0{,}07 \times 80) + (0{,}185 \times 80) = 2{,}072 + 14{,}8 = \mathbf{16{,}872}$
- $\text{CPI}_{\text{sistema}} = 1{,}5 + 1{,}6 + 16{,}872 = \mathbf{19{,}972}$

---

## Questão 2 (3,0 pts) — Simulação de Cache (2-way, 16 pal, 2 pal/bloco, FIFO, Write-Through)

**Montagem da Cache:**
- Capacidade: $16$ palavras | Bloco: $2$ palavras ($2 \times 4 = 8$ bytes/bloco)
- Nº de blocos: $16 / 2 = \mathbf{8\text{ blocos}}$
- Associatividade: **2-way** $\implies$ Nº de conjuntos: $8 / 2 = \mathbf{4\text{ conjuntos}}$ (`00, 01, 10, 11`)
- Divisão do endereço: `[Tag | 2 bits Índice | 1 bit MUX | 2 bits Byte Offset]`
- Substituição: **FIFO** *(cuidado: HIT **não** altera a ordem da fila!)* | Escrita: **Write-Through** *(toda Escrita marca `M.P. Escrita`!)*

**Tabela Completa de Acessos (19 acessos):**

| # | Acesso | Bloco (8B) | Conj. | Miss? | Hit? | Hit Loc. Esp.? | M.P. Leitura? | M.P. Escrita? | Estado do Conjunto (FIFO: mais antigo $\rightarrow$ mais novo) |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `E Mem[16]` | `[16,20]` | 2 (`10`) | **X** | | | **X** | **X** | C2: `[16]` |
| 2 | `L Mem[4]` | `[0,4]` | 0 (`00`) | **X** | | | **X** | | C0: `[0]` |
| 3 | `L Mem[80]` | `[80,84]` | 2 (`10`) | **X** | | | **X** | | C2: `[16], [80]` |
| 4 | `E Mem[24]` | `[24,28]` | 3 (`11`) | **X** | | | **X** | **X** | C3: `[24]` |
| 5 | `L Mem[132]` | `[128,132]` | 0 (`00`) | **X** | | | **X** | | C0: `[0], [128]` |
| 6 | `L Mem[28]` | `[24,28]` | 3 (`11`) | | **X** | **X** | | | Vizinho do `24`! C3: `[24]` |
| 7 | `E Mem[88]` | `[88,92]` | 3 (`11`) | **X** | | | **X** | **X** | C3: `[24], [88]` |
| 8 | `L Mem[92]` | `[88,92]` | 3 (`11`) | | **X** | **X** | | | Vizinho do `88`! C3: `[24], [88]` |
| 9 | `E Mem[32]` | `[32,36]` | 0 (`00`) | **X** | | | **X** | **X** | C0 cheio $\rightarrow$ FIFO tira `[0]`. C0: `[128], [32]` |
| 10 | `L Mem[220]` | `[216,220]` | 3 (`11`) | **X** | | | **X** | | C3 cheio $\rightarrow$ FIFO tira `[24]`. C3: `[88], [216]` |
| 11 | `L Mem[120]` | `[120,124]` | 3 (`11`) | **X** | | | **X** | | FIFO tira `[88]`. C3: `[216], [120]` |
| 12 | `L Mem[28]` | `[24,28]` | 3 (`11`) | **X** | | | **X** | | `[24]` saiu no #10! FIFO tira `[216]`. C3: `[120], [24]` |
| 13 | `L Mem[56]` | `[56,60]` | 3 (`11`) | **X** | | | **X** | | FIFO tira `[120]`. C3: `[24], [56]` |
| 14 | `E Mem[128]` | `[128,132]` | 0 (`00`) | | **X** | **X** | | **X** | `[128]` ainda está no C0 (vizinho do `132`)! WT $\rightarrow$ MP Escrita! |
| 15 | `E Mem[132]` | `[128,132]` | 0 (`00`) | | **X** | | | **X** | Mesmo `132` do miss #5 (Temporal)! **FIFO NÃO atualiza `[128]`!** |
| 16 | `L Mem[68]` | `[64,68]` | 0 (`00`) | **X** | | | **X** | | **PEGADINHA FIFO!** `[128]` entrou no #5 (antes do `[32]` no #9) $\rightarrow$ sai `[128]`! C0: `[32], [64]` |
| 17 | `E Mem[32]` | `[32,36]` | 0 (`00`) | | **X** | | | **X** | `[32]` sobreviveu graças ao FIFO! Temporal + WT $\rightarrow$ MP Escrita! |
| 18 | `L Mem[224]` | `[224,228]` | 0 (`00`) | **X** | | | **X** | | FIFO tira `[32]`. C0: `[64], [224]` |
| 19 | `L Mem[136]` | `[136,140]` | 1 (`01`) | **X** | | | **X** | | C1: `[136]` |

> **Lição de ouro do acesso #16 e #17:** Se a cache fosse **LRU**, os hits #14 e #15 no bloco `[128]` teriam tornado o `[32]` o mais antigo, expulsando o `[32]` no #16 e causando MISS no #17! Como era **FIFO**, os hits #14 e #15 **não** salvaram o `[128]`, e o `#17` deu **HIT**!

---

## Questão 3 (1,0 pt) — Bits de Tag, Índice e MUX

**Dados:** Cache de **32.768 palavras** ($2^{15}$ palavras), endereços de **32 bits**, desprezar 2 bits de byte offset (**restam 30 bits**).

| Cenário | Nº Blocos | Nº Conjuntos | **Tag** | **Índice** | **MUX (Palavra)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **a) MD, 1 pal/bloco** | $32768 / 1 = 2^{15}$ | $2^{15}$ | $30 - 15 - 0 = \mathbf{15}$ | $\mathbf{15}$ | $\mathbf{0}$ |
| **b) 4-way, 4 pal/bloco** | $32768 / 4 = 8192$ | $8192 / 4 = 2048 = 2^{11}$ | $30 - 11 - 2 = \mathbf{17}$ | $\mathbf{11}$ | $\mathbf{2}$ |

> ⚠️ **Atenção ao comparar com a foto `prova3-2024/01.jpeg`:** Na folha escaneada do aluno Davi, ele escreveu erroneamente `0` e `2` na coluna Tag (embora tenha acertado Índice e MUX e recebido 1,0). O valor **matematicamente correto** é **Tag = 15** na (a) e **Tag = 17** na (b), pois $\text{Tag} + \text{Índice} + \text{MUX} = 30$ bits!

---

## Questões 4 e 5 (1,5 + 1,5 pts) — RAM, Disco, TLB e Acessos de Memória Virtual

**Questão 4 — Preenchimento a partir da Tabela de Páginas:**
- **Entradas válidas (`V = 1`) vão para a RAM na posição `NPMP`:**
  - `PV 2` $\rightarrow$ `RAM[8] = 2`
  - `PV 4` $\rightarrow$ `RAM[3] = 4`
  - `PV 6` $\rightarrow$ `RAM[5] = 6`
  - `PV 7` $\rightarrow$ `RAM[1] = 7`
  - `PV 8` $\rightarrow$ `RAM[2] = 8`
  - `PV 9` $\rightarrow$ `RAM[6] = 9`
- **Entradas inválidas (`V = 0`) estão no Disco:** `PV 0, 1, 3, 5`.
- **TLB** (já tem `Nº Pág Vir = 4, 6, 9` $\rightarrow$ basta copiar a moldura da Tabela de Páginas!):
  - `4 → 3`, `6 → 5`, `9 → 6`.

**Questão 5 — Sequência de páginas virtuais: `8, 0, 6, 2, 4`** *(analisando contra o estado montado na Q4)*:

- **a) Em quais páginas virtuais ocorreram hits na TLB?**  
  **`6` e `4`** (únicas da sequência que estão na TLB `{4, 6, 9}`).
- **b) Em quais páginas virtuais ocorreram page faults?**  
  **`0`** (única com bit `Válido = 0`).
- **c) Em quais páginas virtuais foram feitos acessos na RAM para acessar a Tabela de Páginas?**  
  **`8, 0 e 2`** — **TODOS os que deram TLB MISS!** Se não achou na TLB, o hardware **precisa** ir à RAM ler a Tabela de Páginas.
- **d) Em quais páginas virtuais foram feitos acessos à RAM para acessar os DADOS das páginas?**  
  **`8, 6, 2, 4`** (e também **`0`** *após* o SO tratar o page fault e trazê-la do disco para a RAM!).  
  > ⚠️ **Por que o aluno Davi perdeu 0,1 pt aqui?** Na foto `01.jpeg`, ele respondeu só `0` na (c) e só `2 e 8` na (d), esquecendo que:
  > 1. `8` e `2` deram TLB miss, logo **acessaram a RAM para ler a Tabela de Páginas**;
  > 2. `6` e `4` deram TLB hit, mas a TLB só guarda o **endereço físico**, não o dado — logo **`6` e `4` também acessam a RAM para buscar o dado!**

---

# PROVA 3 — 2026

## Questão 1 (7,0 pts!!) — Comparação de Duas Caches (Hexa, LRU, Write-Back)

> **Nota sobre o corte da prova:** A tabela tem 30 linhas, mas na prova escaneada (`03-01.jpg`) há uma linha horizontal após o acesso **15** (o professor provavelmente reduziu para 15 acessos no dia por tempo). Abaixo apresentamos **todos os 30 acessos** com destaque na divisão do acesso 15!

### Anatomia das Duas Caches
- **Cache A — 16 palavras, 2-way, 4 palavras/bloco, LRU, Write-Back:**
  - $16 / 4 = 4$ blocos $\implies 4 / 2 = \mathbf{2\text{ conjuntos}}$ (`0` e `1`).
  - Bloco = $4 \times 4 = 16$ bytes (`0x10` bytes!).
  - Bits do endereço hexa: `[Tag | 1 bit Índice (bit 4) | 2 bits MUX (bits 3..2) | 2 bits Offset (bits 1..0)]`.
  - **Atalho visual no Hexa:** O último dígito hexa (`0, 4, 8, C`) define o **MUX**! O penúltimo dígito hexa (`0` vs `1` em `0x100x` vs `0x101x`) define o **Conjunto** (`par → Conj 0`, `ímpar → Conj 1`)!
    - `0x1000..0x100C`, `0x2000..0x200C`, `0x3000..0x300C`, `0x4000..0x400C`, `0x5000..0x500C` $\rightarrow$ **TODOS caem no Conjunto 0!**
    - `0x1010`, `0x5010` $\rightarrow$ **Conjunto 1!**

- **Cache B — 30 palavras, 3-way, 2 palavras/bloco, LRU, Write-Back:**
  - $30 / 2 = 15$ blocos $\implies 15 / 3 = \mathbf{5\text{ conjuntos}}$ (`000, 001, 010, 011, 100`).
  - Bloco = $2 \times 4 = 8$ bytes (`0x08` bytes!).
  - Bits do endereço: `[Tag | 3 bits Índice (bits 5..3) | 1 bit MUX (bit 2) | 2 bits Offset (bits 1..0)]`.
  - **Atalho visual no Hexa (usando os 3 bits de índice como na prova nota 10,0!):**
    - Final `0` ou `4` (com penúltimo dígito `0`, ex. `0xX000`, `0xX004`) $\rightarrow$ **Conjunto `000` (0)**
    - Final `8` ou `C` (ex. `0xX008`, `0xX00C`) $\rightarrow$ **Conjunto `001` (1)**
    - Final `10` (ex. `0x1010`, `0x5010`) $\rightarrow$ **Conjunto `010` (2)**

### Tabela Completa — Cache A (16 pal, 2-way, 4 pal/bloco, LRU, WB)

| # | Acesso | Bloco | Conj | Hit | Miss | LocE | WB | L.MP | E.MP | Evento (LRU: antigo $\rightarrow$ novo, `*` = dirty) |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `R 0x1000` | `0x1000` | 0 | | **X** | | | **X** | | C0: `[1000]` |
| 2 | `R 0x1004` | `0x1000` | 0 | **X** | | **X** | | | | Vizinho do `1000` |
| 3 | `W 0x1008` | `0x1000` | 0 | **X** | | **X** | | | | `1000` fica **dirty (`*`)** |
| 4 | `R 0x100C` | `0x1000` | 0 | **X** | | **X** | | | | C0: `[1000*]` |
| 5 | `R 0x1010` | `0x1010` | 1 | | **X** | | | **X** | | C1: `[1010]` |
| 6 | `R 0x1000` | `0x1000` | 0 | **X** | | | | | | Temporal (mesmo `1000` do #1) |
| 7 | `W 0x1004` | `0x1000` | 0 | **X** | | **X*** | | | | `1000` já era `*` |
| 8 | `R 0x2000` | `0x2000` | 0 | | **X** | | | **X** | | C0: `[1000*], [2000]` *(⚠️ na foto o aluno trocou #8 e #9!)* |
| 9 | `R 0x2004` | `0x2000` | 0 | **X** | | **X** | | | | Vizinho do `2000` |
| 10 | `W 0x2008` | `0x2000` | 0 | **X** | | **X** | | | | `2000` fica **dirty (`*`)** |
| 11 | `R 0x1008` | `0x1000` | 0 | **X** | | **X*** | | | | **LRU atualizado!** C0: `[2000*], [1000*]` |
| 12 | `R 0x100C` | `0x1000` | 0 | **X** | | **X*** | | | | C0: `[2000*], [1000*]` |
| 13 | `R 0x3000` | `0x3000` | 0 | | **X** | | **X** | **X** | **X** | 🔥 **Expulsa `[2000*]` (dirty) $\rightarrow$ WRITE-BACK!** C0: `[1000*], [3000]` |
| 14 | `W 0x3004` | `0x3000` | 0 | **X** | | **X** | | | | `3000` fica **dirty (`*`)** |
| 15 | `R 0x3008` | `0x3000` | 0 | **X** | | **X** | | | | **--- Fim do corte da prova (acessos 1–15) ---** |
| 16 | `R 0x1000` | `0x1000` | 0 | **X** | | | | | | C0: `[3000*], [1000*]` |
| 17 | `W 0x1004` | `0x1000` | 0 | **X** | | **X*** | | | | C0: `[3000*], [1000*]` |
| 18 | `R 0x4000` | `0x4000` | 0 | | **X** | | **X** | **X** | **X** | 🔥 **Expulsa `[3000*]` $\rightarrow$ WRITE-BACK!** C0: `[1000*], [4000]` |
| 19 | `R 0x4004` | `0x4000` | 0 | **X** | | **X** | | | | C0: `[1000*], [4000]` |
| 20 | `R 0x1008` | `0x1000` | 0 | **X** | | **X*** | | | | C0: `[4000], [1000*]` |
| 21 | `W 0x5000` | `0x5000` | 0 | | **X** | | | **X** | | Expulsa `[4000]` (limpo $\rightarrow$ **SEM WB!**). C0: `[1000*], [5000*]` |
| 22 | `R 0x5004` | `0x5000` | 0 | **X** | | **X** | | | | C0: `[1000*], [5000*]` |
| 23 | `R 0x5008` | `0x5000` | 0 | **X** | | **X** | | | | C0: `[1000*], [5000*]` |
| 24 | `W 0x500C` | `0x5000` | 0 | **X** | | **X** | | | | C0: `[1000*], [5000*]` |
| 25 | `R 0x5010` | `0x5010` | 1 | | **X** | | | **X** | | C1: `[1010], [5010]` |
| 26 | `R 0x1000` | `0x1000` | 0 | **X** | | | | | | C0: `[5000*], [1000*]` |
| 27 | `R 0x1004` | `0x1000` | 0 | **X** | | **X*** | | | | C0: `[5000*], [1000*]` |
| 28 | `W 0x2000` | `0x2000` | 0 | | **X** | | **X** | **X** | **X** | 🔥 **Expulsa `[5000*]` $\rightarrow$ WRITE-BACK!** C0: `[1000*], [2000*]` |
| 29 | `R 0x2004` | `0x2000` | 0 | **X** | | **X** | | | | C0: `[1000*], [2000*]` |
| 30 | `R 0x1008` | `0x1000` | 0 | **X** | | **X*** | | | | C0: `[2000*], [1000*]` |

### Tabela Completa — Cache B (30 pal, 3-way, 2 pal/bloco, LRU, WB — índice de 3 bits)

| # | Acesso | Bloco (8B) | Conj | Hit | Miss | LocE | WB | L.MP | E.MP | Evento (3 vias/conjunto!) |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `R 0x1000` | `0x1000` | `000` | | **X** | | | **X** | | C0: `[1000]` |
| 2 | `R 0x1004` | `0x1000` | `000` | **X** | | **X** | | | | Vizinho no bloco de 2 palavras |
| 3 | `W 0x1008` | `0x1008` | `001` | | **X** | | | **X** | | Novo bloco! C1: `[1008*]` |
| 4 | `R 0x100C` | `0x1008` | `001` | **X** | | **X** | | | | Vizinho do `1008` |
| 5 | `R 0x1010` | `0x1010` | `010` | | **X** | | | **X** | | C2: `[1010]` |
| 6 | `R 0x1000` | `0x1000` | `000` | **X** | | | | | | Temporal |
| 7 | `W 0x1004` | `0x1000` | `000` | **X** | | **X*** | | | | `1000` fica `*` |
| 8 | `R 0x2000` | `0x2000` | `000` | | **X** | | | **X** | | C0: `[1000*], [2000]` |
| 9 | `R 0x2004` | `0x2000` | `000` | **X** | | **X** | | | | C0: `[1000*], [2000]` |
| 10 | `W 0x2008` | `0x2008` | `001` | | **X** | | | **X** | | C1: `[1008*], [2008*]` |
| 11 | `R 0x1008` | `0x1008` | `001` | **X** | | | | | | C1: `[2008*], [1008*]` |
| 12 | `R 0x100C` | `0x1008` | `001` | **X** | | **X*** | | | | C1: `[2008*], [1008*]` |
| 13 | `R 0x3000` | `0x3000` | `000` | | **X** | | | **X** | | **3-way cabe 3!** C0: `[1000*], [2000], [3000]` (sem WB!) |
| 14 | `W 0x3004` | `0x3000` | `000` | **X** | | **X** | | | | `3000` fica `*` |
| 15 | `R 0x3008` | `0x3008` | `001` | | **X** | | | **X** | | C1: `[2008*], [1008*], [3008]` **--- Fim do corte 1–15 ---** |
| 16 | `R 0x1000` | `0x1000` | `000` | **X** | | | | | | C0: `[2000], [3000*], [1000*]` |
| 17 | `W 0x1004` | `0x1000` | `000` | **X** | | **X*** | | | | C0: `[2000], [3000*], [1000*]` |
| 18 | `R 0x4000` | `0x4000` | `000` | | **X** | | | **X** | | Expulsa `[2000]` (limpo!). C0: `[3000*], [1000*], [4000]` |
| 19 | `R 0x4004` | `0x4000` | `000` | **X** | | **X** | | | | C0: `[3000*], [1000*], [4000]` |
| 20 | `R 0x1008` | `0x1008` | `001` | **X** | | | | | | C1: `[2008*], [3008], [1008*]` |
| 21 | `W 0x5000` | `0x5000` | `000` | | **X** | | **X** | **X** | **X** | 🔥 Expulsa `[3000*]` $\rightarrow$ **WRITE-BACK!** C0: `[1000*], [4000], [5000*]` |
| 22 | `R 0x5004` | `0x5000` | `000` | **X** | | **X** | | | | C0: `[1000*], [4000], [5000*]` |
| 23 | `R 0x5008` | `0x5008` | `001` | | **X** | | **X** | **X** | **X** | 🔥 Expulsa `[2008*]` $\rightarrow$ **WRITE-BACK!** C1: `[3008], [1008*], [5008]` |
| 24 | `W 0x500C` | `0x5008` | `001` | **X** | | **X** | | | | `5008` fica `*` |
| 25 | `R 0x5010` | `0x5010` | `010` | | **X** | | | **X** | | C2: `[1010], [5010]` |
| 26 | `R 0x1000` | `0x1000` | `000` | **X** | | | | | | C0: `[4000], [5000*], [1000*]` |
| 27 | `R 0x1004` | `0x1000` | `000` | **X** | | **X*** | | | | C0: `[4000], [5000*], [1000*]` |
| 28 | `W 0x2000` | `0x2000` | `000` | | **X** | | | **X** | | Expulsa `[4000]` (limpo!). C0: `[5000*], [1000*], [2000*]` |
| 29 | `R 0x2004` | `0x2000` | `000` | **X** | | **X** | | | | C0: `[5000*], [1000*], [2000*]` |
| 30 | `R 0x1008` | `0x1008` | `001` | **X** | | | | | | C1: `[3008], [5008*], [1008*]` |

---

## Questão 2 (3,0 pts) — Simulação de TLB (4 entradas, LRU) + Tabela de Páginas

**Dados:** Endereço virtual = 16 bits | Página = 256 bytes ($2^8 \implies$ **8 bits de deslocamento** = 2 dígitos hexa finais; **8 bits de NPV** = 2 dígitos hexa iniciais!) | Memória física = 4 KB | TLB: 4 entradas, totalmente associativa, **LRU**.

**Estado Inicial da TLB** *(topo `0x02` = LRU / mais antigo $\rightarrow$ base `0x09` = MRU)*:  
`[0x02→0x05, 0x04→0x0A, 0x07→0x01, 0x09→0x0C]`

**Tabela de Páginas (válidas vs inválidas):**
- **Válidas (`V = 1`):** `0x00, 0x01, 0x02, 0x04, 0x05, 0x07, 0x08, 0x09, 0x0B`
- **Inválidas (`V = 0` $\rightarrow$ Page Fault!):** `0x03, 0x06, 0x0A`

**Simulação Rigorosa com LRU Verdadeiro:**

| # | End. Virtual | NPV | Desloc. | Page Fault | TLB Hit | Estado da TLB após acesso (LRU $\rightarrow$ MRU) |
| :-: | :--- | :---: | :---: | :-: | :-: | :--- |
| 1 | `0x0245` | `0x02` | `0x45` | | **X** | `[0x04, 0x07, 0x09, 0x02]` *(Hit move `0x02` para MRU!)* |
| 2 | `0x05A2` | `0x05` | `0xA2` | | | `[0x07, 0x09, 0x02, 0x05]` *(Miss tira `0x04`)* |
| 3 | `0x09B1` | `0x09` | `0xB1` | | **X** | `[0x07, 0x02, 0x05, 0x09]` *(Hit move `0x09` para MRU!)* |
| 4 | `0x03C8` | `0x03` | `0xC8` | **X** | | `[0x02, 0x05, 0x09, 0x03]` *(V=0 $\rightarrow$ PF! Carrega e tira `0x07`)* |
| 5 | `0x07D4` | `0x07` | `0xD4` | | *(Miss!)* | `[0x05, 0x09, 0x03, 0x07]` *(Miss: `0x07` saiu no #4! Tira `0x02`)* |
| 6 | `0x08A0` | `0x08` | `0xA0` | | | `[0x09, 0x03, 0x07, 0x08]` *(Miss tira `0x05`)* |
| 7 | `0x0248` | `0x02` | `0x48` | | | `[0x03, 0x07, 0x08, 0x02]` *(Miss tira `0x09`)* |
| 8 | `0x0A10` | `0x0A` | `0x10` | **X** | | `[0x07, 0x08, 0x02, 0x0A]` *(V=0 $\rightarrow$ PF! Tira `0x03`)* |
| 9 | `0x05C0` | `0x05` | `0xC0` | | | `[0x08, 0x02, 0x0A, 0x05]` *(Miss tira `0x07`)* |
| 10 | `0x01F2` | `0x01` | `0xF2` | | | `[0x02, 0x0A, 0x05, 0x01]` *(Miss tira `0x08`)* |

> ⚠️ **Atenção ao comparar com a foto `prova3-2026/03-02.jpg`:**  
> Na folha escaneada, o aluno marcou `TLB Hit` no acesso #5 (`0x07D4`), porque no rascunho dele (`03-03.jpg`) ele acabou simulando **FIFO** (removeu `0x02` no acesso #2 mesmo após o hit no #1!). Com **LRU verdadeiro** (conforme pede o item *e* do enunciado), o hit no #1 renova `0x02`, então o #2 expulsa `0x04` e o #4 expulsa `0x07`, fazendo o #5 ser **TLB Miss**. Em prova, sempre mostre sua fila LRU passo a passo na folha auxiliar!
