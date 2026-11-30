# **IA NO DESENVOLVIMENTO DE SOFTWARE: Práticas de engenharia, preparação do prompt e *Spec-Driven Development***

**Material de apoio para compreender como orientar, acompanhar e validar a construção de software com assistentes de IA.**

## Ideia Central

A IA pode acelerar a produção de código, testes, documentação e tarefas repetitivas. A qualidade, porém, depende de contexto claro, decisões humanas, critérios verificáveis e revisão contínua.

## Neste material

* XP, pareamento com IA e desenvolvimento guiado por testes (TDD).

* O que a IA tende a fazer bem e onde exige supervisão.

* O que levantar antes de escrever um prompt de desenvolvimento.

* Um modelo de prompt que amplia os princípios e especificações do projeto.

* O conceito de SDD, seu fluxo de trabalho, exemplo e limites.

# **1\. IA no desenvolvimento: colaboração com responsabilidade**

Um assistente de programação pode funcionar como **parceiro de trabalho**: recebe contexto, propõe soluções, gera ou modifica código, sugere testes e ajuda a investigar erros. Essa colaboração não transfere para a ferramenta a responsabilidade por requisitos, arquitetura, segurança ou adequação ao domínio. A pessoa desenvolvedora continua definindo o problema, estabelecendo limites, avaliando consequências e aceitando ou rejeitando as propostas.

A frase **“o humano decide o quê; a IA ajuda com o como”** é uma boa regra didática, desde que não seja interpretada como uma divisão absoluta. A IA também pode sugerir alternativas de solução; cabe à pessoa decidir se elas fazem sentido e se respeitam os objetivos e restrições do projeto.

## 

## 1.1 XP como conjunto de práticas úteis

*Extreme Programming* (XP) é um framework ágil com práticas de engenharia que reforçam feedback frequente, simplicidade, testes, integração contínua, pequenas entregas, refatoração e **programação em par**. Não se resume a uma sequência linear de cinco fases. Para explicar o ciclo de trabalho com IA, podemos usar análise, planejamento, execução, testes e revisão como uma síntese didática que se repete em iterações.

Na programação em par tradicional, duas pessoas trabalham juntas: uma conduz a escrita e a outra acompanha, questiona e observa. Com a IA, pode-se adaptar a dinâmica: a pessoa atua como condutora e revisora; a ferramenta propõe ou executa alterações. Essa adaptação lembra o pareamento, mas não é idêntica à prática original de XP, porque a IA não compartilha responsabilidade profissional nem substitui a comunicação e o julgamento de uma equipe humana.

### Papéis Na Demonstração

**Pessoa:** explica o problema, define prioridades e restrições, revisa o plano, roda a aplicação e decide se o resultado atende.

**IA:** propõe opções, escreve partes do código, gera testes, explica erros e realiza alterações delimitadas.

## 1.2 TDD: testar para orientar a implementação

TDD significa *Test-Driven Development* — desenvolvimento orientado por testes, não “Test Drive Development”. A ideia é escrever primeiro um teste que descreve o comportamento desejado e, em seguida, implementar o mínimo necessário para fazê-lo passar. O ciclo clássico é *Red–Green–Refactor*: teste falha; código faz o teste passar; código é reorganizado mantendo os testes aprovados.

| Etapa | O que acontece | Exemplo: cadastro de chamado |
| :---- | :---- | :---- |
| Red | Escreve-se um teste que falha porque o comportamento ainda não existe. | Testar que um título vazio impede o cadastro. |
| Green | Implementa-se a mudança mínima para passar o teste. | Adicionar validação e mensagem de erro. |
| Refactor | Melhora-se a estrutura sem alterar o comportamento coberto. | Extrair a validação para uma função clara e reutilizável. |

A IA pode ajudar a propor casos de teste e automatizar a escrita, mas testes gerados também podem estar incompletos ou validar uma interpretação equivocada do requisito. A pessoa deve conferir se o teste representa o comportamento esperado, incluir casos de erro e executar os testes de fato. Uma suíte grande não garante qualidade se estiver testando a coisa errada.

# **2\. Onde a IA ajuda — e onde pede supervisão**

Entre as **atividades consideradas produtivas** estão *boilerplate (padrões de código)* e *scaffolding (códigos automatizados)*, testes, refatorações mecânicas, pesquisa técnica contextual e aplicação consistente dos padrões já existentes. Existem **riscos nas decisões** arquitetônicas por parte da IA, lacunas de conhecimento de domínio, respostas genéricas quando faltam instruções, pouca antecipação de controles de segurança e ausência de priorização crítica.

### **Pontos Fortes (Onde a IA se destaca):**

* **Criação de *boilerplate* e *scaffolding***: gera *jobs*, serviços, testes e *migrations* de forma extremamente rápida.  
* **Geração de testes**: demonstra excelente capacidade para mapear edge cases e estruturar coberturas abrangentes.  
* **Refatoração mecânica**: executa extração de métodos, renomeação e reorganização de código entre arquivos com agilidade e precisão.  
* **Pesquisa técnica contextual**: oferece respostas diretas e acionáveis para dúvidas específicas (ex.: “como funciona a função getFullUsers?”) em poucos segundos.  
* **Manutenção da consistência**: respeita e reproduz fielmente as convenções de nomes, estruturas de teste e concerns pré-estabelecidos no projeto.

### **Limitações (Onde exige supervisão):**

* **Decisões arquiteturais**: tende ao *over-engineering*, demandando direcionamento e controle constante de um desenvolvedor humano.  
* **Conhecimento de domínio e especificidades**: desconhece particularidades técnicas pontuais, como o TLS *fingerprinting* do Yahoo ou sotaques específicos do *VoiceDesign* do *Qwen*.  
* **Falta de posicionamento próprio**: tende a suavizar respostas; prompts de personalidade resultam em saídas genéricas sem orientações diretas e explícitas.  
* **Segurança reativa**: limita-se a implementar as orientações fornecidas, sem propor proativamente camadas adicionais de proteção (como *rate limiting*, SSRF ou criptografia).  
* **Definição de prioridades**: atende às solicitações com o mesmo engajamento, sem questionar a viabilidade das tarefas ou sugerir a ordem ideal de execução.

### 

### Cuidado Com Segurança

Se a solicitação não mencionar proteção contra riscos pertinentes, o assistente pode não tratá-los. Considere autenticação, autorização, validação de entradas, exposição de dados, abuso de APIs, dependências, logs e segredos conforme o contexto. Nunca coloque chaves, senhas ou dados reais sensíveis no prompt.

# **3\. Antes de elaborar o prompt**

Um prompt de desenvolvimento é mais útil quando expressa decisões que a equipe já tomou e destaca o que ainda está em aberto. Antes de pedir código, organize o contexto abaixo. Em tarefas pequenas, nem todos os itens exigem um documento extenso; registre apenas o que afeta a solução e a forma de verificar o resultado.

* **Problema e usuário —** Quem tem a necessidade? Em que situação? O que hoje é difícil ou demorado?

* **Objetivo e resultado —** Que mudança concreta deve acontecer para o usuário ou para a organização?

* **Escopo e prioridade —** O que é indispensável nesta versão? O que ficará explicitamente para depois?

* **Requisitos funcionais —** Quais ações o sistema deve permitir e quais regras de negócio precisa cumprir?

* **Requisitos não funcionais —** Que expectativa existe para acessibilidade, desempenho, compatibilidade, segurança, privacidade e manutenção?

* **Critérios de aceitação —** Como alguém observará que o requisito foi cumprido? Inclua cenários válidos, inválidos e limites.

* **Contexto técnico —** Quais linguagens, frameworks, serviços, banco de dados, versões, arquivos e padrões já existem?

* **Dados e integrações —** Que dados entram, onde ficam, quem os acessa e quais sistemas externos participam?

* **Ambiente de execução —** Quais comandos iniciam, testam e compilam o projeto? Há restrições de sistema ou dependências?

* **Restrições e não objetivos —** O que não deve ser adicionado, alterado ou presumido? Quais escolhas devem permanecer com uma pessoa?

* **Evidência e validação —** Quais testes, inspeções manuais, verificações de acessibilidade ou análises de segurança devem ocorrer?

## 3.1 Transforme pedidos vagos em resultados verificáveis

| Pedido inicial | Lacuna | Versão mais verificável |
| :---- | :---- | :---- |
| “Faça um sistema de chamados.” | Não define usuário, fluxo, dados, escopo ou conclusão. | “Permita à equipe registrar título, descrição e prioridade, listar chamados e alterar seu estado. Nesta demonstração, não implemente autenticação nem envio de e-mail.” |
| “A tela deve ser acessível.” | A intenção é válida, mas falta explicitar comportamentos observáveis. | “Todos os campos têm rótulos; o fluxo pode ser operado por teclado; o foco é visível; o estado não é comunicado apenas por cor.” |
| “Use banco e testes.” | Não informa tecnologia, dados persistidos nem casos de teste. | “Use SQLite para persistir chamados. Teste criação válida, título vazio e transição de Aberto para Resolvido.” |

# **4\. Modelo de prompt ampliado**

O modelo abaixo preserva as duas partes centrais — **Princípios** e **Especificações** — e acrescenta critérios de aceitação e um modo de trabalho incremental. Os campos entre colchetes são orientações para preencher; remova ou adapte o que não se aplicar ao projeto.

### Papel E Objetivo

Atue como assistente de desenvolvimento. Ajude a construir \[produto/funcionalidade\] para \[usuário\], resolvendo \[problema\]. Não faça alterações antes de resumir seu entendimento e apontar dúvidas, riscos e hipóteses importantes.

### Princípios Do Projeto

* **1\. Objetivo:** \[problema, usuário, resultado esperado\].

* **2\. Como construir:** \[padrões, arquitetura existente, nomenclatura, testes, acessibilidade\].

* **3\. O que não fazer:** \[fora do escopo, bibliotecas proibidas, arquivos intocáveis, decisões que exigem aprovação humana\].

### Especificações

* **1\. Design:** \[cores, tipografia, layout, responsividade, estados e acessibilidade\].

* **2\. Requisitos funcionais:** \[ações e regras de negócio numeradas\].

* **3\. Requisitos não funcionais:** \[segurança, privacidade, desempenho, compatibilidade\].

* **4\. Tecnologias:** \[linguagem, framework, banco, serviços e versões; ou pedir recomendação\].

* **5\. Dados e integrações:** \[dados tratados, origem/destino, permissões e restrições\].

* **6\. Critérios de aceitação:** Dado \[contexto\], quando \[ação\], então \[resultado\].

### Forma De Trabalho

* **1\.** Leia o contexto do projeto e não substitua padrões existentes sem justificar.

* **2\.** Liste dúvidas e hipóteses; faça perguntas se a resposta mudar escopo, arquitetura ou segurança. Não invente credenciais, requisitos nem resultados de testes.

* **3\.** Proponha um plano curto e tarefas pequenas; aguarde revisão antes de mudanças amplas.

* **4\.** Implemente uma tarefa por vez e informe os arquivos alterados.

* **5\.** Execute os testes disponíveis; informe os comandos e resultados reais.

* **6\.** Compare a implementação com os critérios de aceitação e registre pendências.

* **7\.** Peça revisão humana para decisões de arquitetura, segurança e dados sensíveis.

### Dica De Uso

Não é obrigatório colocar tudo em uma única mensagem. Em projetos existentes, forneça primeiro o contexto persistente do repositório e depois descreva a funcionalidade atual. Para mudanças grandes, separe especificação, planejamento e implementação em etapas revisáveis.

# 

# **5\. SDD: desenvolvimento orientado por especificações**

## 5.1 Conceito

SDD é a sigla de *Spec-Driven Development*, traduzido aqui como desenvolvimento orientado por especificações. É uma abordagem em que especificações estruturadas descrevem o que o software deve fazer e orientam o planejamento, a implementação e a validação. Em fluxos assistidos por IA, a especificação oferece contexto compartilhado para que a ferramenta produza código e testes mais alinhados ao objetivo. A documentação não é um substituto do código executável: é um artefato de engenharia que deve ser revisado e mantido em coerência com o software.

O ponto principal não é escrever o maior prompt possível. É externalizar decisões importantes, reduzir pressupostos escondidos, separar o que o produto precisa fazer de como será implementado e manter rastreabilidade entre necessidade, plano, tarefa, código e verificação.

### Em Uma Frase

No fluxo improvisado, a conversa costuma saltar do pedido diretamente para o código. No SDD, a equipe explicita e revisa a especificação, planeja a solução, divide o trabalho, implementa e verifica a convergência com os requisitos.

## 5.2 O que SDD não significa

* Não significa produzir requisitos enormes e imutáveis antes de qualquer experimento. A especificação pode evoluir quando surgem novos conhecimentos.

* Não é sinônimo de *waterfall*. Planejar artefatos antes de uma implementação não impede ciclos curtos, feedback e mudança de escopo.

* Não é apenas pedir para a IA escrever uma documentação. A especificação precisa orientar decisões e ser conferida contra a implementação.

* Não garante que a IA esteja correta. Requisitos ambíguos, incorretos ou incompletos podem gerar código coerentemente errado.

* Não exige a ferramenta GitHub *Spec Kit*. SDD é uma abordagem; *Spec Kit* é uma ferramenta e conjunto de fluxos que a operacionaliza como exemplo.

## 

## 5.3 Artefatos e fluxo de trabalho

O fluxo atual de SDD apresentado pelo GitHub Spec Kit estabelece princípios do projeto uma vez e, para cada funcionalidade, percorre especificação, plano, tarefas, implementação e convergência. O time revisa cada artefato antes de avançar e pode voltar a etapas anteriores quando a validação revelar uma lacuna.

| Artefato / etapa | Pergunta orientadora | Conteúdo típico |
| :---- | :---- | :---- |
| Constituição / princípios | Quais regras duradouras orientam o projeto? | Qualidade, testes, acessibilidade, segurança, manutenibilidade e padrões de código. |
| Especificação | O que e por que construir? | Usuários, problema, resultados, cenários, regras, requisitos e critérios de aceitação; evitar antecipar escolhas técnicas sem necessidade. |
| Plano técnico | Como construir dentro das restrições? | Stack, arquitetura, integrações, dados, contratos, migrações, segurança e decisões técnicas. |
| Tarefas | Qual é a menor sequência verificável de trabalho? | Atividades pequenas, ordenadas e associadas a arquivos, dependências e testes. |
| Implementação | O código cumpre o plano e a especificação? | Mudanças incrementais com testes e revisão de diferenças. |
| Convergência | O resultado foi verificado contra os requisitos? | Testes, inspeções, discrepâncias, itens pendentes e atualização dos artefatos. |

Em projetos existentes, os princípios e documentos de contexto também podem descrever arquitetura atual, stack, estrutura de diretórios, comandos, padrões, variáveis de ambiente por nome, integrações, dificuldades conhecidas e checklists. Evite registrar valores secretos: documente nomes e finalidade das variáveis, nunca senhas ou tokens. O artigo enviado exemplifica uma especificação que cresceu junto com o projeto e serviu para reduzir perda de contexto em sessões futuras.

## 5.4 Como manter a especificação útil

* Escreva para decisões reais. Remova detalhes que não ajudam a implementar ou validar.

* Diferencie fatos existentes, requisitos aprovados, hipóteses e questões em aberto.

* Descreva exemplos e casos-limite, não apenas adjetivos como rápido, simples ou “seguro”.

* Vincule cada requisito importante a um critério de aceitação ou teste.

* Atualize a especificação quando uma decisão aprovada mudar; evite divergência entre documento e código.

* Registre por que escolhas relevantes foram tomadas quando isso evita repetir pesquisa ou debates.

* Faça revisão humana de testes, código, dependências, privacidade, acessibilidade e segurança.

* Use fluxos proporcionais: uma correção pequena pode exigir diagnóstico e teste, não um ciclo documental completo.

## 5.5 Exemplo aplicado: painel de chamados de TI

Imagine uma equipe que acompanha solicitações por mensagens e perde o histórico. A equipe decide criar um painel simples. Em vez de pedir “crie um sistema de chamados”, o fluxo SDD torna as decisões e as verificações explícitas:

* **1\. Especificação:** o atendente consegue registrar um chamado com título, descrição e prioridade; visualizar a lista; filtrar por estado; e mudar o estado entre Aberto, Em atendimento e Resolvido.

* **2\. Critérios:** um chamado válido aparece na lista como Aberto; um título vazio é recusado com mensagem clara; o filtro mostra apenas chamados do estado escolhido.

* **3\. Restrições:** nesta demonstração não haverá login, envio de e-mail nem backend. Os dados ficarão em memória ou armazenamento local — a escolha deve ser declarada.

* **4\. Plano:** definir a tecnologia, estruturar a interface, criar formulário e lista, implementar filtros e transições, então testar os cenários válidos e inválidos.

* **5\. Tarefas:** criar layout; implementar validação; cadastrar e exibir chamados; atualizar estado; adicionar testes; revisar responsividade e navegação por teclado.

* **6\. Convergência:** executar os testes e testar manualmente os critérios; registrar o que foi atendido, o que falta e se a especificação precisa ser ajustada.

Se a demonstração revelar que prioridade precisa afetar a ordenação, isso deve ser decidido e registrado como requisito ou melhoria futura. A IA não deve transformar uma suposição em regra silenciosa.

# 

# **Conclusão**

A IA torna mais rápida a produção de partes do software, mas não elimina o trabalho de entender o domínio, negociar requisitos, escolher prioridades e assumir responsabilidade pelo resultado. XP inspira ciclos de feedback e práticas técnicas; TDD transforma comportamentos esperados em verificações executáveis; uma especificação bem cuidada reduz perda de contexto. O SDD conecta essas ideias em um fluxo rastreável: especificar, planejar, dividir, implementar e verificar — com pessoas revisando as decisões e os resultados em todas as etapas.

# **Referências**

* \[1\] Akita On Rails. “Do zero à pós-produção em 1 semana: como usar IA em projetos de verdade — bastidores do The M.Akita Chronicles”. Relato de experiência do autor. https\://akitaonrails.com/2026/02/20/do-zero-a-pos-producao-em-1-semana-como-usar-ia-em-projetos-de-verdade-bastidores-do-the-m-akita-chronicles/

* \[2\] Agile Alliance. “Extreme Programming”. https\://agilealliance.org/glossary/xp/

* \[3\] Martin Fowler. “Test Driven Development”. https\://martinfowler.com/bliki/TestDrivenDevelopment.html

* \[4\] GitHub. “Spec Kit”. Repositório e fluxo oficial do toolkit para Spec-Driven Development. https\://github.com/github/spec-kit

* \[5\] Microsoft Developer. “Spec-driven development: Spec Kit”. https\://developer.microsoft.com/blog/spec-driven-development-spec-kit/

* \[6\] Thoughtworks. “Spec-driven development”. https\://www\.thoughtworks.com/en-us/insights/decoder/s/spec-driven-development

**Autoria do texto-base e das anotações:** Prof°. Esp. Marcos Raimundo.

**Correção e revisão editorial:** Manus AI.