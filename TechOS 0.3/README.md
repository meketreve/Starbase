# TechOS 0.3

Junta o 0.1 e o 0.2: o menu com cursor do 0.2 abrindo as telas de informação da nave do 0.1,
com os bugs das duas versões corrigidos. Roda num chip **Basic** (não usa `%`, `^` nem funções).

```
TechOS 0.3
>Prop
-Reator
-Bateria
-Calor
```

## Como usar

- Mexa o switch `:op` para cima ou para baixo para mover o cursor.
- Aperte `:ac` para abrir a tela selecionada. A tela se atualiza sozinha a cada 0,4 s.
- Aperte `:bk` para voltar ao menu.
- Aperte `:b` a qualquer momento para reiniciar (mostra a barra de carregamento de novo).

## Dispositivos

Os nomes da tabela são os campos que o script lê ou escreve. Renomeie os campos nos
dispositivos da nave para bater com eles (ou use memory relays).

| Campo | Dispositivo | Uso |
| --- | --- | --- |
| `:s` | painel de texto | a tela |
| `:op` | switch (-1 0 1) | move o cursor; o script volta ele para 0 |
| `:ac` | botão simples (0 1) | abre a tela selecionada |
| `:bk` | botão simples (0 1) | volta ao menu |
| `:b` | botão simples (0 1) | reinicia o sistema |
| `:gas`, `:gm` | tanques de propelente | propelente atual e máximo |
| `:f1` `:f2` `:f3` | câmaras de combustível | combustível atual |
| `:c1` `:c2` `:c3` | câmaras de combustível | capacidade |
| `:genrate` | gerador | taxa de geração |
| `:batt`, `:bm` | bateria | carga atual e máxima |
| `:rad` | radiador | calor |
| `:cl`, `:mcl` | resfriamento | atual e máximo |

`:bm` é novo: no 0.1 a capacidade da bateria era fixa em 10000 no código. Coloque o valor
máximo da sua bateria num memory chip com o campo `bm`.

## Mapa das linhas

| Linhas | O que fazem |
| --- | --- |
| 1 | laço principal: checa o boot e lê o switch |
| 2, 4 | sobe e desce o cursor (dá a volta de 3 para 0 e de 0 para 3) |
| 3 | sem movimento: checa o botão de abrir |
| 5–7 | monta e desenha o menu (só quando o cursor muda) |
| 8–11 | uma tela por opção (8 + posição do cursor) |
| 12 | dentro de uma tela: volta ao menu ou atualiza a tela |
| 13–14 | continuação das telas de Reator e Calor |
| 15–17 | boot: barra de carregamento de 2 s |
| 18–20 | livres para novas telas |

## O que mudou em relação ao 0.1 e ao 0.2

- As páginas trocam de verdade: o 0.1 misturava `pag` com `:pag` e a página nunca mudava.
- Sem `"\"` na animação de boot, que provavelmente dava erro de sintaxe.
- O boot roda uma vez (2 s), não três (6 s).
- O menu já aparece certo ao ligar; no 0.2 ele começava com zeros no lugar do cursor.
- Sem os campos `:0` a `:4`, cujos nomes começam com número.
- As porcentagens multiplicam antes de dividir (`:gas*100/:gm`), sem perder precisão.
- Proteção contra divisão por zero quando um máximo vale 0.
- O menu só é redesenhado quando o cursor muda.

## Limitações

- Ainda não foi testado dentro do jogo.
- Se algum campo da tabela não existir na nave, a linha que o lê pode dar erro e a execução
  passa para a linha seguinte, mostrando a tela errada. Confira os nomes antes de ligar.
- Os números aparecem com até 3 casas decimais. Num chip Advanced dá para arredondar
  acrescentando `p-=p%1` (e o mesmo para `r`, `b` e `c`) antes de montar o texto.
