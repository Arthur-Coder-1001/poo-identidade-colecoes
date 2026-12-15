# Rastreabilidade de IA

Se não utilizou IA, declare explicitamente. Caso tenha utilizado, preencha para cada incremento:

| Pedido ao agente | Sugestão aceita/rejeitada | Minha justificativa técnica | Como conferi |
|---|---|---|---|
| Etapa 01: implementar `inserir` e `buscar` (TODO 01) em C++ e Python seguindo 3.1 e 3.2; manter `remover` pendente. | Aceita: C++ `itens_.emplace(id, item).second` e `find` com `&it->second`; Python teste `id in self._itens` antes de gravar e `self._itens.get(id)`. | `emplace` não sobrescreve e o `bool` informa se inseriu. `find`/`get` não criam chave, ao contrário de `operator[]` ou `self._itens[id]`. `nullptr`/`None` separa ausência de leitura zero. Alternativa rejeitada: atribuição direta à chave, que sobrescreveria o primeiro cadastro. | Base falhava em `01: primeira insercao deve retornar true; complete inserir`. Depois: `make test ETAPA=01` → `OK etapa 01 cumulativa (C++ e Python)`; `make run` → `Primeira: true`, `Duplicada: false`, `Preservada: 12 %`. |
| Etapa 01: preencher previsões, evidências e respostas de `docs/decisoes.md` e este registro. | Aceita como rascunho, a revisar com minhas palavras. | As evidências foram tiradas da saída real de `make run` e de uma consulta de leitura zero x chave ausente. | Conferi cada linha da tabela com a saída dos comandos antes do commit. |

Não envie código que não consiga explicar. Em avaliação, prepare-se para defender uma comparação, uma regra de duplicata e uma decisão sobre memória.
