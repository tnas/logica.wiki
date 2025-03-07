# Equivalências Lógicas

- Um passo importante na resolução de muitos problemas é a substituição de uma afirmação por outra com o mesmo valor de verdade. 

- O conceito de equivalência de proposições lógicas é análogo ao conceito de equivalência algébrica: duas expressões algébricas são equivalentes quando têm o mesmo valor para qualquer atribuição de suas variáveis.  

    - As expressões $(x + 1)^2$ e $(x^2 + 2x + 1)$ são equivalentes porque têm o mesmo valor para toda atribuição real a *x*.
  
    - As expressões $x^2$ e $x + 2$ não são equivalentes porque, apesar de terem o mesmo valor para algumas atribuições de *x* ($x = -1$ ou $x = 2$), isso não ocorre sempre (por exemplo, quando $x = 0$).  

- Nesta seção, vamos estudar como determinar se duas proposições compostas têm <ins>sempre</ins> o mesmo valor de verdade.

***

- Primeiro, vamos categorizar os tipos de expressões compostas:  

    - Uma **tautologia** é uma expressão <ins>sempre verdadeira</ins>, independentemente do valor de verdade das variáveis que nela aparecem. 
 
    - Uma **contradição** é uma expressão <ins>sempre falsa</ins>, independentemente do valor de verdade das variáveis que nela aparecem. 
 
    - Uma **contingência** é uma expressão que não é nem uma tautologia, nem uma contradição.  

- **Exemplo:** A tabela da verdade abaixo mostra que (*p* $\land \neg$*p*) é uma contradição, enquanto a expressão (*p* $\lor \neg$*p*) é uma tautologia.

| *p* | $\neg$*p* | *p* $\land \neg$*p* | *p* $\lor \neg$*p*
| :--- | :--- | :--- | :--- |
| V | F | F | V |
| F | V | F | V |

***

- Duas proposicoes compostas *p* e *q* sao **logicamente equivalentes** se *p* $\iff$ *q* e uma tautologia. 

    - A notacao *p* $\equiv$ *q* denota que *p* e *q* sao logicamente equivalentes. 

- Uma maneira de determinar se *p* $\equiv$ *q* é usando tabelas da verdade. 

- **Exemplo 1:** Mostre que *p* $\implies$ *q* e $\neg$*p* $\lor$ *q* são logicamente equivalentes. 

    - **Solucão.** Tabela da verdade para *p* $\implies$ *q* e $\neg$*p* $\lor$ *q*:

| *p* | *q* | $\neg$*p* | $\neg$*p* $\lor$ *q* | *p* $\implies$ *q*
| :--- | :--- | :--- | :--- | :--- |
| V | V | F | V | V 
| V | F | F | F | F
| F | V | V | V | V
| F | F | V | V | V

Como a coluna correspondente a *p* $\implies$ *q* e a coluna correspondente a $\neg$*p* $\lor$ *q* possuem sempre o mesmo valor de verdade, 
(*p* $\implies$ *q*) $\iff$ ($\neg$*p* $\lor$ *q*) é uma tautologia.

Logo, (*p* $\implies$ *q*) $\equiv$ ($\neg$*p* $\lor$ *q*). $\blacksquare$

***

- **Exemplo 2:** Mostre que $\neg (p \lor q)$ e $\neg p \land \neg q$ são logicamente equivalentes.  

    **Solução:** Tabela da verdade para $\neg (p \lor q)$ e $\neg p \land \neg q$:
  
| $p$ | $q$ | $p \lor q$ | $\neg(p \lor q)$ | $\neg p$ | $\neg q$ | $\neg p \land \neg q$
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| V | V | V | **F** | F | F | **F** 
| V | F | V | **F** | F | V | **F**
| F | V | V | **F** | V | F | **F**
| F | F | F | **V** | V | V | **V**

Uma vez que a coluna correspondente a $\neg(p \lor q)$ e a coluna correspondente a $\neg p \land \neg q$ possuem sempre o mesmo valor de verdade, 
$\neg(p \lor q) \iff \neg p \land \neg q$ é uma tautologia.

Logo, $\neg(p \lor q) \equiv \neg p \land \neg q$. $\blacksquare$

A equivalência que demonstramos é uma das **Leis de De Morgan**.

| Leis de De Morgan |
| :---: |
| $\neg(p \lor q) \equiv \neg p \land \neg q$ |
| $\neg(p \land q) \equiv \neg p \lor \neg q$ |

***

- **Exemplo 3:** Mostre que $p \lor (q \land r)$ e $(p \lor q) \land (p \lor r)$ são logicamente equivalentes.

    - **Solução.** Tabela da verdade para $p \lor (q \land r)$ e $(p \lor q) \land (p \lor r)$:

| $p$ | $q$ | $r$ | $q \land r$ | $p \lor (q \land r)$ | $p \lor q$ | $p \lor r$ | $(p \lor q) \land (p \lor r)$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| V | V | V | V | **V** | V | V | **V** |
| V | V | V | F | **V** | V | V | **V** | 
| V | F | V | F | **V** | V | V | **V** |
| V | F | F | F | **V** | V | V | **V** |
| F | V | V | V | **V** | V | V | **V** |
| F | V | F | F | **F** | V | F | **F** |
| F | F | V | F | **F** | F | V | **F** |
| F | F | F | F | **F** | F | F | **F** |

Como as colunas correspondentes a $p \lor (q \land r)$ e $(p \lor q) \land (p \lor r)$ possuem sempre o mesmo valor de verdade,
$p \lor (q \land r) \equiv (p \lor q) \land (p \lor r). \blacksquare$ 

A equivalência que demonstramos é a **lei da distributividade da disjunção sobre a conjunção**.

***

- **Exemplo 4:** Em um exemplo anterior, traduzimos a seguinte sentença em linguagem natural:  

    *Você não pode andar na montanha-russa se você tiver menos que 1,50m de altura, a menos que você tenha mais de 16 anos.*  

    de duas formas distintas:  
    - $r \rightarrow (q \rightarrow s)$ ou $(r \land \neg s) \rightarrow \neg q$

    onde
    - *q: Você pode andar na montanha-russa* 
    - *r: Você tem menos que 1,50m de altura*  
    - *s: Você tem mais de 16 anos* 

    Mostre que as duas expressões proposicionais dadas como resposta acima são, de fato, equivalentes logicamente.

    **Solução.** Exercício para aluno.

# Pendências
- Adicionar modus ponens e modus tollens
- Adicionar tautologia e contradição

# Introdução

- A **lógica** é o ramo da filosofia, matemática e ciência da computação que trata das **inferências válidas**.

    - A lógica é a base do raciocínio matemático e de todo o raciocínio automatizado.

- Ela estuda a **preservação da verdade** durante uma argumentação.

    - A lógica concerne técnicas que garantem que:

        1. partindo de <ins>hipóteses verdadeiras</ins>,

        2. atinjamos sempre <ins>conclusões também verdadeiras</ins>.

- As regras da lógica dão significado preciso a afirmacões matemáticas.

    - Elas são essenciais na construção de **demonstrações matemáticas**.

***

- A lógica é fundamental em aplicações em Ciência da Computação:

| Aplicações  | Aplicações |
| -------- | --------- |
| 1. projeto de computadores e desenhos de circuitos | 5. demonstração automática de teoremas |Ap
| 2. especificação de sistemas | 6. verificação da correção de programas |
| 3. escrita de programas de computador | 7. processamento de linguagem natural |
| 4. inteligência artificial | 8. ... | 


- A lógica se divide em vários tipos: lógica proposicional, lógica de predicados, lógica de ordem superior, lógicas não-clássicas (como intuicionista e linear), etc.  

- Neste curso, vamos nos concentrar na **lógica proposicional** e na **lógica de predicados**.  

# Proposições

- Uma **proposição** é uma sentença declarativa (ou seja, uma sentença que faz uma afirmação) que pode ser <ins>verdadeira</ins> ou <ins>falsa</ins>, mas <ins>não ambas</ins>.

- **Exemplo 1:** As seguintes sentenças declarativas são proposições:

| Proposição | Verdadeira ou Falsa? |
| ------- | ----------- |
| Curitiba é a capital do Paraná | Verdadeira |
| Paris é capital da Inglaterra | Falsa |
| 1 + 1 = 2 | Verdadeira |
| 2 + 2 $\le$ 3 | Falsa |

- **Exemplo 2:** As seguintes sentenças declarativas <ins>não são proposições</ins>:

| Proposição | É Proposição? |
| ------- | ----------- |
| Que horas são? | Não é uma sentença declarativa |
| Estudem com afinco para a prova | Não é uma sentença declarativa |
| x + 2 = 3 | Não é verdadeira nem falsa, pois _x_ é desconhecido |

***

- Nós usamos letras para denotar **variáveis proposicionais**, ou seja, variáveis que representam proposições: 
<p align=center><em>p, q, r, s, t,</em> ...</p>  

- O **valor de verdade** de uma proposição pode ser:  

    - **verdadeiro**, denotado por V (verdadeiro) ou T (do inglês _true_), ou  

    - **falso**, denotado por F (falso ou, em inglês, _false_).  

- A área da lógica que lida com proposições é chamada de **lógica proposicional** ou **cálculo proposicional**.  

    - A lógica proposicional foi formalizada pela primeira vez pelo filósofo grego Aristóteles no século IV a.C.

# Proposições Atômicas e Compostas

- **Proposições atômicas** são aquelas que não podem ser expressas em termos de proposições mais simples.  

- **Proposições compostas** podem ser criadas ao se combinarem proposições já existentes.  

    - A combinação de proposições é feita usando **operadores lógicos** ou **conectivos lógicos**, como:  
        - negação (não),
        - conjunção (e),  
        - disjunção (ou),  
        - implicação (implica),  
        - implicação dupla (implica duplamente).

# Conectivos Lógicos e Tabela da Verdade

- Quando nós avaliamos a <ins>verdade</ins> ou <ins>falsidade</ins> de uma proposição, nós atribuímos a ela o rótulo _verdadeiro_ ou _falso_ e esse rótulo é chamado de **valor da verdade**.

- **Tabela da Verdade:** Mecanismo para sumarizar todas as possibilidades de rótulo das proposições atômicas e de suas composições por conectivos lógicos.

| P | Q | P _conectivo lógico_ Q |
| :----------------: | :----------------: | :-----------------: |
| F | F | Resultado de F _conectivo lógico_ F |
| F | V | Resultado de F _conectivo lógico_ V |
| V | F | Resultado de V _conectivo lógico_ F |
| V | V | Resultado de V _conectivo lógico_ V |

***

## Negação

- A **negação** de uma proposição _p_, denotada por ¬p (ou também $\overline{p}$, ∼p, !p), é a afirmação: 
 
    - *"Não é o caso de que p."*

    - Lê-se a proposição ¬p como *"não p"*.  

    - O valor de verdade de ¬p é o oposto do valor de verdade de *p*.  

- **Tabela da verdade** para a negação ¬p de uma proposição *p*:

| P | ¬P |
| -- | -- |
| V | F |
| F | V |

***

- **Exemplo 1:** Seja a proposição *p*: “O computador do Srinivasa roda Linux.”  

    - A negação ¬p é: “Não é o caso de que o computador do Srinivasa roda Linux.”  

    - Forma alternativa da negação ¬p: “O computador do Srinivasa não roda Linux.”  


- **Exemplo 2:** Seja a proposição *q*: “Paramahansa tem pelo menos 25 anos.”  

    - A negação ¬q é: “Não é o caso de que Paramahansa tenha pelo menos 25 anos.”  

    - Forma alternativa da negação ¬q: “Paramahansa não tem pelo menos 25 anos.”  

    - Mais uma forma de negação ¬q: “Paramahansa tem menos de 25 anos.”

## Conjunção

- A **conjunção** de duas proposições *p* e *q*, denotada por *p ∧ q*, é a afirmação:  

    - *"p e q".*  

    -A conjunção *p ∧ q* é verdadeira quando ambos *p* e *q* são verdadeiros, e é falsa em caso contrário.  

- **Tabela da verdade** para a conjunção *p ∧ q* de duas proposições *p* e *q*:

| P | Q | P ∧ Q |
| :----: | :----: | :---: |
| F | F | F |
| F | V | F |
| V | F | F |
| V | V | V |

***

- **Exemplo 1:** Sejam as proposições:
  
    - *p*: “Hoje é sábado”,  

    - *q*: “Vou fazer o jantar”.  

    - A conjunção *p ∧ q* é:  “Hoje é sábado e vou fazer o jantar.”  

- Às vezes, em linguagem natural, usamos “mas” para significar conjunção:  

- **Exemplo 2:** A proposição “Hoje chove, mas vou sair” é a conjunção *p ∧ q* das proposições:  

    - *p*: “Hoje chove”

    - *q*: “Hoje vou sair”.

## Disjunção

- A **disjunção** de duas proposições *p* e *q*, denotada por *p ∨ q*, é a afirmação:  

    - *"p ou q".*  

    - A disjunção *p ∨ q* é verdadeira quando ao menos um entre *p* e *q* é verdadeiro, e é falsa em caso contrário.  

- **Tabela da verdade** para a disjunção *p ∨ q* de duas proposições *p* e *q*:

| P | Q | P ∨ Q |
| :----: | :----: | :---: |
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | V |

***

- **Exemplo:** Sejam as proposições: 

    - *p*: “O celular de Paramahansa é azul”,  

    - *q*: “O celular de Paramahansa é novo”.  

    - A disjunção *p ∨ q* é:  “O celular de Paramahansa é azul ou o celular de Paramahansa é novo.”  

    - Alternativamente, *p ∨ q* é: “O celular de Paramahansa é azul ou é novo.”

### Ou inclusivo vs. Ou exclusivo

- A palavra “ou” tem dois significados diferentes em linguagem natural.  

- O conectivo “ou” da disjunção corresponde ao significado de **ou inclusivo**, em que a disjunção é verdadeira <ins>se ao menos uma</ins> das proposições é verdadeira.  

- **Exemplo:** A disjunção *“Você pode se matricular nesta disciplina se tiver cursado Cálculo ou Programação”* significa que podem se matricular na disciplina:  

    - alunos que cursaram apenas Cálculo, 
 
    - alunos que cursaram apenas Programação,  

    - alunos que cursaram ambos Cálculo e Programação.  

        - Esta é uma <ins>disjunção inclusiva</ins>.

***

- O outro significado de “ou” corresponde ao **ou exclusivo**, em que a disjunção é verdadeira se exatamente uma das proposições é verdadeira.  

- **Exemplo:** Se você ler na entrada de um conjunto de salas de cinema:  

    - “O ingresso dá direito a assistir à sessão de *Star Wars* ou à sessão de *O Senhor dos Anéis*.”  

    - Você entende que pode:
  
        - escolher assistir à sessão de *Star Wars*, mas não à de *O Senhor dos Anéis*, 
 
        - escolher assistir à sessão de *O Senhor dos Anéis*, mas não à de *Star Wars*,  

        - mas você não pode assistir a ambas as sessões de *Star Wars* e de *O Senhor dos Anéis*.  

    - Esta é uma <ins>disjunção exclusiva</ins>.

### Ou exclusivo

- O **ou exclusivo** de duas proposições *p* e *q*, denotado por *p ⊕ q*, é a afirmação:  

    - *"ou p ou q".*  

    - O ou exclusivo *p ⊕ q* é verdadeiro quando exatamente um entre *p* e *q* é verdadeiro, e é falso em caso contrário.  

    - É comum ler *p ⊕ q* como *“p xor q”* (do inglês $e\underline{x}clusive$ $\underline{or}$).  

- **Tabela da verdade** para o ou exclusivo *p ⊕ q* de duas proposições *p* e *q*:

| P | Q | P ⊕ Q |
| :----: | :----: | :---: |
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | F |

***

- **Exemplo:** Sejam as proposições

    - *p* : “Eu vou à festa hoje”,  

    - *q* : “Eu vou ficar em casa hoje”.  

    - O ou exclusivo *p* ⊕ *q* é:  “Hoje ou eu vou à festa, ou eu vou ficar em casa.”

## Proposições Condicionais

- Sejam *p* e *q* proposições.  

    - A **afirmação condicional** ou **implicação** *p* → *q* é a afirmação *“se p, então q”*.  

    - A afirmação condicional *p* → *q* é falsa quando *p* é verdadeira e *q* é falsa, e a afirmação é verdadeira em caso contrário.  

- Na afirmação condicional *p* → *q*:

    - *p* é chamada de **hipótese**, **antecedente** ou **premissa**, 

    - *q* é chamada de **conclusão** ou **consequente**.

- **Tabela da verdade** para a proposição condicional *p* → *q* envolvendo duas proposições *p* e *q*:

| P | Q | P → Q |
| :----: | :----: | :---: |
| F | F | V |
| F | V | V |
| V | F | F |
| V | V | F |

- A afirmação condicional *p* → *q* é falsa quando *p* é verdadeira e *q* é falsa, e a afirmação é verdadeira caso contrário.

***

- A implicação *p* → *q* pode ser entendida como uma promessa:  

    - *“Se você me garantir p, eu te garanto q.”*  

- A promessa só é quebrada (ou falsa) quando: 

    - você me garantir *p* e eu não te garantir *q* em troca.  

- A promessa é mantida (ou verdadeira) quando:  

    - você me garante *p* e eu te garanto *q*, ou
  
    - você não me garante *p* (e, neste caso, eu sou livre para te garantir *q* ou não, sem quebrar a promessa).  

        - Dizemos que, neste caso, a implicação é verdadeira **por vacuidade**, pois a premissa é falsa.

***

- **Exemplo 1:** Considere a implicação abaixo.  

    - “Se eu ganhar o prêmio, eu vou dar uma festa.”  

A proposição condicional só é **falsa** no caso em que eu ganho o prêmio e, mesmo assim, não dou uma festa.  

Se eu não ganhar o prêmio, eu posso dar uma festa ou não, sem assim quebrar minha promessa.  

Logo, se eu não ganhar o prêmio, a proposição condicional é **verdadeira por vacuidade**, independentemente de eu dar ou não uma festa.

***

- Na lógica proposicional, o valor de verdade da implicação *p* → *q* só depende do valor de verdade de p e q, e **não de seu significado**.  

    - Ao contrário do uso da implicação em linguagem natural, não existe necessariamente uma noção de “causa e efeito” entre *p* e *q*.  

- A implicação lógica *p* → *q* apenas representa uma noção de **“não-deterioração” da verdade**:

    - *“A conclusão q é no mínimo tão verdadeira quanto a premissa p.”*

    - Note que a implicação só é **falsa** quando “A conclusão q for menos verdadeira que a premissa p”, ou seja, quando p for verdadeiro e q for falso.

***

- **Exemplo 2:** Vamos analisar se as implicações abaixo são verdadeiras ou falsas.  

    - *“Se o sol emite luz, então queijos são laticínios.”*  

        - Proposição **verdadeira**: premissa e conclusão verdadeiras.  

    - *“Se 2 + 2 = 3, o Atlântico é um oceano de Fanta Uva.”*
  
        - Proposição **verdadeira**: premissa e conclusão falsas.  

    - *“Se a semana tem 7 dias, Curitiba é a capital do Brasil.”*
  
        - Proposição **falsa**: premissa verdadeira e conclusão falsa.  

    - *“Se 6 é primo, então águias conseguem voar.”*  

        - Proposição **verdadeira**: premissa falsa e conclusão verdadeira.

### Linguagem Natural

- Implicações aparecem na matemática e na linguagem natural em diversas formas.  

- A afirmação condicional *p* → *q* pode ser expressa como:  
    - “se *p*, então *q*”  
    - “se *p*, *q*”  
    - “*q* se *p*”  
    - “*q* quando *p*”  
    - “*p* é suficiente para *q*”  
    - “*q* é necessário para *p*”  
    - “*q* a menos que ¬*p*”  
    - “*p* implica *q*”  
    - “*p* somente se *q*”  
    - “*q* sempre que *p*”  
    - “*q* segue de *p*”

***

- **Exemplo:** Sejam as proposições:  

    - *p* : “Está fazendo sol.”  

    - *q* : “Eu vou ao clube.”  

- A implicação *p* → *q* pode ser escrita em linguagem natural como:  

    - “Se estiver fazendo sol, eu vou ao clube.” 
 
    - “Estar fazendo sol é condição suficiente para eu ir ao clube.”
  
    - “Eu vou ao clube a menos que não esteja fazendo sol.”  

    - “O fato de eu ir ao clube segue do fato de estar fazendo sol.”
  
    - “Eu vou ao clube sempre que faz sol.”  

    - “Faz sol somente se eu vou ao clube.”

### Conversa, Contrapositiva e Inversa

- Dada uma implicação *p* $\to$ *q*:
  
    - sua **oposta** ou **conversa** é a implicação *q* $\to$ *p*,  

    - sua **contrapositiva** é a implicação $\neg$ *q* $\to$ $\neg$ *p*,
  
    - sua **inversa** é a implicação $\neg$ *p* $\to$ $\neg$ *q*.

- **Exemplo:** Seja a proposição:  

    - *"Bruno vai bem na prova sempre que estuda com afinco."*  

    - Esta implicação pode ser escrita como *p* $\to$ *q*, onde:
  
        - *p* é a proposição *"Bruno estuda com afinco"*, e  

        - *q* é a proposição *"Bruno vai bem na prova"*.  

    - A **conversa** *q* $\to$ *p* é a proposição:  

        - *"Se Bruno foi bem na prova, então ele estudou com afinco."*  

    - A **contrapositiva** $\neg$ *q* $\to \neg$ *p* é a proposição: 
 
        - *"Se Bruno não foi bem na prova, então ele não estudou com afinco."*  

    - A **inversa** $\neg$ *p* $\to \neg$ *q* é a proposição:
  
        - *"Se Bruno não estudou com afinco, então ele não foi bem na prova."*

## Proposições Bicondicionais

- A **afirmação bicondicional** ou **implicação dupla** de duas proposições *p* $\leftrightarrow$ *q* é a afirmação: 
 
    - *"p se, e somente se, q."*  

    - A afirmação bicondicional *p* $\leftrightarrow$ *q* é verdadeira quando *p* e *q* têm o mesmo valor de verdade, e é falsa em caso contrário.  

- Em linguagem natural, é comum expressar *p* $\leftrightarrow$ *q* como:  

    - *"p é necessário e suficiente para q."*

    - *"p sse q."* (Note que usamos “sse” com dois “s”.) (Em inglês, usa-se “iff” com dois “f”.)

***

- **Tabela da verdade** para a implicação dupla *p* $\leftrightarrow$ *q* entre duas proposições *p* e *q*:

p | q | p $\leftrightarrow$ q
-- | -- | --
V | V | V
V | F | F
F | V | F
F | F | V

- A proposição bicondicional *p* $\leftrightarrow$ *q* é verdadeira sempre que ambos *p* $\to$ *q* e *q* $\to$ *p* são verdadeiros, e ela é falsa em caso contrário.

# Tabela da Verdade de Proposições Compostas

- Nós introduzimos a negação e os conectivos lógicos de disjunção, conjunção, ou exclusivo, implicação e implicação dupla.  

- Nós podemos usar esses operadores para expressar proposições cada vez mais complexas.  

- Para determinar o valor de verdade de proposições compostas, podemos usar **tabelas da verdade**.

- **Exemplo:** Tabela da verdade para a expressão (*p* $\vee \neg$ *q*) $\to$ (*p* $\wedge$ *q*):

p | q | ¬q | p ∨ ¬q | p ∧ q | (p ∨ ¬q) → (p ∧ q)
:--: | :--: | :--: | :--: | :--: | :--: 
V | V | F | V | V | V
V | F | V | V | F | F
F | V | F | F | F | V
F | F | V | V | F | F

# Precedência de Operadores Lógicos

- Note que a aritmética básica adota a seguinte precedência de operadores: a exponenciação tem precedência sobre a multiplicação, que tem precedência  
sobre a soma. Por exemplo:  

    - 5 + 4 × 3² = 5 + (4 × (3²)) = 5 + (4 × 9) = 5 + 36 = 41.  

- Da mesma forma, em uma proposição composta, a ordem de avaliação dos operadores é:  

1) Negação: ¬  
2) Conjunção: ∧  
3) Disjunção: ∨  
4) Implicação: →  
5) Implicação dupla: ↔  

- Exemplos:  

1. p ∨ ¬q ∧ r equivale a p ∨ ((¬q) ∧ r).  
2. p → q ∨ r equivale a p → (q ∨ r).  
3. ¬p ∨ q ↔ p → q equivale a ((¬p) ∨ q) ↔ (p → q).  

# Operadores Lógicos bit-a-bit

- Computadores representam informação usando **bits**, que são dígitos binários 0 ou 1.  

    - O bit 1 representa V (verdadeiro), e o bit 0 representa F (falso).  

- Conectivos lógicos podem ser utilizados para operar sobre **variáveis booleanas**, cujos valores são bits.

    - A conjunção é chamada de **AND**, a disjunção é chamada de **OR**, e o "ou exclusivo" é chamado de **XOR** (*exclusive or*).  

- **Tabela-verdade** para os operadores AND, OR e XOR.
  
x | y | x AND y | x OR y | x XOR y  
:--: | :--: | :--: | :--: | :--: 
0 | 0 | 0 | 0 | 0 
0 | 1 | 0 | 1 | 1 
1 | 0 | 0 | 1 | 1 
1 | 1 | 1 | 1 | 0 

***

Aqui está o texto corrigido com os acentos devidamente corrigidos:  

---

- Uma **string de bits** é uma sequência de zero ou mais bits.  

    - O comprimento de uma string é o número de bits nesta string.  

- Exemplos:  

    - 101 é uma string de bits de comprimento 3.  

    - 0100111 é uma string de bits de comprimento 7.  

- Operadores binários podem ser aplicados **bit a bit** em duas strings de bits de mesmo comprimento. O resultado é uma string de mesmo comprimento.  

- Exemplo:

| Operação | String |
| ------- | ------- |
|         | 0110 |
|         | 1101 |
| AND bit a bit | 0100 |
| OR bit a bit | 1111 |
| XOR bit a bit | 1011 |

# Aplicações

- A lógica tem importantes aplicações na matemática, ciência da computação e diversas outras disciplinas:  

    1. Tradução de sentenças em linguagem natural, frequentemente ambíguas, para uma linguagem precisa.
  
    2. Especificação de circuitos lógicos.  

    3. Solução de quebra-cabeças (o que é essencial para inteligência artificial). 
 
    4. Automatização do processo de construção de provas matemáticas.

    5. ...

- Vamos exemplificar algumas destas aplicações práticas da lógica proposicional.

## Tradução de Sentenças em Linguagem Natural

- Sentenças em linguagem natural são frequentemente ambíguas, o que pode causar problemas de comunicação. 

- Traduzir sentenças em linguagem natural para proposições compostas remove a ambiguidade. 

- Uma vez traduzidas para proposições lógicas, essas sentenças podem ser analisadas quanto ao seu valor de verdade.

- **Exemplo:** Seja a sentença em linguagem natural: 

    - *Você não pode andar na montanha-russa se você tiver menos que 1,50 m de altura, a menos que você tenha mais de 16 anos."*

    Podemos traduzi-la para uma proposição composta, usando as seguintes proposições:  

    - *q: Você pode andar na montanha-russa*
  
    - *r: Você tem menos que 1,50 m de altura*
  
    - *s: Você tem mais de 16 anos*  

    A sentença em linguagem natural pode ser traduzida de várias formas:  

    - r $\rightarrow$ (q $\vee$ s) ou (r $\vee$ s) $\rightarrow$ q  

- **Nota:** Estas não são as únicas maneiras de representar a expressão lógica, mas são maneiras válidas e equivalentes.

## Especificação de Sistemas

- Traduzir sentenças de linguagem natural para linguagem lógica é parte essencial da especificação de sistemas de hardware e software.  

- **Exemplo:** Expresse a especificação abaixo como uma proposição composta:  

    - *A resposta automática não pode ser enviada quando o sistema de arquivos está cheio.*  

- **Solução:** Podemos traduzir a especificação para uma proposição composta, usando as seguintes proposições:  

    - *r: A resposta automática pode ser enviada.*
  
    - *c: O sistema de arquivos está cheio.*  

    A especificação é, então, traduzida para:  

    - *c* $\rightarrow \neg$ *r*  

***

- Especificações de sistemas devem ser **consistente**s, isto é, não devem conter requisitos conflitantes que poderiam ser usados para derivar uma contradição. 

    Quando as especificações não são consistentes, não é possível desenvolver um sistema que satisfaça todos os requisitos.  

- **Exemplo 1:** Determine se a seguinte especificação de sistema é consistente: 
 
    - A mensagem de diagnóstico é armazenada no buffer ou é retransmitida. 
 
    - A mensagem de diagnóstico não está armazenada no buffer.
  
    - Se a mensagem de diagnóstico estiver armazenada no buffer, ela será retransmitida.  

- **Solução:** Para determinar se essas especificações são consistentes, primeiro vamos representá-las como expressões lógicas:
  
    - *b: A mensagem de diagnóstico é armazenada no buffer.*
  
    - *r: A mensagem de diagnóstico é retransmitida.*

    Assim, a especificação do sistema pode ser reescrita como: 
 
    - *b* $\lor$ *r*

    - $\neg$ *b*

    - *b* $\rightarrow$ *r*  

    Podemos verificar se a especificação é consistente com uma tabela da verdade que mostra se é possível satisfazer todos os três requisitos ao mesmo tempo.

b | r | b $\lor$ r | $\neg$ b | b $\rightarrow$ r  
:--: | :--: | :--: | :--: | :--: 
V | V | V | F | V 
V | F | V | F | F 
**F** | **V** | **V** | **V** | **V** 
F | F | F | V | V 

- Note que a <ins>especificação do sistema é consistente</ins>, e ela é satisfeita quando *b = F* e *r = V* (ou seja, quando a mensagem não é armazenada no buffer e é retransmitida).

***

- **Exemplo 2:** Suponha que adicionemos à especificação do exemplo anterior o seguinte requisito:  

    - *A mensagem de diagnóstico não é retransmitida.*  

    Neste caso, a especificação do sistema continua consistente?  

- **Solução:**  O novo requisito pode ser representado logicamente como *¬r*, e a tabela da verdade atualizada é a seguinte.

b | r | b $\lor$ r | $\neg$ b | b $\rightarrow$ r | ¬r
:--: | :--: | :--: | :--: | :--: | :--:
V | V | V | F | V | F
V | F | V | F | F | V
F | V | V | V | V | F
F | F | F | V | V | V

- Note que agora é impossível satisfazer todos os requisitos ao mesmo tempo e, portanto, <ins>a especificação do sistema é inconsistente</ins>.

## Quebra-cabeças Lógicos

- **Quebra-cabeças** (ou *puzzles*) que podem ser resolvidos usando raciocínio lógico são conhecidos como **quebra-cabeças (ou puzzles) lógicos**.  


- **Exemplo:** Considere uma ilha em que há apenas dois tipos de habitantes: 
 
    - <ins>Cavaleiros</ins>, que só falam a verdade.  

    - <ins>Ladrões</ins>, que só falam mentiras.  

    Você encontra duas pessoas, *A* e *B*.  

    A pessoa *A* diz: *"B só diz a verdade."* 
 
    A pessoa *B* diz: *"A e eu somos pessoas de tipos diferentes."*  

    Qual o tipo de *A* e o tipo de *B*?

- **Solução:** Desafio para cada estudante!

<!--
Sejam *p* e *q* as proposições 
- *p: "A é um cavaleiro"* 
- *q: "B é um cavaleiro"*. 

Então, $\neg$*p* e $\neg$*q* são as afirmações de que dizem ser *A* e *B* bandidos, respectivamente.

Primeiro, vamos considerar a possibilidade de *A* ser cavaleiro, ou seja, a proposição *p* é verdadeira.

*p* é verdade | $\neg$*p* é verdade
| :--- | :--- | 
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *A* é um cavaleiro  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *A* é um ladrão
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *A* só fala a verdade  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$  *A* só fala mentira 
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ É verdade o que *A* diz  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ É mentira que "*B* só diz a verdade"
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ "*B* só diz a verdade"  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *B* fala mentira
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *B* é um cavaleiro  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *B* é um ladrão
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *B* só diz a verdade  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ É mentira que "*A* e eu (*B*) somos de tipos diferentes"
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ É verdade o que *B* (cavaleiro) diz  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *A* e *B* são do mesmo tipo
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ "*A* e eu somos pessoas de tipos diferentes"  | &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *A* e *B* são ladrões
| &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ *A* é um ladrão  |  &nbsp;&nbsp;&nbsp;&nbsp; $\implies$ VERDADE!
| &nbsp;&nbsp;&nbsp;&nbsp; $\Rightarrow\\Leftarrow$ ABSURDO!  | 
| Logo, *p* é **falso**.  | Logo, $\neg$*p* é **verdade**

- **Conclusão:** *A* e *B* são ambos ladrões.
-->

# Equivalências Lógicas

# Exercícios

1. (Rosen 1.1.1) Quais das sentenças abaixo são proposições? Qual o valor de verdade das que são proposições?

    (a) Curitiba é a capital do Paraná.

    (b) Joinville é a capital de Santa Catarina.
  
    (c) 2 + 3 = 5  

    (d) 5 + 7 = 10  

    (e) x + 2 = 11  

    (f) Responda a esta questão.
 
2. (Rosen 1.1.5) Considere que *p* e *q* são as proposições: *“Nadar na praia em Copacabana é permitido”* e *“Foram descobertos tubarões perto da praia”*, respectivamente. Expresse cada uma dessas proposições compostas como uma sentença em português.  

    (a) ¬q
  
    (b) p ∧ q  

    (c) ¬p ∨ q 
 
    (d) p → ¬q 
 
    (g) p ↔ ¬q 
 
    (h) ¬p ∧ (p ∨ ¬q)

3. (Rosen 1.1.7) Considere que *p* e *q* são as proposições:  
    - *p: “Está abaixo de zero.”*  
    - *q: “Está nevando.”*  

    Escreva estas proposições usando *p*, *q* e conectivos lógicos.  

    (a) Está abaixo de zero e nevando. 
 
    (b) Está abaixo de zero, mas não está nevando. 
 
    (c) Não está abaixo de zero e não está nevando.
  
    (d) Está nevando ou abaixo de zero (ou os dois). 
 
    (e) Se está abaixo de zero, está também nevando. 
 
    (f) Está ou nevando ou abaixo de zero, mas não está nevando se estiver abaixo de zero.  

    (g) Para que esteja nevando, é necessário e suficiente que esteja abaixo de zero.

4. (Rosen 1.1.11) Sejam p, q e r as seguintes proposições:
    - *p: “Ursos-cinzentos são vistos na área.”* 
    - *q: “Fazer caminhada na trilha é seguro.”*  
    - *r: “As bagas estão maduras ao longo da trilha.”*  

    Escreva as seguintes proposições utilizando *p*, *q*, *r* e conectivos lógicos.  

    (a) As bagas estão maduras ao longo da trilha, mas os ursos-cinzentos não são vistos na área.
  
    (b) Ursos-cinzentos não são vistos na área e fazer caminhada na trilha é seguro, mas as bagas estão maduras ao longo da trilha.
  
    (c) Se as bagas estão maduras ao longo da trilha, fazer caminhada é seguro se, e somente se, ursos-cinzentos não forem vistos na área.
  
    (d) Não é seguro fazer caminhada na trilha, mas os ursos-cinzentos não são vistos na área e as bagas ao longo da trilha estão maduras. 
 
    (e) Para a caminhada ser segura, é necessário, mas não suficiente, que as bagas não estejam maduras ao longo da trilha e que os ursos-cinzentos não sejam vistos na área.
  
    (f) Caminhada não é segura ao longo da trilha sempre que os ursos-cinzentos são vistos na área e as bagas estão maduras ao longo da trilha.

5. (Rosen 1.1.13) Determine se cada uma destas proposições condicionais é verdadeira ou falsa.  

    (a) Se 1 + 1 = 2, então 2 + 2 = 5.
  
    (b) Se 1 + 1 = 3, então 2 + 2 = 4. 
 
    (c) Se 1 + 1 = 3, então 2 + 2 = 5. 
 
    (d) Se macacos puderem voar, então 1 + 1 = 3.

6. (Rosen 1.1.17) Reescreva cada sentença em português explicitando o que ela significa caso o “ou” utilizado seja inclusivo (ou seja, uma disjunção) e o que ela significa caso o “ou” utilizado seja exclusivo. Quais dos significados do “ou” você acha que o autor queria usar?  

    (a) Para cursar matemática discreta, você deve ter tido cálculo ou um curso de ciência da computação.
  
    (b) Quando você compra um novo carro da Companhia Acme Motor, você pega de volta $2.000 ou um empréstimo de 2%.

7. (Rosen 1.1.19) Escreva cada uma das proposições abaixo na forma *“se p, então q”* em português.  

    (a) Se o vento sopra do nordeste, então neva. 
 
    (d) Se você quer chegar ao topo do monte Roraima, então é necessário andar 8 milhas.
  
    (e) Se alguém é famoso mundialmente, então isso é suficiente para ser efetivado como professor.
  
    (g) Se você comprou seu aparelho de som há menos de 90 dias, então sua garantia é válida.
  
    (h) Se a água estiver muito fria, então Yogananda não nadará.  

8. (Rosen 1.1.23) Determine a oposta/conversa, a contrapositiva e a inversa de cada uma das proposições condicionais.  

    (a) Se nevar hoje, então esquiarei amanhã. 
 
    (b) Se há uma prova, então eu venho à aula.  

9. (Rosen 1.1.27) Construa a tabela da verdade para cada uma das proposições compostas abaixo.  

    (a) (Rosen 1.1.27, item (c)) (p ∨ ¬q) → q) 
 
    (b) (Rosen 1.1.27, item (e)) (p → q) ↔ (¬q → ¬p)  

    (c) (Rosen 1.1.29, item (b)) (p ⊕ q) → (p ∧ q)  

10. (Rosen 1.1.38) Dê os valores de cada uma destas expressões.  

    (a) 11000 ∧ (01011 ∨ 11011)
  
    (c) (01010 ⊕ 11011) ⊕ 01000

11. (Rosen, 8th Edition, 1.2.9) Determine se as seguintes especificações de um sistema são consistentes.  

*“O sistema está no estado multiusuário se, e somente se, estiver operando normalmente. Se o sistema estiver operando normalmente, o kernel está funcionando. O kernel não está funcionando ou o sistema está no modo de interrupção. Se o sistema não estiver no estado multiusuário, então está no modo de interrupção. O sistema não está no modo de interrupção.”*