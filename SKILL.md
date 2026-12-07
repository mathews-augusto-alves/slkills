---
name: escrever-teste
description: Escreve, altera ou revisa teste unitário Java (JUnit 5, Mockito). Use ao criar ou alterar teste, cobrir um caso, revisar se um teste segue o padrão, e também ao implementar feature ou corrigir bug que precise de teste.
---

# Escrever teste

Esta skill cobre só teste unitário, em qualquer aplicação do ecossistema. Teste de integração e de slice (`@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, Testcontainers) fica fora dela. Ela não carrega regra de negócio, rota nem pacote de nenhum projeto.

Um bom teste unitário é rápido, isolado, repetível e passa ou falha sem conferência manual. As seções abaixo dizem como chegar nisso.

## Antes de escrever

Use o que o projeto já tem: versão do JUnit, Mockito, AssertJ ou Hamcrest, padrão de nomes e de pastas. Não adicione dependência.

O resultado esperado vem da regra de negócio, do contrato ou do pedido da tarefa, não do que o código faz hoje. Se o código diverge do esperado, não ajuste o teste para passar: aponte a divergência.

Em correção de bug, escreva primeiro o teste que reproduz o bug e veja-o falhar. Só depois corrija.

## Como escrever

Cada teste segue preparação, ação e verificação, nessa ordem.

O nome do método diz a situação e o resultado esperado, no idioma do código, sem prefixo como `test`, `deve` ou `should`. Exemplo: `semIdentidadeResponde401`.

Cada teste verifica um comportamento. Várias verificações sobre o mesmo resultado cabem no mesmo teste. Entradas diferentes para o mesmo comportamento viram `@ParameterizedTest`, não verificações em sequência.

Quando falha, o teste mostra o caso que quebrou, não só que algo deu errado. Compare o valor produzido com o esperado. Não use `assertTrue` sobre uma condição calculada no próprio teste nem sobre uma flag que o teste preenche.

## Cenários

Verifique o resultado visível: o valor devolvido, o efeito observável ou o erro que o código produz. Cubra o caminho de sucesso e cada erro que a unidade lança ou trata. Em condição composta, cada parte que muda o resultado tem seu caso.

O caminho de sucesso sozinho não basta. Em comparação, faixa ou cálculo, cada limite tem caso no valor do limite, logo abaixo e logo acima. Zero, vazio e nulo têm caso: se a unidade aceita o valor, verifique o resultado; se a própria unidade rejeita, verifique a rejeição. Em arredondamento ou valor monetário, verifique o valor exato, inclusive a escala quando ela faz parte do contrato.

Em exceção, verifique o tipo e o dado que identifica o erro (mensagem, código ou status), não só que algo foi lançado.

## Dados

O contrato com quem está fora, como nome de cabeçalho, rota, campo ou status, aparece literal no teste. Não reuse a constante do código de produção: se ela mudar, o teste muda junto e não acusa a quebra.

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
