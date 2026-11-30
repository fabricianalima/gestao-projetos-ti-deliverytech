# Modelos de Gestão: Tradicional x Ágil

## 1. Introdução

Os modelos de gestão orientam como um projeto será planejado, executado, acompanhado e entregue.

Na área de Tecnologia da Informação, duas abordagens bastante conhecidas são o modelo tradicional, também chamado de Cascata (_Waterfall_), e o modelo ágil (_Agile_).

A principal diferença está na maneira como o trabalho é organizado e como as mudanças são tratadas durante o desenvolvimento do projeto.

- **Modelo tradicional:** trabalha com etapas sequenciais e planejamento antecipado.
- **Modelo ágil:** trabalha com ciclos curtos, entregas incrementais e adaptação contínua.

A escolha da abordagem deve considerar as características, os objetivos e as necessidades do projeto.

## 2. Modelo Tradicional — Cascata (Waterfall)

O modelo Cascata é uma abordagem sequencial de gerenciamento de projetos. As etapas são organizadas em uma sequência, na qual uma fase é concluída antes do avanço para a próxima.

### 2.1. Etapas do modelo

1. **Coleta de requisitos:** identificação e documentação das necessidades do projeto.
2. **Planejamento:** definição do escopo, cronograma, recursos e demais aspectos necessários.
3. **Execução:** desenvolvimento do que foi planejado.
4. **Testes:** verificação de conformidade e funcionamento do produto.
5. **Entrega:** disponibilização do produto ou solução.

### 2.2. Características

- Planejamento realizado de forma antecipada.
- Etapas organizadas sequencialmente.
- Requisitos definidos antes do início da execução.
- Mudanças podem exigir revisões no planejamento e nas etapas já concluídas.
- Entrega geralmente concentrada ao final do ciclo de desenvolvimento.

### 2.3. Exemplo prático

Imagine que a DeliveryTech optasse pelo modelo Cascata.

Antes de iniciar o desenvolvimento, a equipe realizaria o levantamento dos requisitos de todo o aplicativo, incluindo cadastro, login, restaurantes, cardápios, carrinho, pagamentos e funcionalidades dos entregadores.

Após a definição dos requisitos, seria elaborado o planejamento completo. Em seguida, a equipe executaria o desenvolvimento, realizaria os testes e prepararia a entrega.

Essa abordagem pressupõe maior estabilidade dos requisitos e pode ser adequada quando o projeto possui necessidades bem definidas e poucas mudanças esperadas.

## 3. Modelo Ágil (Agile)

O modelo ágil é uma abordagem de desenvolvimento baseada em ciclos curtos de trabalho, adaptação e entregas frequentes.

Em vez de esperar que todo o projeto esteja concluído para entregar o produto, a equipe trabalha em partes menores e disponibiliza incrementos funcionais ao longo do desenvolvimento.

### 3.1. Desenvolvimento iterativo e incremental

Dois conceitos são fundamentais para compreender o modelo ágil:

**Iterativo:** significa trabalhar em ciclos sucessivos, nos quais a equipe pode avaliar resultados, aprender e aperfeiçoar o produto.

**Incremental:** significa acrescentar novas funcionalidades ou partes do produto a cada ciclo, ampliando gradualmente aquilo que já foi desenvolvido.

Em conjunto, essas características permitem que o produto evolua continuamente.

### 3.2. Características

- Desenvolvimento organizado em ciclos curtos.
- Entregas frequentes de partes funcionais do produto.
- Feedback contínuo dos clientes e stakeholders.
- Adaptação às mudanças e às novas necessidades.
- Colaboração entre os envolvidos.
- Melhoria contínua do produto e do processo de trabalho.

Uma das principais vantagens da abordagem ágil é a flexibilidade para responder às mudanças, característica especialmente importante em projetos de TI.

### 3.3. Exemplo prático

Na DeliveryTech, o desenvolvimento poderia ser organizado em ciclos, com entregas incrementais:

| Ciclo    | Exemplo de entrega                                                |
| -------- | ----------------------------------------------------------------- |
| Sprint 1 | Cadastro e login de usuários                                      |
| Sprint 2 | Listagem de restaurantes e cardápios                              |
| Sprint 3 | Carrinho e finalização de pedidos                                 |
| Sprint 4 | Painel básico dos restaurantes e funcionalidades dos entregadores |

_Exemplo didático de organização. A divisão acima não representa um cronograma oficial definido na apostila._

Ao final de cada ciclo, a equipe pode demonstrar o incremento desenvolvido, receber feedback e identificar ajustes para as próximas entregas.

## 4. Comparação entre os modelos

| Característica  | Tradicional (Cascata)                 | Ágil                             |
| --------------- | ------------------------------------- | -------------------------------- |
| Planejamento    | Mais antecipado                       | Contínuo e adaptativo            |
| Organização     | Etapas sequenciais                    | Ciclos curtos                    |
| Desenvolvimento | Concentrado nas etapas previstas      | Iterativo e incremental          |
| Entregas        | Geralmente ao final                   | Frequentes                       |
| Mudanças        | Podem exigir revisões no planejamento | Incorporadas de forma adaptativa |
| Feedback        | Em etapas definidas                   | Contínuo                         |
| Foco            | Execução conforme o planejamento      | Entrega de valor e adaptação     |

**Importante:** não existe um modelo universalmente melhor. A escolha depende do contexto, da estabilidade dos requisitos, das características do produto e das necessidades dos stakeholders.

## 5. Manifesto Ágil

O Manifesto Ágil foi criado em 2001 e representa uma mudança na maneira de pensar o desenvolvimento de software e a gestão do trabalho.

Ele estabelece quatro valores fundamentais:

### 5.1. Os quatro valores

**1. Indivíduos e interações acima de processos e ferramentas**

Valoriza a comunicação, a colaboração e o relacionamento entre as pessoas envolvidas no projeto.

**2. Software funcionando acima de documentação extensa**

Prioriza a entrega de software funcional, sem desconsiderar a importância da documentação necessária.

**3. Colaboração com o cliente acima da negociação de contratos**

Valoriza a participação do cliente durante o desenvolvimento, permitindo compreender necessidades e validar entregas.

**4. Responder a mudanças acima de seguir um plano fixo**

Reconhece que necessidades e prioridades podem mudar. A equipe deve conseguir adaptar o trabalho diante de novas informações.

Esses valores não significam que processos, ferramentas, documentação, contratos ou planejamento sejam dispensáveis. Significam que os elementos à esquerda recebem maior valorização.

### 5.2. Os 12 princípios ágeis

Os quatro valores são complementados por 12 princípios que orientam o comportamento das equipes.

| Nº  | Princípio                             | Significado prático                                                     |
| --- | ------------------------------------- | ----------------------------------------------------------------------- |
| 1   | Satisfação do consumidor              | Priorizar a satisfação do cliente por meio de entregas de valor.        |
| 2   | Aceitar bem as mudanças               | Receber mudanças como oportunidades de melhorar o produto.              |
| 3   | Entregas frequentes                   | Disponibilizar software funcional em intervalos regulares.              |
| 4   | Trabalhar em conjunto                 | Manter colaboração entre negócio e desenvolvimento.                     |
| 5   | Confiar e apoiar as pessoas           | Criar um ambiente com confiança, suporte e motivação.                   |
| 6   | Conversas face a face                 | Priorizar a comunicação direta e eficiente.                             |
| 7   | Software funcionando                  | Considerar o produto funcional como uma medida importante de progresso. |
| 8   | Desenvolvimento sustentável           | Manter um ritmo de trabalho sustentável ao longo do projeto.            |
| 9   | Atenção contínua à excelência técnica | Buscar qualidade técnica e bons padrões de desenvolvimento.             |
| 10  | Manter a simplicidade                 | Evitar trabalho desnecessário e priorizar soluções simples.             |
| 11  | Times auto-organizados                | Permitir que as equipes organizem seu trabalho e encontrem soluções.    |
| 12  | Refletir e ajustar                    | Avaliar periodicamente o trabalho e buscar melhorias.                   |

## 6. Aplicação dos modelos na DeliveryTech

A apostila apresenta a DeliveryTech como uma startup em fase inicial, com as seguintes características:

- Equipe pequena, entre 5 e 8 pessoas.
- Mercado competitivo.
- Necessidade de lançar um MVP em 3 meses.
- Orçamento limitado.
- Necessidade de receber feedback constantemente.
- Equipe sem experiência anterior com Scrum.
- Interesse do CEO em adotar metodologias ágeis desde o início.

### 6.1. Por que a abordagem ágil é adequada?

Considerando esse cenário, a abordagem ágil é adequada porque permite:

- Desenvolver o produto em partes menores.
- Entregar funcionalidades progressivamente.
- Validar as funcionalidades com usuários e stakeholders.
- Receber feedback e ajustar prioridades.
- Identificar problemas mais cedo.
- Concentrar os esforços nas funcionalidades essenciais para o MVP.

### 6.2. Roadmap da DeliveryTech

A apostila apresenta um roadmap dividido em três fases:

| Fase                                 | Período      | Objetivo       |
| ------------------------------------ | ------------ | -------------- |
| Fase 1 — MVP                         | 0 a 3 meses  | Viabilidade    |
| Fase 2 — Crescimento e diferenciação | 3 a 6 meses  | Valor          |
| Fase 3 — Inovação e escala           | 6 a 12 meses | Escalabilidade |

**Fase 1 — MVP**

Funcionalidades previstas:

- Cadastro e login de usuários.
- Listagem de restaurantes parceiros.
- Cardápio com categorias de produtos.
- Carrinho de compras e finalização do pedido.
- Painel básico para os restaurantes gerenciarem pedidos.
- Entregador recebe e aceita pedidos.

O foco é disponibilizar uma primeira versão funcional para avaliar a aceitação do público e corrigir os primeiros problemas.

**Fase 2 — Crescimento e diferenciação**

Inclui funcionalidades como recomendações por inteligência artificial, histórico de pedidos, pontos e cashback, cupons, avaliações e comentários nos restaurantes e login social.

**Fase 3 — Inovação e escala**

Inclui otimização de rotas, chat entre cliente e entregador, chatbot, entregas em grupo, painel avançado e relatórios em tempo real.

### 6.3. Exemplo de adaptação a mudanças

Imagine que, durante o desenvolvimento do MVP, o CEO solicite a inclusão de avaliações de restaurantes.

A inclusão de uma nova funcionalidade pode afetar o escopo, o prazo, os recursos, o orçamento, a qualidade e os riscos do projeto.

Como o prazo de três meses é uma restrição, a equipe precisa avaliar as prioridades e os impactos da mudança.

Uma alternativa é manter as funcionalidades essenciais do MVP e deixar as avaliações para uma fase posterior, caso os stakeholders concordem com essa priorização.

Essa decisão permite preservar o foco da primeira entrega, sem comprometer a qualidade ou sobrecarregar a equipe.

## 7. Conclusão

O modelo tradicional e o modelo ágil possuem formas diferentes de organizar e conduzir projetos.

O modelo Cascata prioriza o planejamento antecipado e a execução sequencial das etapas. Já a abordagem ágil valoriza ciclos curtos, entregas incrementais, colaboração e adaptação às mudanças.

No contexto da DeliveryTech, a abordagem ágil é adequada às necessidades de uma startup que precisa validar um produto novo, trabalhar com recursos limitados e incorporar feedback constantemente.

O Manifesto Ágil complementa essa abordagem ao estabelecer valores e princípios que orientam a colaboração, a entrega de valor e a melhoria contínua.

## 8. Referências

- Apostila do curso Gestão de Projetos de TI — FAT. Conteúdo: Modelos de Gestão: Tradicional vs. Ágil; Manifesto Ágil; Roadmap do Projeto DeliveryTech.
- Manifesto Ágil — valores e princípios apresentados no material didático da disciplina.
