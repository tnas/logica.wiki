- A lógica tem importantes aplicações na matemática, ciência da computação e diversas outras disciplinas:  

    1. Tradução de sentenças em linguagem natural, frequentemente ambíguas, para uma linguagem precisa.
  
    2. Especificação de circuitos lógicos.  

    3. Solução de quebra-cabeças (o que é essencial para inteligência artificial). 
 
    4. Automatização do processo de construção de provas matemáticas.

    5. ...

- Vamos exemplificar algumas destas aplicações práticas da lógica proposicional.

# Tradução de Sentenças em Linguagem Natural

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

    - r $\rightarrow$ (q $\rightarrow$ s) ou (r $\land$ $\neg$ s) $\rightarrow$ $\neg$ q  

- **Nota:** Estas não são as únicas maneiras de representar a expressão lógica, mas são maneiras válidas e equivalentes.

# Especificação de Sistemas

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

# Quebra-cabeças Lógicos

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
