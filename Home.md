# Introdução
> Um compilador é um programa de computador que tem como função traduzir uma determinada linguagem programação de origem para outra linguagem de destino. A principal utilização de um compilador é para traduzir o código-fonte de uma linguagem de programação de alto nível para uma linguagem de nível inferior e então criar o programa executável.

#  Analisador Léxico

##  Linguagem Escolhida

Escolhemos a linguagem C, o motivo foi a familiaridade que nos é dada desde o inicio do curso e por isso, a sintaxe geral e o conhecimento sobre os possíveis erros que a linguagem pode gerar são mais naturais. É uma linguagem de alto nível, fortemente tipada e com suporte a programação estruturada.

## Definições da linguagem

### Bibliotecas:

As bibliotecas da linguagem são reconhecidas iniciando com o símbolo "<" ou ", nomedabiblioteca.h e fechando com ">" ou ".  
Por exemplo:
  
`"biblioteca.h"  `
`<stdio.h>  `
`<calculadora.h> `  

### Palavras Reservadas, Tipos de dados, Operadores condicionais e Operadores de repetição:

A linguagem C contém uma coleção de palavras reservadas previamente e cada uma foi colocada como uma possibilidade para os Tokens de palavras reservadas, porém no caso de tipos de dados, operadores condicionais e de repetição, que utilizam uma lógica semelhante à palavras reservadas para identificar os Tokens, houve a preferência de colocar uma especificidade para haver mais clareza na identificação.

### Variáveis:
Uma variável é reconhecida por iniciar com um símbolo "_" ou alguma letra do alfabeto, seja maiúscula ou minúscula ou um valor numérico inteiro, contudo só é reconhecido como variável se o valor número não for o primeiro carácter.
Exemplos de tokens reconhecidos:  
`valor  `
`valor1  `
`v4l0r ` 

Exemplos de tokens não reconhecidos:  
`1valor  `
`2134  `  


### Vetor:

Análogo à definição de variável, mas após o nome da variável existe uma abertura e fechamento de colchetes "[]", podendo ter um conteúdo númerico ou uma cadeia de carácteres dentro dos colchetes.  
Exemplos de tokens reconhecidos:  
`valor[]  `
`valor1[43]  `
`v4l0r[TAMANHO] ` 

Exemplos de tokens não reconhecidos:  
`1valor[]  `
`2134[65] `  

### Endereço:

Análogo à definição de variável, mas é sempre é iniciado com "&".  
Exemplos de tokens reconhecidos:  
`&valor  `
`&valor1  `
`&v4l0r`  

Exemplos de tokens não reconhecidos:  
`&1valor  `
`&2134  `

### Operadores matemáticos:
Soma "+"  
Subtração "-"  
Multiplicação "*"  
Divisão "/"  
Resto da divisão inteira "%"  

### Operadores lógicos:  
Or "||"  
And "&&"  
Not "!"  

### Operadores bit a bit:
Bitwise AND "&"  
Bitwise OR "|"  
Bitwise XOR "^"  
Bitwise NOT "~"  
Bitwise deslocamento à direita ">>"  
Bitwise deslocamento à esquerda "<<"  

### Operadores de comparação:  
Maior ">"  
Menor "<"  
Maior ou igual ">="  
Menor ou igual "<="  
Diferente "!="  
Igual "=="   

### Operadores de atribuição: 
Atribuição simples "="  
Atribuição de adição "+="  
Atribuição de subtração "-="  
Atribuição de multiplicação "*="  
Atribuição de divisão "/="  
Atribuição restante "%="  
Atribuição de deslocamento à esquerda "<<="  
Atribuição de deslocamento à direita ">>="  
Atribuição AND bit a bit "&="  
Atribuição OR exclusivo bit a bit "^="  
Atribuição OR inclusivo bit a bit "|="  

### Representação dos números inteiros:
Os números inteiros são identificados como uma cadeia de carácteres que pode ou não iniciar com um sinal de + ou - seguido de apenas números, ou seja, que não existe a ocorrência de nenhum outro tipo de carácter, como por exemplo:  
`23  `
`0  `
`762  `
`1  `
`89954`  

### Representação dos números de ponto flutuante:
Os números de ponto flutuante assim como os inteiros podem ou não iniciar com os sinais de + ou -, a diferença é a possibilidade de existir o símbolo "." para determinar as casas decimais como podemos ver a seguir:  
`54.2  `
`.245  `
`165.  `
`145132.15435  `

### Caracteres:
O tipo char é utilizado para representar caracteres. Toda letra ou simbolo entre aspas simples é reconhecida como caractere, como os exemplos que seguem:  
`'a'  `
`'b'  `
`'c'  `
`'/' ` 


### Strings:
Todo texto entre aspas duplas é reconhecido como uma string (vetor de caracteres na linguagem c), como no exemplo a seguir:   
    "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Etiam eget ligula eu lectus lobortis condimentum. Aliquam 
     nonummy auctor massa. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. 
     Nulla at risus. Quisque purus magna, auctor et, sagittis ac, posuere eu, lectus. Nam mattis, felis ut adipiscing."

### Símbolos: 
Abre parênteses "("  
Fecha parênteses ")"  
Abre chaves "{"  
Fecha chaves "}"  
Vírgulas ","  

### Representação de fim de linha:
Apenas o ";" é reconhecido como fim de linha.

# Analisador semântico

## Gramática

Para calcular uma determinada operação ou representar a árvore de sintaxe, a criação de uma gramática foi necessária para determinar as ordens de precedência corretamente, ou seja, como a árvore é percorrida de forma ascendente, operações como multiplicação e divisão precisam estar mais abaixo do que a soma e subtração.

Para isso, definimos que uma `calc` que gera `exp EOL` e chama a impressão da árvore gerada e libera os nós que foram alocados durante a execução do programa:

    { imprimir_arvore($1); liberar_no($1);} 

Um `exp` gera um `termo` ou um `exp ADD termo` que aloca os filhos respectivos a operação de soma:

    { No** filhos = (No**) malloc(sizeof(No*)*3);
      filhos[0] = $1;
      filhos[1] = novo_no("+", NULL, 0);
      filhos[2] = $3;
      $$ = novo_no("exp", filhos, 3);}

Ou um `exp SUB termo` que é análogo ao anterior, mas respectivo a operação de subtração:

    { No** filhos = (No**) malloc(sizeof(No*)*3);
      filhos[0] = $1;
      filhos[1] = novo_no("-", NULL, 0);
      filhos[2] = $3;
      $$ = novo_no("exp", filhos, 3);}

Após isso, temos um novo "símbolo gerador" que é o `termo` que gera um `fator` ou `termo MUL fator` ou `termo DIV fator`, que são as operações de multiplicação e divisão, respectivamente a MUL e DIV:

    { No** filhos = (No**) malloc(sizeof(No*)*3);     { No** filhos = (No**) malloc(sizeof(No*)*3);
      filhos[0] = $1;                                   filhos[0] = $1;
      filhos[1] = novo_no("*", NULL, 0);                filhos[1] = novo_no("/", NULL, 0);
      filhos[2] = $3;                                   filhos[2] = $3;
      $$ = novo_no("termo", filhos, 3);}                $$ = novo_no("termo", filhos, 3);}
      

E finalizando, temos outro "símbolo gerador" `fator` que gera o terminal `NUM` como único filho:

    { No** filhos = (No**) malloc(sizeof(No*));
      filhos[0] = novo_no($1,NULL,0); 
      $$ = novo_no("fator", filhos, 1); } 

A partir dessa ordem da gramática, todas as operações de soma e subtração vão tender a ficar na parte mais superior da árvore, dando prioridade para as operações de multiplicação e divisão.

## Implementações da árvore

Começamos com as funções básicas da construção de uma árvore que é a alocação e a liberação dos nós:

    No* allocar_no(int num_filhos) {
        return (No*) malloc(sizeof(No)* num_filhos);
    }

    void liberar_no(No* no) {
        free(no);
    }

Uma função para criar um novo nó que recebe o token ou o valor terminal referente a esse nó, os filhos que esse nó vai ter e a quantidade de filhos:

    No* novo_no(char token[50], No** filhos, int num_filhos) {
        No* no = allocar_no(num_filhos);
        snprintf(no->token, 50, "%s", token);
        no->num_filhos= num_filhos;
        no->filhos = filhos;
        return no;
    }

E a função de imprimir a árvore que constrói toda a árvore com a raiz e chamadas recursivas de seus filhos:

    void imprimir_arvore(No* raiz) {
        printf("(%s)", raiz->token);
        int i;
        printf(" -> ");
        for (i = 0; i < raiz->num_filhos; i++){  
            imprimir_arvore(raiz->filhos[i]);
            if(raiz->filhos[i]->filhos == NULL) printf("(null)\n");
        }
    }
