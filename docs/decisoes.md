# Previsões, evidências e decisões

Preencha antes e depois da execução. Explique com suas palavras; resultados de testes sozinhos não respondem às perguntas.

## Etapa 01 — reconhecer e cadastrar (até 300 palavras)

| Situação | Minha previsão antes de executar | Evidência observada e explicação |
|---|---|---|
| Duas instâncias com LT-101: identidade e igualdade | Objetos diferentes (identidade falsa), `alias` é o próprio `a`, e são iguais pela tag. | `Mesma instancia: false \| Alias: true \| Iguais: true`. `&a == &b` e `is` comparam o objeto; `==` compara a tag. |
| Inserir 12% e depois 99% com a mesma tag | Primeira `true`, segunda `false`; fica 12%. | `Primeira: true`, `Duplicada: false`, `Preservada: 12 %`. `emplace` e o teste `in` não sobrescrevem. |
| Buscar outra instância da mesma tag | Encontra, pois a chave é comparada pelo valor. | `buscar(b)` devolveu o item gravado com `a`. |
| Buscar chave ausente e consultar leitura zero | Ausente: `nullptr`/`None`; zero: item com valor 0. | Ausente devolveu `None` sem mudar a quantidade; LT-102 devolveu `Medicao(valor=0)`. Ausência é o ponteiro nulo/`None`, não o valor. |

1. O primeiro `second` é o `bool` do par que `emplace` devolve: indica se houve nova entrada. O segundo é `it->second`, o item guardado no par chave/valor do `map`. O `std::map` é uma árvore ordenada e trata duas chaves como a mesma quando nenhuma é menor que a outra (`operator<`). O `dict` é tabela hash: o hash escolhe a posição e `==` confirma a chave.
2. A segunda tentativa retornaria `true` e o catálogo passaria a guardar 99%, perdendo o cadastro original. Seria adequado se o requisito fosse manter só a leitura mais recente de cada sensor, como num painel ao vivo.
3. O conjunto só diz se a tag existe; não associa a medição. Hashes diferentes para objetos iguais não são aceitáveis: o `dict` procuraria em outra posição, não acharia a chave e aceitaria uma duplicata.

## Etapa 02 — remover, consultar e pensar na memória (até 350 palavras)

| Situação | Minha previsão | Evidência C++ e Python |
|---|---|---|
| Remover chave existente duas vezes | preencher | preencher |
| Consultar 0, 2 e 100 últimas leituras de [12, 12, 15] | preencher | preencher |
| Limpar a coleção devolvida e consultar novamente | preencher | preencher |
| Remover cadastro e consultar histórico independente | preencher | preencher |

1. Descreva seu algoritmo para `ultimas`, sobretudo o caso zero. Cite a decisão de fronteira que precisou adaptar em cada linguagem.
2. A consulta limita a memória do histórico? Para apenas exibir os últimos dez valores, quando bastaria esta consulta e quando seria necessário descartar dados antigos? O que se perde ao descartar?
3. Compare posse e referências: se o chamador ainda tem uma medição Python, apagar a entrada do catálogo a destrói? E um ponteiro C++ para uma entrada removida pode continuar sendo usado?
4. Escolha uma alternativa rejeitada (eliminar repetições, retornar a coleção interna, ordenar por valor ou guardar apenas uma soma). Indique qual requisito ela violaria e um cenário em que seria útil.

## Evidências da entrega

- Comando local, resultado e commit testado: `make test ETAPA=01` → `OK etapa 01 cumulativa (C++ e Python)`; commit: preencher após o commit do 3.3
- URL da execução de Actions desse commit: preencher após o push do 3.3
- Um diagnóstico de falha encontrado e como o corrigiu: na base, `make test ETAPA=01` falhava com `01: primeira insercao deve retornar true; complete inserir` (C++ e Python). Corrigi com `emplace(...).second` em C++ e teste `in` antes de gravar em Python; depois, `buscar` com `find`/`get`.
- Limite observado dos testes: o que ainda exige inspeção/explicação?
