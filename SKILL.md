Juntei tudo no SKILL.md. Estas são as mudanças desde a versão que você apresentou:

**Antes de escrever**

- Entrou a sua lista de quatro campos (Fonte, Decisão, Resultado visível, Dono), com os ajustes que combinamos:
  - é escrita no plano, uma linha por regra, e não no código;
  - "confirmação do dev" agora conta como fonte;
  - se o dono é outra unidade, a regra não é testada aqui, só simulada no mock.
- "Sem fonte, pare" virou "informe a lacuna e pergunte".
- As decisões saem da fonte e do código. Se uma decisão está no código e não tem fonte, também é lacuna.
- Os dois "aponte a divergência" viraram um só. A frase obscura virou "não escreva teste que confirme o comportamento que a fonte proíbe".
- "Use o que o projeto já tem" ganhou uma exceção: os nomes são sempre em inglês.

**Como escrever**

- Todo nome criado no teste é em inglês: classe, método, variável, fábrica e fonte de `@ParameterizedTest`. Testes antigos que a tarefa não tocou não são renomeados.
- Padrão de nome `<resultado>When<situação>`, com exemplos de BFF (`returns401WhenIdentityIsMissing`). A classe de teste leva o nome da classe testada mais `Test`.
- Saiu o prefixo `deve` da lista de proibidos, porque deixou de fazer sentido.

**Cenários**

- A regra virou uma lista de heurísticas por gatilho no código: decisão, limite, nulo/vazio, coleção, formato, ordem, dependência, mapeamento/repasse, estado, tempo e operação com inversa.
- Os gatilhos se aplicam a cada decisão listada em "Antes de escrever", e só os que existem na unidade. É isso que resolve o "se aplicável" do BFF.
- Limites, nulo/vazio e escala monetária, que antes eram parágrafos soltos, entraram na lista.

**Dados**

- Contrato externo (incluindo mensagem de erro) aparece literal, no idioma do contrato, sem tradução.

As seções Isolamento, Determinismo, O que não testar e Verificação final não mudaram.
