# Resumo 05: Hierarquia de Memória — Cache, Desempenho e Memória Virtual (Tópico 5)

> **Guia direto ao ponto para a Prova 3 (ELC1079 — Prof. Mateus Beck Rutzig)**  
> Alinhado 100% aos 83 slides do Tópico 5 e às **3 provas anteriores (2023, 2024 e 2026)**.

---

## Mapa da Prova 3 (O que realmente cai!)

Analisando as provas de 2023, 2024 e 2026, **100% da prova** sai de apenas **5 blocos de habilidade**:

| # | Bloco | Peso típico | Onde caiu |
| :-: | :--- | :---: | :--- |
| **1** | **Simulação de Cache passo a passo** (tabela Miss/Hit/Loc.Esp./WB/MP) | **3,0 a 7,0 pts** | 2023 Q2, 2024 Q2, 2026 Q1 |
| **2** | **Cálculo de CPI com Cache** (Write-Through, Write-Back, L2) | **2,0 a 3,0 pts** | 2023 Q1, 2024 Q1 |
| **3** | **Anatomia de Endereço da Cache** (bits de Tag, Índice, MUX, Byte Offset) | **1,0 pt** | 2024 Q3 |
| **4** | **Cálculos de Memória Virtual** (total de páginas, bits NPV/NPMP/Deslocamento) | **1,5 pts** | 2023 Q3 |
| **5** | **Simulação de TLB + Tabela de Páginas + Page Fault** (e teoria) | **1,5 a 3,0 pts** | 2023 Q4, 2024 Q4/Q5, 2026 Q2 |

> **Regra de ouro:** Se você dominar a **Simulação de Cache** + **TLB/Memória Virtual** + **Fórmula de CPI**, você garante praticamente a prova inteira com tranquilidade.

---

## Bloco 1: Fundamentos Rápidos (Teoria que sustenta tudo)

### 1.1 Pirâmide da Hierarquia de Memória
- **Topo (perto da CPU):** Registradores $\rightarrow$ Cache L1 (SRAM) $\rightarrow$ Cache L2/L3 (SRAM) $\rightarrow$ Memória Principal (DRAM) $\rightarrow$ Memória Secundária (SSD/HD).
- **Subindo na pirâmide:** menor tempo de acesso, menor capacidade, maior custo por bit.
- **SRAM (Cache):** estática, **não precisa de refresh**, 6 a 8 transistores/bit, rápida e cara.
- **DRAM (RAM):** dinâmica, carga em capacitor, **precisa de refresh** periódico (ms), 1 transistor/bit, densa e barata.

### 1.2 Princípio da Localidade (CAI EM TODA SIMULAÇÃO!)
- **Localidade Temporal:** se acessou um endereço agora, provavelmente vai acessar **esse mesmo endereço** de novo em breve (ex.: loops, variáveis).
  - *Como o hardware explora:* mantendo os blocos mais recentemente usados na cache (política **LRU** e maior associatividade).
- **Localidade Espacial:** se acessou o endereço $X$, provavelmente vai acessar os **endereços vizinhos** ($X+4, X+8\dots$) em breve (ex.: `PC+4`, vetores).
  - *Como o hardware explora:* trazendo **blocos com múltiplas palavras** (2 ou 4 palavras por bloco) a cada miss.

---

## Bloco 2: Anatomia do Endereço da Cache (Receita de Bolo)

No MIPS, endereços são de **32 bits** e cada palavra tem **4 bytes** (endereços múltiplos de 4: `0, 4, 8, 12...`).

Um endereço de memória é fatiado da **direita para a esquerda** assim:

```text
|<-------------- 32 bits --------------->|
+-------------+---------+-------+--------+
|     TAG     |  ÍNDICE |  MUX  | OFFSET |
|  (restante) |  n bits | m bits| 2 bits |
+-------------+---------+-------+--------+
                                   ^ sempre 00 para palavras (byte offset)
```

### Fórmulas Infalíveis (4 passos na ordem!)

Dada uma cache com:
- $C$ = capacidade total em **palavras** (se vier em bytes, divida por 4!)
- $P$ = **palavras por bloco**
- $A$ = **associatividade** ($A = 1$ no Mapeamento Direto; $A = 2$ em 2-way; $A = 4$ em 4-way; $A = N_{\text{blocos}}$ na Totalmente Associativa)

1. **Byte Offset (sempre fixo no MIPS):**
   $$\text{bits}_{\text{offset}} = \mathbf{2\text{ bits}}$$
   *(Na prova, o professor costuma avisar: "despreze os 2 bits menos significativos". Sobram $32 - 2 = 30$ bits!)*

2. **MUX (Seleção de Palavra dentro do Bloco):**
   $$m = \log_2(P)$$
   - 1 palavra/bloco $\rightarrow m = 0$ bits
   - 2 palavras/bloco $\rightarrow m = 1$ bit
   - 4 palavras/bloco $\rightarrow m = 2$ bits

3. **Número de Blocos e Conjuntos (Índice):**
   $$N_{\text{blocos}} = \frac{C}{P}, \qquad N_{\text{conjuntos}} = \frac{N_{\text{blocos}}}{A}, \qquad n = \lceil \log_2(N_{\text{conjuntos}}) \rceil$$
   - Se for **Totalmente Associativa** ($N_{\text{conjuntos}} = 1$): **$n = 0$ bits** (não existe índice!).
   - *Atenção (Prova 2026 Q1-B!):* Se $N_{\text{conjuntos}} = 5$ (cache de 30 palavras, 3-way, 2 pal/bloco $\rightarrow 15$ blocos $\rightarrow 5$ conjuntos), precisamos de $\lceil \log_2(5) \rceil = \mathbf{3\text{ bits}}$ para endereçar os conjuntos `000` a `100`!

4. **TAG (o que sobra à esquerda):**
   $$\text{bits}_{\text{tag}} = 32 - 2 - m - n = 30 - m - n$$

### Tamanho Total da Cache em Bits (Overhead — Slide 32/33)
$$\text{Total de bits} = N_{\text{blocos}} \times \big(\underbrace{1}_{\text{Válido}} + \underbrace{\text{bits}_{\text{tag}}}_{\text{Tag}} + \underbrace{P \times 32}_{\text{Dados em bits}}\big)$$
*(Se tiver bit `modified` de Write-Back, some +1 bit por bloco se pedido.)*

---

## Bloco 3: Receita de Bolo para Simulação de Cache (Vale até 7,0 pts!)

Siga **sempre** estes 5 passos mecânicos — zero chance de errar:

### Passo 1 — Descubra o formato da cache ANTES de olhar os endereços
Calcule e desenhe na folha auxiliar:
- $N_{\text{blocos}} = C / P$
- $N_{\text{conjuntos}} = N_{\text{blocos}} / A$ (quantas **linhas** sua tabela terá: `0, 1, 2...`)
- Quantas **colunas (vias)** por conjunto = $A$
- Quantas **palavras** dentro de cada bloco = $P$ (ex.: `D0, D1, D2, D3`)
- Anote no topo da folha:
  - **Substituição:** `LRU` (sai o usado há mais tempo — **HIT atualiza o uso!**) ou `FIFO` (sai o que entrou primeiro — **HIT NÃO muda a fila!**)
  - **Escrita:** `Write-Through` ou `Write-Back` (com bit `M = modified`)

### Passo 2 — Converta cada endereço para **Bloco + Conjunto + Palavra**
Dois jeitos fáceis (escolha o mais rápido para você!):

- **Jeito Binário (ótimo para hexa e decimal):**
  1. Escreva o endereço em binário.
  2. Corte fora os **2 últimos bits** (`00` — byte offset).
  3. Os próximos **$m$ bits** da direita são o **MUX** (qual `D0..D3` dentro do bloco).
  4. Os próximos **$n$ bits** são o **Índice (Conjunto)**.
  5. Tudo à esquerda é a **Tag**.

- **Jeito Matemático (relâmpago para decimal!):**
  - Tamanho do bloco em bytes = $B = P \times 4$ (ex.: 2 pal/bloco $\rightarrow B = 8$ bytes; 4 pal/bloco $\rightarrow B = 16$ bytes).
  - **Início do bloco** = maior múltiplo de $B$ menor ou igual ao endereço!
    - Ex. ($B=16$, 4 pal/bloco): `Mem[52]` está no bloco `[48, 52, 56, 60]`! `Mem[124]` está no bloco `[112, 116, 120, 124]`!
    - Ex. ($B=8$, 2 pal/bloco): `Mem[132]` está no bloco `[128, 132]`! `Mem[28]` está no bloco `[24, 28]`!
  - **Número do bloco** = $\lfloor \text{End} / B \rfloor$.
  - **Conjunto (Índice)** = $(\text{Nº do bloco}) \bmod N_{\text{conjuntos}}$ *(quando $N_{\text{conjuntos}}$ é potência de 2; para $N_{\text{conjuntos}}=5$ da Prova 2026, corte os 3 bits do índice!)*.

### Passo 3 — Como preencher CADA coluna da tabela da prova

| Coluna | Quando marcar `X`? |
| :--- | :--- |
| **Miss?** | O bloco **NÃO** está em nenhuma via do conjunto. |
| **Hit?** | O bloco **JÁ** está em alguma via do conjunto. |
| **Hit por Loc. Esp.?** | Ocorreu **Hit** em uma palavra que **NÃO foi a palavra que gerou o miss** que trouxe o bloco para a cache (ou seja, veio de carona como vizinha!). <br>⚠️ *Atenção:* se você acessar novamente a **própria** palavra que causou o miss original (ex.: `E[32]` depois de `E[32]`), é **Hit temporal** — **NÃO** marque `Loc. Esp.`! *(Veja nota nas provas comentadas sobre 2º acesso a uma palavra vizinha.)* |
| **Leitura M.P.?** | **SEMPRE que der MISS** (tanto em Leitura quanto em Escrita — política *write-allocate* usada pelo professor: em miss de escrita, primeiro traz o bloco da MP para a cache!). |
| **Escrita M.P.?** | • **Se Write-Through:** marca `X` em **TODAS as Escritas (`E`/`W`)**, seja Miss ou Hit! Nunca marca em Leitura.<br>• **Se Write-Back:** **NÃO** marca na hora da escrita! Só marca `X` (e também marca **Write back?**) no futuro, quando um **MISS** precisar **expulsar (substituir)** um bloco vítima cujo bit **`modified = 1`**! |
| **Write back?** *(se houver a coluna)* | Somente no **Write-Back**, no exato acesso (de Leitura **ou** Escrita) que deu **MISS** e expulsou um bloco vítima que estava com **`modified = 1`**. (Nesse acesso, marca `Miss`, `Write back`, `Leitura M.P.` e `Escrita M.P.`!) |

### Passo 4 — Diferença Crucial: LRU vs FIFO
- **FIFO (Prova 2024 Q2):** pense numa **fila de banco**. Só importa quem **entrou primeiro** no conjunto. Dar HIT em um bloco **NÃO** muda sua posição na fila!
- **LRU (Provas 2023 Q2 e 2026 Q1):** pense numa **pilha de pratos**. Toda vez que um bloco sofre **HIT** (ou entra por MISS), ele vai para o topo (**mais recente**). Na hora de expulsar, sai o bloco que está há **mais tempo sem ser tocado**.

---

## Bloco 4: Fórmulas de Desempenho — CPI com Cache (Slides 37–43 e 57)

A fórmula-mãe do Prof. Mateus é:

$$\text{CPI}_{\text{sistema}} = \text{CPI}_{\text{processador}} + \text{CPI}_{\text{\$I}} + \text{CPI}_{\text{\$D}}$$

Onde:
- **Stalls da Cache de Instruções ($\text{\$I}$):** toda instrução (100% = $1.0$) busca na $\text{\$I}$:
  $$\text{CPI}_{\text{\$I}} = 1 \times \text{TaxaMiss}_{\text{\$I}} \times \text{Penalidade}$$
  *(Lembre: se a questão der **Taxa de Hit** = 92%, então $\text{TaxaMiss} = 1 - 0{,}92 = 0{,}08$!)*

- **Stalls da Cache de Dados ($\text{\$D}$):** depende da política de escrita!

  1. **Sem política de escrita (ou somente leitura / Slide 43):**
     $$\text{CPI}_{\text{\$D}} = f_{\text{mem}} \times \text{TaxaMiss}_{\text{\$D}} \times \text{Penalidade}$$
     onde $f_{\text{mem}} = f_{\text{LW}} + f_{\text{SW}}$.

  2. **Write-Through (CAIU EM 2023 Q1 E 2024 Q1!):**
     $$\text{CPI}_{\text{\$D}} = \underbrace{f_{\text{mem}} \times \text{TaxaMiss}_{\text{\$D}} \times \text{Penalidade}}_{\text{buscar bloco em misses (LW + SW)}} + \underbrace{f_{\text{SW}} \times \text{Penalidade}}_{\text{TODO SW escreve na MP!}}$$
     > **Dica de ouro (Prova 2023 Q1):** Se o enunciado disser apenas *"40% das instruções acessam a cache de dados"* sem separar LW e SW, adote **50% LW e 50% SW** ($f_{\text{SW}} = 0{,}20$) e escreva explicitamente essa hipótese na prova!

  3. **Write-Back (sem bit modified — Slide 41):** todo miss na $\text{\$D}$ substitui e escreve na MP:
     $$\text{CPI}_{\text{\$D}} = \underbrace{f_{\text{mem}} \times \text{TaxaMiss}_{\text{\$D}} \times \text{Penalidade}}_{\text{buscar bloco novo}} + \underbrace{f_{\text{mem}} \times \text{TaxaMiss}_{\text{\$D}} \times \text{Penalidade}}_{\text{escrever bloco vítima na MP}}$$

  4. **Write-Back COM bit modified ($\alpha$ = fração de blocos modificados — Slide 42):**
     $$\text{CPI}_{\text{\$D}} = f_{\text{mem}} \times \text{TaxaMiss}_{\text{\$D}} \times \text{Penalidade} + \alpha \cdot \big(f_{\text{mem}} \times \text{TaxaMiss}_{\text{\$D}} \times \text{Penalidade}\big)$$

  5. **Cache Multinível (L1 + L2 — Slide 57):**
     $$\text{CPI}_{\text{total}} = \text{CPI}_{\text{base}} + \text{TaxaMiss}_{\text{L1}} \times \text{Pen}_{\text{L2}} + \text{TaxaMiss}_{\text{L2,global}} \times \text{Pen}_{\text{MP}}$$
     *(Converta tempos em ns para ciclos: $\text{Ciclos} = \text{Tempo} \times f_{\text{clock}}$. Ex.: $100\text{ ns} \times 4\text{ GHz} = 400\text{ ciclos}$; $5\text{ ns} \times 4\text{ GHz} = 20\text{ ciclos}$.)*

---

## Bloco 5: Memória Virtual — Cálculos, Tabela de Páginas e TLB

### 5.1 Tradução de Endereços (Slide 71)
```text
Endereço Virtual: [ Nº da Página Virtual (NPV)  | Deslocamento (Offset) ]
                               │                         │ (NÃO MUDA!)
                    (TLB ou Tabela de Páginas)           │
                               ▼                         ▼
Endereço Físico:  [ Nº da Moldura na RAM (NPMP) | Deslocamento (Offset) ]
```

### 5.2 Tabela de Potências de 2 (DECORE ESSAS 5!)
| Prefixo | Potência | Valor exato |
| :---: | :---: | :--- |
| **KB** | $2^{10}$ | 1.024 bytes |
| **MB** | $2^{20}$ | 1.048.576 bytes |
| **GB** | $2^{30}$ | 1.073.741.824 bytes |
| **TB** | $2^{40}$ | $1024\text{ GB}$ |

**Truque das potências (faz a Q3 de 2023 em 30 segundos!):**
Em vez de multiplicar bilhões, **some e subtraia expoentes**!
- $16\text{ KB} = 2^4 \times 2^{10} = 2^{14}$ bytes $\implies$ **14 bits de deslocamento**.
- $128\text{ GB} = 2^7 \times 2^{30} = 2^{37}$ bytes.
- Total de páginas = $2^{37} / 2^{14} = 2^{37-14} = 2^{23} = 8.388.608$ páginas $\implies$ **23 bits de página**.
- $64\text{ GB}$ físicos = $2^6 \times 2^{30} = 2^{36}$ bytes $\implies 2^{36}/2^{14} = 2^{22} = 4.194.304$ páginas $\implies$ **22 bits de página física**.

> **Truque Hexadecimal (Prova 2026 Q2!):**  
> Cada dígito hexa = **4 bits**.  
> Se a página tem **256 bytes** ($2^8$ bytes = **8 bits de deslocamento**), os **2 últimos dígitos hexa** são o deslocamento e os **2 primeiros dígitos hexa** são o NPV!  
> Ex.: `0x0245` $\rightarrow$ **NPV = `0x02`**, **Deslocamento = `0x45`**. Instantâneo!

### 5.3 Fluxo Completo de um Acesso em Memória Virtual (TLB + Tabela + RAM + Disco)

Quando a CPU gera um endereço virtual `(NPV, Deslocamento)`:

1. **Consulta a TLB** (cache de traduções em hardware, totalmente associativa, Tag = NPV):
   - **TLB HIT:** pega o `NPMP` direto na TLB!
     - ❌ **Não** acessa a RAM para ler a Tabela de Páginas.
     - ✅ **Acessa a RAM 1 vez** para ler/escrever o **dado** usando `(NPMP, Deslocamento)`.
   - **TLB MISS:** precisa consultar a **Tabela de Páginas** (que fica na **RAM**!).
     - ✅ **Acessa a RAM (1º acesso)** para consultar a entrada do `NPV` na Tabela de Páginas.
     - Verifica o **bit Válido (`V`)**:
       - **`V = 1` (Page Hit):** a página está na RAM na moldura `NPMP`! Atualiza a TLB (via LRU) e ✅ **acessa a RAM (2º acesso)** para buscar o **dado**.
       - **`V = 0` (PAGE FAULT!):** a página **NÃO** está na RAM (está no Disco/SSD)!

2. **Passos do Tratamento de um Page Fault (CAI NA TEORIA — Prova 2023 Q4c!):**
   1. A MMU detecta `V = 0` e dispara uma **exceção (interrupção)** para o **Sistema Operacional (SO)**, informando qual NPV causou o fault.
   2. O SO verifica se há moldura livre na RAM. Se a RAM estiver cheia, o SO escolhe uma **página vítima** (algoritmo em software, ex.: LRU) e, se ela estiver modificada (`dirty/modified = 1`, política **Write-Back** obrigatória!), grava-a de volta no **Disco** e marca `V = 0` na sua entrada da Tabela de Páginas.
   3. O SO localiza a página faltante no **Disco (memória secundária)** e copia-a para a moldura na **RAM**.
   4. O SO atualiza a **Tabela de Páginas** com o novo `NPMP` e seta **`V = 1`** (e atualiza a TLB).
   5. O SO devolve o controle ao processo e a **instrução é reiniciada** — agora acessando o dado na RAM com sucesso!

### 5.4 Perguntas Teóricas Clássicas (Prova 2023 Q4 & Slides 78–81)
- **Qual a função e o objetivo da TLB?**  
  É uma pequena cache em hardware (totalmente associativa) que armazena as traduções `NPV -> NPMP` mais recentes. Seu objetivo é **evitar o acesso extra à RAM** para consultar a Tabela de Páginas, eliminando o overhead de 2 acessos à memória principal por operação.
- **Qual a função da Tabela de Páginas?**  
  Estrutura armazenada na RAM (no espaço do SO, uma por processo) indexada pelo `NPV` que mapeia cada página virtual para sua moldura física (`NPMP`) na RAM, além de guardar o **bit de validade** (se está na RAM ou no disco) e bits de proteção/modificação.
- **Troca de contexto (P1 $\rightarrow$ P2) na TLB (Slide 80):**  
  1. **Solução 1:** Invalidar (dar flush em) todas as entradas da TLB.  
  2. **Solução 2:** Adicionar um campo **ID do Processo (ASID/PID)** à TLB para evitar invalidação.
- **Proteção de memória (Slide 81):**  
  Modos **User** e **Kernel**, Tabela de Páginas no espaço do SO, e modificação da Tabela de Páginas/TLB permitida **somente em modo Kernel**.
