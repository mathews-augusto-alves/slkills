---
name: escrever-teste
description: Escreve, altera ou revisa teste unitário Java (JUnit 5, Mockito). Use ao criar ou alterar teste, cobrir um caso, revisar se um teste segue o padrão, e também ao implementar feature ou corrigir bug que precise de teste.
---
 
# Escrever teste
 
Esta skill cobre só teste unitário, em qualquer aplicação do ecossistema. Teste de integração e de slice (`@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, Testcontainers) fica fora dela. Ela não carrega regra de negócio, rota nem pacote de nenhum projeto.
 
Um bom teste unitário é rápido, isolado, repetível e passa ou falha sem conferência manual. As seções abaixo dizem como chegar nisso.
 
## Antes de escrever
 
Use o que o projeto já tem: versão do JUnit, Mockito, AssertJ ou Hamcrest, padrão de pastas. Não adicione dependência. O idioma dos nomes é a exceção: é sempre inglês (ver "Como escrever").
 
Antes de escrever o teste, liste no seu plano, uma linha por regra:
 
- Fonte: contrato, ADR, pedido da tarefa ou confirmação do dev.
- Decisão: a condição que separa um resultado de outro.
- Resultado visível: valor devolvido, efeito observável ou erro com o dado que o identifica (mensagem, código ou status).
- Dono: esta unidade ou outra.
 
As decisões saem da fonte, que diz o que deveria existir, e do código, que diz o que existe. Se o dono é outra unidade, não teste a regra aqui; simule o resultado dela no mock.
 
Sem fonte escrita, informe a lacuna e pergunte. Não deduza a regra do código atual. Uma decisão que está no código e não tem fonte também é lacuna: pergunte antes de testar.
 
O resultado esperado vem da fonte. Se o código diverge dela, inclusive por não aplicar uma condição que a fonte declara, aponte a divergência. Não escreva teste que confirme o comportamento que a fonte proíbe.
 
Em correção de bug, escreva primeiro o teste que reproduz o bug e veja-o falhar. Só depois corrija.
 
## Como escrever
 
Cada teste segue preparação, ação e verificação, nessa ordem.
 
Escreva em inglês todo nome que o teste cria: classe, método, variável, método de fábrica e fonte de `@ParameterizedTest`. Vale também quando o projeto tem nomes antigos em português. Não renomeie testes que a tarefa não tocou.
 
O nome do método diz o resultado esperado e a situação, sem prefixo como `test` ou `should`. Padrão: `<resultado>When<situação>`. Exemplos: `returns401WhenIdentityIsMissing`, `forwardsCorrelationIdWhenPresent`, `returns502WhenDownstreamFails`. A classe de teste leva o nome da classe testada mais `Test`.
 
Cada teste verifica um comportamento. Várias verificações sobre o mesmo resultado cabem no mesmo teste. Entradas diferentes para o mesmo comportamento viram `@ParameterizedTest`, não verificações em sequência.
 
Quando falha, o teste mostra o caso que quebrou, não só que algo deu errado. Compare o valor produzido com o esperado. Não use `assertTrue` sobre uma condição calculada no próprio teste nem sobre uma flag que o teste preenche.
 
## Cenários
 
Verifique o resultado visível: o valor devolvido, o efeito observável ou o erro que o código produz. O caminho de sucesso sozinho não basta.
 
Aplique os gatilhos abaixo a cada decisão listada em "Antes de escrever", venha ela da fonte ou do código. Use só os gatilhos que existem na unidade. Não invente caso para gatilho que o código não tem.
 
- Decisão (`if`, `switch`, condição composta): um caso por caminho e por parte da condição que muda o resultado.
- Comparação, faixa ou cálculo: no limite, logo abaixo e logo acima. Arredondamento e valor monetário com valor exato, inclusive a escala quando ela faz parte do contrato.
- Entrada opcional, objeto, `String` ou coleção: nulo, vazio e ausente. Se a unidade aceita, verifique o resultado; se rejeita, verifique a rejeição.
- Coleção: nenhum, um e vários elementos.
- Formato (data, documento, e-mail, enum): valor válido, malformado e desconhecido.
- Ordem (ordenação, paginação): a ordem do resultado e a borda da página.
- Chamada a dependência: resposta normal, vazia, erro e exceção, e o que a unidade faz com cada uma.
- Mapeamento ou repasse (DTO, cabeçalho, parâmetro, status): cada campo mapeado ou repassado, campo ausente e cada status de erro traduzido.
- Estado ou fluxo: cada transição válida e uma inválida.
- Tempo: antes, no e depois do instante relevante.
- Operação com inversa (converter e desconverter, serializar e desserializar): ida e volta devolvem o original.
 
Em exceção, verifique o tipo e o dado que identifica o erro (mensagem, código ou status), não só que algo foi lançado.
 
## Dados
 
O contrato com quem está fora, como nome de cabeçalho, rota, campo, mensagem de erro ou status, aparece literal no teste, no idioma em que o contrato está. Não traduza. Não reuse a constante do código de produção: se ela mudar, o teste muda junto e não acusa a quebra.
 
Dado repetido entre testes vai para um método ou classe de fábrica de teste. Cada teste mostra só o dado que importa para o caso.
 
O dado é sintético. Segredo, client id e client secret nunca aparecem com valor de produção.
 
## Isolamento
 
O teste sobe só a unidade. Cada dependência entra como mock ou stub do Mockito. Não sobe contexto Spring, banco, rede nem arquivo real.
 
Chame a unidade pela API pública. Configure no mock só o que o caso usa. Não mocke a classe sob teste nem objeto de valor ou DTO: use a instância real.
 
A verificação principal é o resultado visível. Use `verify` só quando a unidade não devolve nada e a interação é o próprio comportamento. Não verifique uma chamada que o stub configurado já garante.
 
## Determinismo
 
O teste não usa `Thread.sleep`, relógio real, data atual nem valor aleatório sem semente, e não depende da ordem entre testes. Tempo entra por `Clock` injetado, com instante fixo.
 
Não verifique a ordem das chamadas internas (`InOrder`), a menos que a ordem seja o comportamento.
 
## O que não testar
 
Não acesse método privado nem campo interno, nem por reflexão. Não teste o framework: injeção do Spring, serialização do Jackson, getter e setter do Lombok.
 
Não teste código gerado como se fosse escrito à mão, nem reproduza a lógica dele no teste. Se um mapper do MapStruct tem regra própria, teste essa regra.
 
Não revalide uma regra que pertence a outro sistema. Verifique o comportamento deste código.
 
## Verificação final
 
Rode os testes e veja todos passarem. Para cada comportamento novo, confirme que o teste falha quando o comportamento quebra: inverta a condição ou troque o retorno, rode e desfaça a alteração.
 
Não use `@Disabled`, não apague nem afrouxe teste que falha, e não altere código de produção só para facilitar o teste sem avisar.
 
A cobertura vem dos cenários acima, não de um número. Cubra só o código criado ou alterado nesta tarefa. Se a verificação de cobertura configurada no projeto falhar, ou se o relatório mostrar branch descoberto no código alterado, cubra o que for comportamento real. Se a lacuna estiver em código que você não alterou, ou em código sem comportamento próprio (gerado, getter, configuração), não escreva teste para ela: informe a lacuna e pare.
 
Não crie teste só para subir percentual. Não altere a configuração de cobertura nem adicione exclusões.
 
