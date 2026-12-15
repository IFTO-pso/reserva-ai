<div align="center" style="text-align: center;">

# Reserva AI — projeto didático

![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-9.x-FF2D20?logo=laravel&logoColor=white)
![LTP](https://img.shields.io/badge/LTP-3-4B556)
![IA / LLM](https://img.shields.io/badge/IA-LLM-6E40C9)

![img](/public/print.png)

</div>

## Resumo do projeto

O Reserva AI é um projeto didático da disciplina **Linguagens e Técnicas de Programação III**, voltado ao estudo do desenvolvimento de aplicações com **Laravel**, arquitetura **MVC** e apoio de inteligência artificial.

A aplicação exemplifica um sistema interno para a equipe responsável cadastrar, consultar, alterar e remover equipamentos e reservá-los para datas e horários específicos. O projeto permite estudar desde a definição de requisitos até a implementação, os testes e a revisão do resultado.

O documento de especificação apresenta um exemplo inicial centrado no cadastro de equipamentos. A aplicação aqui desenvolvida amplia esse escopo com reservas e suas regras de negócio; para entender as decisões tomadas durante o desenvolvimento, consulte também o histórico.

## Objetivos de aprendizagem

- Identificar requisitos funcionais, não funcionais e regras de negócio.
- Relacionar models, views, controllers, rotas e migrations em uma aplicação Laravel.
- Preparar contexto, restrições e critérios de aceitação para solicitar apoio de IA.
- Revisar as sugestões da IA e verificar o comportamento com testes e inspeção da aplicação.
- Comparar a especificação com o código e registrar decisões ou diferenças de escopo.

## Principais requisitos e funcionalidades

### Equipamentos

- Listagem com nome, número de patrimônio, categoria e situação (com aviso de lista vazia), busca por nome/patrimônio e filtro por situação.
- Cadastro, consulta, edição e exclusão (com página de confirmação).
- Categorias fixas: Informática, Audiovisual, Ferramentas e Outros.
- Situações permitidas: **Disponível**, **Em manutenção** e **Fora de uso**. No cadastro, a situação inicial é Disponível, salvo se outra opção válida for escolhida.
- Número de patrimônio obrigatório e único (validação no servidor e índice `UNIQUE` no banco). Aceita letras, números, ponto, hífen e barra; zeros à esquerda são preservados. Na edição, o patrimônio do próprio equipamento não é considerado duplicado.
- A consulta mostra a ocupação atual e as próximas reservas.
- Um equipamento com reservas futuras ou em andamento não pode mudar para manutenção/fora de uso até que elas sejam canceladas.
- Um equipamento com qualquer histórico de reservas (inclusive canceladas) não pode ser excluído; use a situação "Fora de uso".

### Reservas

- Listagem, cadastro e consulta de reservas. Cada reserva tem equipamento, nome do responsável, início e fim.
- Somente equipamentos com situação Disponível podem ser reservados.
- O início não pode estar no passado e o fim deve ser posterior ao início.
- Períodos sobrepostos para o mesmo equipamento são recusados; reservas consecutivas são permitidas (o fim é exclusivo: uma reserva até 10:00 não conflita com outra a partir de 10:00).
- Reservas futuras ou em andamento podem ser canceladas (com confirmação). O registro é mantido no histórico com a data do cancelamento e o período é liberado. Reservas não podem ser editadas.
- Estados exibidos: Futura, Em andamento, Encerrada e Cancelada.
- Todos os horários usam o fuso `America/Sao_Paulo` (entrada, armazenamento e exibição).

### Requisitos não funcionais e segurança

- A interface deve funcionar em navegadores atuais, em computadores e celulares, e apresentar mensagens de validação claras.
- A situação dos equipamentos e o estado das reservas são apresentados com texto e ícone, não apenas com cor.
- Todos os formulários usam proteção CSRF do Laravel (`@csrf`) e todas as entradas são validadas no servidor.
- Valores informados pelos usuários são exibidos com escape padrão do Blade (`{{ }}`).
- Reservas, mudanças de situação, exclusões e cancelamentos bloqueiam a linha do equipamento (`SELECT ... FOR UPDATE`) dentro de uma transação, evitando reservas sobrepostas em requisições simultâneas.
- **Não há login.** O sistema é destinado ao uso interno: qualquer pessoa com acesso à aplicação pode executar todas as operações. Publique-o apenas em rede interna/restrita.

## Materiais didáticos e referências

- [Documento de especificação — exemplo de reserva de equipamentos](<Cópia de TEMPLATE_LTP3_DOCUMENTAÇÃO.md>): apresenta o problema, os requisitos do cadastro, requisitos técnicos e ideias futuras. Use-o como ponto de partida e compare-o com as funcionalidades atuais descritas acima.
- [IA no desenvolvimento de software: práticas de engenharia, preparação do prompt e Spec-Driven Development](<IA NO DESENVOLVIMENTO DE SOFTWARE_ Práticas de engenharia, preparação do prompt e Spec-Driven Development.md>): material de apoio sobre XP, TDD, preparação de prompts, SDD e supervisão humana. Inclui um modelo de prompt e referências para aprofundamento.
- [Histórico de desenvolvimento](HISTORICO-DESENVOLVIMENTO.md): registra o prompt original, decisões, etapas e verificações relatadas durante a construção. Os resultados e pendências ali descritos correspondem àquele momento, não substituindo uma nova execução dos testes.

### Sugestão de estudo

1. Leia a especificação e identifique o problema, os requisitos e o que ficou fora do escopo inicial.
2. Leia o material sobre IA e observe como contexto, critérios de aceitação e restrições tornam um prompt verificável.
3. Examine o prompt e as decisões no histórico; compare-os com os requisitos atuais e a implementação.
4. Configure e execute a aplicação. Experimente um cadastro válido, um patrimônio duplicado e reservas com períodos sobrepostos e consecutivos.
5. Analise e execute os testes disponíveis; para uma melhoria proposta, defina requisitos e critérios de aceitação antes de pedir apoio à IA. Revise e teste as alterações.

> A IA é uma ferramenta de apoio: a equipe continua responsável por decisões, revisão, segurança e validação. Não inclua senhas, tokens ou dados sensíveis em prompts.

## Tecnologias

- PHP e Laravel 9, com Eloquent e Blade.
- MySQL com InnoDB para persistência.
- Tailwind CSS 3 e Laravel Mix para os estilos e assets.
- Composer, Node.js e npm para gerenciamento de dependências e compilação.

## Pré-requisitos

- PHP 8.0 ou superior, com as extensões `pdo_mysql`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json` e `fileinfo`
- Composer 2
- Node.js e npm (para compilar o CSS com Laravel Mix + Tailwind CSS 3)
- **MySQL** 5.7 ou superior (recomendado 8.x), com motor InnoDB

## Instalação

No diretório do projeto (exemplos para PowerShell no Windows; no PowerShell use `npm.cmd` caso a política de execução bloqueie `npm`):

```powershell
composer install
npm install
copy .env.example .env
php artisan key:generate
```

## Configuração

1. Crie o banco no MySQL (ajuste nome e usuário conforme seu ambiente):

   ```sql
   CREATE DATABASE reserva_ai CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. Edite o `.env` com os dados da conexão:

   ```dotenv
   APP_NAME="Reserva AI"
   APP_URL=http://localhost:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=reserva_ai
   DB_USERNAME=seu_usuario
   DB_PASSWORD=sua_senha
   ```

3. Crie as tabelas:

   ```powershell
   php artisan migrate
   ```

4. Compile os assets (CSS com Tailwind e fontes locais):

   ```powershell
   npm run production
   ```

   Durante o desenvolvimento, use `npm run watch` para recompilar automaticamente.

## Execução

```powershell
php artisan serve
```

Acesse <http://localhost:8000>. A página inicial redireciona para a lista de equipamentos.

## Testes

Os testes que usam o banco **apagam e recriam as tabelas** (`RefreshDatabase`). Use sempre um banco MySQL exclusivo para testes, nunca o banco de uso.

1. Crie um banco exclusivo, por exemplo `reserva_ai_test`, com um usuário restrito a ele.
2. Copie o exemplo (o arquivo `.env.testing` é ignorado pelo Git):

   ```powershell
   copy .env.testing.example .env.testing
   ```

3. Edite o `.env.testing` e configure a conexão para o banco exclusivo de testes. Confirme especialmente `DB_DATABASE`, `DB_USERNAME` e `DB_PASSWORD` antes de continuar. Gere a chave:

   ```powershell
   php artisan key:generate --env=testing
   ```

4. Execute:

   ```powershell
   php artisan test
   ```

   Testes que não usam banco (regras do model, proteção CSRF e campos obrigatórios) podem ser executados isoladamente:

   ```powershell
   php artisan test --testsuite=Unit
   php artisan test tests/Feature/SegurancaFormulariosTest.php
   ```

## Arquitetura e estrutura

No MVC, os **models** representam os dados e suas regras; os **controllers** recebem requisições e coordenam as operações; e as **views** apresentam as informações. As rotas ligam as URLs aos controllers, enquanto as migrations definem a estrutura do banco.

| Parte | Onde estudar |
| --- | --- |
| Models | [`app/Models/Equipamento.php`](app/Models/Equipamento.php), [`app/Models/Reserva.php`](app/Models/Reserva.php) |
| Migrations | [`database/migrations/`](database/migrations/) |
| Controllers | [`app/Http/Controllers/EquipamentoController.php`](app/Http/Controllers/EquipamentoController.php), [`ReservaController.php`](app/Http/Controllers/ReservaController.php) |
| Rotas | [`routes/web.php`](routes/web.php) |
| Views | [`resources/views/`](resources/views/) — layouts, equipamentos, reservas e parciais |
| Estilos e compilação | [`resources/css/app.css`](resources/css/app.css), [`tailwind.config.js`](tailwind.config.js), [`webpack.mix.js`](webpack.mix.js) |
| Traduções | [`lang/pt_BR/`](lang/pt_BR/) |
| Testes | [`tests/Unit/`](tests/Unit/), [`tests/Feature/`](tests/Feature/) |

Para acompanhar um fluxo, comece em uma rota de [`routes/web.php`](routes/web.php), identifique o método do controller e veja como ele usa o model e retorna uma view.

## Planejamento de ideias futuras

As ideias abaixo vêm do backlog do [documento de especificação](<Cópia de TEMPLATE_LTP3_DOCUMENTAÇÃO.md>) e **não estão implementadas**. O filtro por **situação**, citado no backlog, já existe na aplicação. Cada item é um ponto de partida: antes de codificar, definam requisitos e critérios de aceitação, e escrevam os testes junto com a implementação.

| # | Ideia | Objetivo | Planejamento sugerido | Onde mexer | Dificuldade |
| --- | --- | --- | --- | --- | --- |
| 1 | Filtro por categoria | Listar equipamentos de uma categoria (Informática, Audiovisual, Ferramentas, Outros). | Adicionar o parâmetro `categoria` na busca da listagem, combinável com busca e situação; incluir o campo no formulário de filtros; manter o filtro na paginação/links. | `EquipamentoController`, `resources/views/equipamentos/` | Baixa |
| 2 | Histórico de alterações | Registrar quem/quando/o quê mudou em equipamentos (cadastro, edição, mudança de situação). | Criar migration e model de log (equipamento, campo, valor antigo e novo, data); gravar no controller dentro da mesma transação; exibir o histórico na consulta do equipamento. | Nova migration/model, `EquipamentoController`, view de consulta | Média |
| 3 | Exportação de inventário | Baixar a lista de equipamentos em CSV. | Criar rota e método que respeite os filtros atuais; gerar o CSV em streaming com cabeçalho em português e codificação UTF-8; manter zeros à esquerda do patrimônio. | `routes/web.php`, `EquipamentoController`, botão na listagem | Média |
| 4 | Empréstimo e devolução | Registrar a retirada e a devolução de um equipamento reservado. | Definir regras (quem pode retirar, retirada só dentro da reserva, devolução com data/hora e observação); adicionar campos ou tabela de empréstimos ligada à reserva; novos estados (Retirada, Devolvida, Atrasada); atualizar a ocupação do equipamento. | Migration, `Reserva`, `ReservaController`, views de reservas | Alta |
| 5 | Autenticação e permissões por perfil | Restringir o acesso e as operações (ex.: administrador e usuário comum). | Usar o scaffolding de autenticação do Laravel (Breeze); criar o campo de perfil; proteger as rotas com middleware e policies; definir o que cada perfil pode fazer; associar a reserva ao usuário. Atualizar a seção de segurança do README, hoje sem login. | `routes/web.php`, middleware/policies, migrations, views | Alta |

### Como dar continuidade

1. Escolham uma ideia (recomenda-se começar pelas de dificuldade baixa/média) e abram uma *issue* ou *branch* para ela.
2. Escrevam o escopo, as regras de negócio e os critérios de aceitação; se usarem IA, incluam esse contexto no prompt.
3. Sigam a ordem Model → Migration → Controller → View, como no [histórico](HISTORICO-DESENVOLVIMENTO.md).
4. Adicionem testes em [`tests/Feature/`](tests/Feature/) ou [`tests/Unit/`](tests/Unit/) e executem `php artisan test` (com o banco de testes exclusivo).
5. Revisem o resultado, atualizem este README (requisitos e esta seção) e registrem decisões e diferenças de escopo.

## Identidade visual

- Paleta: verde escuro `#00523D`, verde-claro pastel `#D6F2C2`, verde-limão `#8DE55D`, amarelo-esverdeado `#D3F452`, verde intenso `#038E39`, branco `#FFFFFF` e roxo complementar `#2E1E3D`.
- Tipografia: Baloo 2 (títulos), Montserrat (subtítulos) e Nunito Sans (textos), servidas localmente em `public/fonts` sob a licença SIL Open Font License (arquivos `OFL-*.txt`).
- Ícones e ilustrações são SVGs próprios, sem bibliotecas externas.
- A situação dos equipamentos e o estado das reservas sempre aparecem com texto e ícone, não apenas com cor.

## Observação sobre dependências de front-end

O `package.json` fixa o `webpack` em `5.103.0` (campo `overrides`), pois versões mais recentes removeram um módulo usado pelo Laravel Mix 6 e quebram o build.
