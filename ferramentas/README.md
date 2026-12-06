# Ferramentas

## Colar YOLOL ([colar-yolol.html](colar-yolol.html))

Uma página que confere um script YOLOL e copia o código para colar num chip do jogo.
Não precisa instalar nada: abra o arquivo no navegador (dois cliques nele).

**Como usar**

1. Clique em **Abrir .yolol** (dá para abrir vários de uma vez) ou arraste os arquivos para a página.
   Também dá para colar o código direto em **Colar texto**.
2. Confira o resumo no topo: número de linhas, o chip mínimo (Basic, Advanced ou Professional),
   erros e avisos. Cada linha mostra quantos dos 70 caracteres usa.
3. Copie o código:
   - **Copiar tudo** copia o script inteiro, para colar de uma vez no chip.
   - **Linha a linha** mostra uma linha por vez: `Espaço` ou `Enter` copia e avança, `←` volta.
     Serve para quando o jogo só aceita colar uma linha de cada vez.
   - Clicar numa linha da tabela copia só ela.

**O que ela confere**

| Tipo | Regra |
| --- | --- |
| erro | linha com mais de 70 caracteres |
| erro | script com mais de 20 linhas |
| erro | aspas sem fechar (inclui `"\"`, em que a barra escapa a aspa) |
| erro | `if` sem `end` na mesma linha |
| aviso | nome de variável que contém `if`, `end`, `then`, `else`, `goto`, `and`, `or` ou `not` (ex. `:life`) |
| aviso | campo que começa com número, como `:0` |
| aviso | `goto` para fora de 1–20 ou para uma linha que o script não tem |
| aviso | espaço sobrando no fim da linha |

Ela também detecta o chip mínimo: `%`, `^`, `abs`, `sqrt` e `!` pedem um Advanced, e
`sin`, `cos`, `tan`, `asin`, `acos` e `atan` pedem um Professional.

As regras vêm da wiki do Starbase e de guias da comunidade. A página não roda o código: ela
pega erros de formato, não erros de lógica.
