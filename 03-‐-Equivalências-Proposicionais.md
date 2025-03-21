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
| V | V | V | V | **V** | V | V | **V** | 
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

# Equivalências Lógicas

- Algumas equivalências lógicas importantes:

| Nome | Equivalência |
| :---- | :----: |
| Leis de identidade | $p \land V \equiv p$ |
|                    | $p \lor F \equiv p$ |
| Leis de dominância | $p \land F \equiv F$ |
|                    | $p \lor V \equiv V$ |
| Leis de idempotência | $p \land p \equiv p$ |
|                      | $p \lor p \equiv p$ |
| Lei da dupla negação | $\neg(\neg p) \equiv p$ |
| | |
| Leis da comutatividade | $p \land q \equiv q \land p$ |
|                        | $p \lor q \equiv q \lor p$ |
| Leis da associatividade | $(p \land q) \land r \equiv p \land (q \land r)$ |
|                         | $(p \lor q) \lor r \equiv p \lor (q \lor r)$ |
| Leis da distributividade | $p \land (q \lor r) \equiv (p \land q) \lor (p \land r)$ |
|                        | $p \lor (q \land r) \equiv (p \lor q) \land (p \lor r)$ |
| Leis de De Morgan | $\neg(p \land q) \equiv \neg p \lor \neg q$ |
|                   | $\neg(p \lor q) \equiv \neg p \land \neg q$ |
| Leis de absorção | $p \lor (p \land q) \equiv p$ |
|                  | $p \land (p \lor q) \equiv p$ |
| Leis da negação | $p \land \neg p \equiv F$ |
|                 | $p \lor \neg p \equiv V$ |

# Equivalências Condicionais

| Equivalências Condicionais | Equivalências Bicondicionais |
| :---- | :---- |
| $p \rightarrow q \equiv \neg p \lor q$ | $p \leftrightarrow q \equiv (p \rightarrow q) \land (q \rightarrow p)$ |
| $p \rightarrow q \equiv \neg q \rightarrow \neg p$ | $p \leftrightarrow q \equiv \neg p \leftrightarrow \neg q$ |
| $p \lor q \equiv \neg p \rightarrow q$ | $p \leftrightarrow q \equiv (p \land q) \lor (\neg p \land \neg q)$ |
| $p \land q \equiv \neg(p \rightarrow \neg q)$ | $\neg(p \leftrightarrow q) \equiv p \leftrightarrow \neg q$ |
| $\neg(p \rightarrow q) \equiv p \land \neg q$ | | 
| $(p \rightarrow q) \land (p \rightarrow r) \equiv p \rightarrow (q \land r)$ | |
| $(p \rightarrow r) \land (q \rightarrow r) \equiv (p \lor q) \rightarrow r$ | |
| $(p \rightarrow q) \lor (p \rightarrow r) \equiv p \rightarrow (q \lor r)$ | |
| $(p \rightarrow r) \lor (q \rightarrow r) \equiv (p \land q) \rightarrow r$ | | 

# Uso das Leis de De Morgan

- As duas equivalências lógicas conhecidas como **Leis de De Morgan** são particularmente importantes.  

- A lei 

    $\neg(p \vee q) \equiv \neg p \wedge \neg q$ 

    diz que a negação da disjunção é a conjunção das negações.  

- **Exemplo:** Use as Leis de De Morgan para negar a proposição:  

    - *"Srinivasa vai assistir a Star Wars ou vai assistir a O Senhor dos Anéis."*  

    **Solução.**  Esta proposição pode ser escrita como $p \vee q$, onde:  

    - *p: Danilo vai assistir a Star Wars*  

    - *q: Danilo vai assistir a O Senhor dos Anéis*  

    Pela lei de De Morgan, a negação é:  $\neg (p \vee q) \equiv \neg p \wedge \neg q$, o que se traduz em:
  
    *"Srinivasa não vai assistir a Star Wars e nem vai assistir a O Senhor dos Anéis."* $\blacksquare$

***

- A lei 

    $\neg(p \land q) \equiv \neg p \lor \neg q$ 

    diz que a negação da conjunção é a disjunção das negações. 

- **Exemplo:** Use as Leis de De Morgan para negar a proposição:  

    - *"Paramahansa tem um celular e um computador."*  

    **Solução.**  Esta proposição pode ser escrita como $p \land q$, onde:  

    - *p: Paramahansa tem um celular*  

    - *q: Paramahansa tem um computador*  

    Pela lei de De Morgan, a negação é:  $\neg (p \land q) \equiv \neg p \lor \neg q$, o que se traduz em:
  
    *"Paramahansa não tem um celular ou ele não tem um computador."* $\blacksquare$

# Construíndo Novas Equivalências

- Como vimos, tabelas da verdade podem ser utilizadas para verificar equivalências lógicas. 

- No geral, para expressões envolvendo $n$ variáveis lógicas, são necessárias $2^n$ linhas na tabela. 

    Para valores grandes de $n$, pode ser inconveniente construir a tabela da verdade. Por exemplo:  

    - Quando $n = 3$, temos $2^n = 8$ linhas.  

    - Quando $n = 10$, temos $2^n = 1024$ linhas.  

- Uma alternativa é utilizar equivalências lógicas já conhecidas para derivar novas equivalências lógicas diretamente.

***

- **Exemplo 1:** Mostre que $\neg(p \rightarrow q)$ e $p \land \neg q$ são logicamente equivalentes.

    **Solução.**

- $\neg(p \rightarrow q)$ 

    $\equiv \neg(\neg p \lor q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela tabela de equivalências condicionais)

    $\equiv \neg(\neg p) \land \neg q$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pelas Leis de De Morgan)

    $\equiv p \land \neg q$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da dupla negação)

Note que esta equivalência faz sentido intuitivamente: dizer que uma implicação é falsa ( $\neg(p \rightarrow q)$ ), é o mesmo que dizer que sua hipótese é verdadeira, mas sua conclusão é falsa ( $p \land \neg q$ ). $\blacksquare$

***

- **Exemplo 2:** Mostre que $\neg(p \lor (\neg p \land q))$ e $\neg p \land \neg q$ são logicamente equivalentes.

    **Solução.**

- $\neg(p \lor (\neg p \land q))$ 

    $\equiv \neg p \land \neg(\neg p \land q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pelas Leis de De Morgan)

    $\equiv \neg p \land (\neg(\neg p) \lor \neg q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pelas Leis de De Morgan)

    $\equiv \neg p \land (p \lor \neg q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da dupla negação)

    $\equiv (\neg p \land p) \lor (\neg p \land \neg q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da distributividade)

    $\equiv F \lor (\neg p \land \neg q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (porque $\neg p \land p \equiv F$)

    $\equiv (\neg p \land \neg q) \lor F$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da comutatividade)

    $\equiv \neg p \land \neg q$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da identidade) $\blacksquare$

***

- **Exemplo 3:** Mostre que $(p \land q) \rightarrow (p \lor q)$ é uma tautologia.

    **Solução.**

- $(p \land q) \rightarrow (p \lor q)$ 

    $\equiv \neg(p \land q) \lor (p \lor q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (equivalência de condicionais)

    $\equiv (\neg p \lor \neg q) \lor (p \lor q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pelas Leis de De Morgan)

    $\equiv (\neg p \lor p) \lor (\neg q \lor q)$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (comutatividade e associatividade)

    $\equiv V \lor V$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da negação)

    $\equiv V$ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (pela lei da dominância) $\blacksquare$

# Satisfabilidade

- Uma expressão composta é **satisfazível** quando existe uma atribuição de valores de verdade às suas variáveis que torna a expressão verdadeira. 

    Se tal atribuição de valores não existe, a expressão é **não-satisfazível** ou **insatisfazível**.  

    O problema de determinar se uma expressão é satisfazível é chamado de **problema de satisfatibilidade (SAT)**.  

- Note que uma expressão composta é satisfazível quando ela é uma **tautologia** ou uma **contingência** (mas não uma **contradição**). 

    Além disso, uma expressão é **insatisfazível** quando ela é uma contradição.

***

- Uma **atribuição** de valores de verdade às variáveis de uma expressão composta que torna a mesma verdadeira é chamada de **solução** do problema de satisfatibilidade em questão.  

- Para mostrar que uma expressão é **satisfazível**, basta encontrar uma solução. 

    Já para mostrar que uma expressão é **insatisfazível**, temos que demonstrar que **nenhuma** atribuição de valores de verdade às suas variáveis é uma solução.  

    Podemos fazer isso usando **tabelas da verdade**, mas esse método pode ser trabalhoso...

***

- **Exemplo:** Determine se cada uma das expressões abaixo é satisfazível.  

1. $(p \vee q) \wedge (q \vee r) \wedge (r \vee p)$
  
2. $(p \vee q \vee r) \wedge (\neg p \vee q \vee r)$
 
3. $(p \vee q) \wedge (q \vee r) \wedge (\neg p \vee \neg r)$

- **Solução.**  

1. $(p \vee q) \wedge (q \vee r) \wedge (r \vee p)$ é <ins>satisfazível</ins>
    A atribuição $p = V, q = V, r = V$ é uma solução que torna a expressão verdadeira.  

2. $(p \vee q \vee r) \wedge (\neg p \vee q \vee r)$ é <ins>satisfazível</ins>:  
    A atribuição $p = T, q = F, r = F$ é uma solução que torna a expressão verdadeira.  

3. $(p \vee q) \wedge (q \vee r) \wedge (\neg p \vee \neg r)$ é <ins>insatisfazível</ins>:  
    Uma tabela da verdade mostra que nenhuma atribuição de valores para $p$, $q$ e $r$ torna a expressão verdadeira.  

    Uma alternativa à construção da tabela da verdade é notar que a expressão não tem solução porque:  
    - Ela exige que $p$ e $q$ tenham o mesmo valor de verdade ($p \leftrightarrow q$).  
    - Ela também exige que $q$ e $r$ tenham o mesmo valor de verdade ($q \leftrightarrow r$).  
    - Porém, a expressão impõe que $p$ e $r$ tenham valores diferentes ($p \oplus r$), o que é impossível de acontecer ao mesmo tempo.

# Resolvedores SAT

- Alguns problemas matemáticos podem ser modelados como um problema de satisfatibilidade, em que precisamos determinar se (e, em caso positivo, de quantas formas) uma expressão proposicional pode ser satisfeita.  

- Uma tabela da verdade pode ser usada para determinar se uma proposição composta é satisfazível ou, equivalentemente, se a sua negação não é uma tautologia.   

- Isso funciona bem quando a proposição composta tem um pequeno número de variáveis, mas se torna impraticável quando o número de variáveis cresce. 

    Por exemplo, se uma proposição composta tem 20 variáveis, a tabela da verdade teria $2^{20}$ = 1.048.576 linhas!  

    Ninguém faria isso à mão — é preciso um computador!

***

- Em várias aplicações práticas, o número de variáveis é muito maior que 20, podendo chegar a centenas, milhares ou milhões de variáveis!  

    - **Pergunta:** Quando existem 1000 variáveis, verificar cada uma das $2^{1000}$ linhas da tabela da verdade demoraria quanto tempo em nossos computadores mais rápidos?  

    - **Resposta:** Trilhões de anos! (Muito mais tempo do que a idade do universo!)

- Não se conhece nenhum procedimento (algoritmo ou programa de computador) capaz de determinar, em tempo razoável, se uma proposição composta com tantas variáveis é satisfazível. 

    (Vocês vão revisitar essa questão no curso, no famoso problema **P vs. NP**.)  

- No entanto, houve progresso no desenvolvimento de métodos para resolver problemas de satisfatibilidade que surgem em aplicações práticas, como Sudoku (que também pode ser resolvido usando satisfatibilidade!).

# Exercícios

1. (Rosen 1.2.10) Mostre que cada uma das proposições condicionais a seguir é uma tautologia usando tabela da verdade.
    - (a) $[\neg p \land (p \lor q)] \to q$
    - (b) $[(p \to q) \land (q \to r)] \to (p \to r)$
    - (c) $[p \land (p \to q)] \to q$
    - (d) $[(p \lor q) \land (p \to r) \land (q \to r)] \to r$

2. (Rosen 1.2.16) Mostre que $p \leftrightarrow q$ e $(p \land q) \lor (\neg p \land \neg q)$ são equivalentes.

3. (Rosen 1.2.20) Mostre que $\neg (p \oplus q)$ e $p \leftrightarrow q$ são logicamente equivalentes.

4. (Rosen 1.2.60) Indique se a proposição a seguir é satisfazíveis ou não.
    - (a) $(p \lor q \lor \neg r) \land (p \lor \neg q \lor \neg s) \land (p \lor \neg r \lor \neg s) \land (\neg p \lor \neg q \lor \neg s) \land (p \lor q \lor \neg s)$