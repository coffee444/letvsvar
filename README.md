# LET VS VAR 💻
No JavaScript, a transição do `var` para o `let` e const (introduzidos no ES6 em 2015) marca uma evolução da linguagem para se tornar mais previsível e segura, aproximando-se do comportamento de linguagens como C e Java.
Com base na documentação da MDN (Mozilla Developer Network), aqui estão os principais motivos pelos quais o `var é desaconselhado` e por que o `let é superior`:

# 1. Escopo de Bloco vs. Escopo de Função
VAR (Escopo de Função): O `var` não reconhece blocos `(if, for, while)`. Se você declarar uma variável com `var` dentro de um if, ela estará disponível em toda a função onde esse if reside. Isso pode causar vazamento de dados e efeitos colaterais indesejados.

LET (Escopo de Bloco): Assim como as variáveis locais no C, o `let` é limitado ao bloco { } onde foi declarado. Isso garante que a variável exista apenas onde é estritamente necessária.

# 2. O Fenômeno do Hoisting (Içamento)
Com `var`: A declaração da variável é "puxada" para o topo do escopo durante a execução. Se você tentar acessar uma variável `var` antes de declará-la, o JS não retorna um erro, mas sim `undefined`. Isso esconde bugs lógicos que seriam detectados imediatamente em outras linguagens.

Com `let`: Embora o `let` também sofra hoisting, ele entra na chamada Temporal Dead Zone (Zona Morta Temporal). Se você tentar acessar um `let` antes da linha de sua declaração, o JavaScript lançará um erro de referência (ReferenceError). Isso força o desenvolvedor a escrever um código mais limpo e organizado.

# 3. Redeclaração Acidental
O JavaScript permite algo perigoso com o `var` que a maioria das linguagens proíbe:

`var`: Você pode declarar a mesma variável várias vezes no mesmo escopo sem nenhum aviso.

`JavaScript
var x = 10;
var x = 20; // Aceito sem erros, sobrescreve o valor.`

`let`: Se você tentar declarar `let` x duas vezes no mesmo escopo, o motor do JS emitirá um erro de sintaxe. Isso evita que você sobrescreva variáveis importantes por acidente em scripts longos.

_ _ _ _ _ 
# Por que o let é "mais seguro" (A conexão com o C) 🔎
No C, quando você define uma variável dentro de uma função ou de um laço for, você tem a segurança de que aquela memória é gerida localmente.
O `var` do JavaScript quebrava essa expectativa de "segurança de memória lógica". Por exemplo, em um laço for com `var`, a variável de controle do loop continua viva mesmo após o fim do loop. Com `let`, a variável é destruída assim que o bloco termina, exatamente como as variáveis automáticas (locais) do C, economizando recursos e evitando que outras partes do código acessem dados que já deveriam ter sido descartados.

# Resumo da MDN 📑
**Use `const` por padrão para tudo o que não mudar de valor e `let` para variáveis que precisam ser reatribuídas. O `var` deve ser evitado para manter o código moderno, legível e livre de comportamentos imprevisíveis.**
