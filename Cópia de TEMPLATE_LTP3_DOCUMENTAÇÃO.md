![][image1]

 INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DO TOCANTINS CAMPUS PARAÍSO DO TOCANTINS

CURSO DE BACHARELADO EM SISTEMAS DE INFORMAÇÃO

## 

# 

# 

# 

**DOCUMENTO DE ESPECIFICAÇÃO: EXEMPLO\_RESERVA DE EQUIPAMENTOS**

**DISCIPLINA:** \[Nome da Disciplina\]

**PROFESSOR:** \[Nome do Professor\]

**EQUIPE DE DESENVOLVIMENTO:**

* \[Nome do Aluno 1\]  
* \[Nome do Aluno 2\]  
* \[Nome do Aluno 3\]  
* \[Nome do Aluno 4\]

## 

## **1\. HISTÓRICO DE ALTERAÇÕES**

| Data | Versão | Descrição da Alteração | Autor |
| :---- | :---- | :---- | :---- |
| 28/10/2026 | 1.0 | Criação do exemplo didático e definição inicial do escopo. | \[equipe\] |
|  |  |  |  |

## 

## **2\. DEFINIÇÃO DO PROJETO**

### **2.1 Tema**

Organização do cadastro dos equipamentos do laboratório de informática.

### **2.2 Objetivo do Software**

Permitir que a equipe responsável cadastre, consulte, altere e remova equipamentos, localizando informações básicas e sua situação atual. O sistema substitui o controle disperso em planilhas para o escopo deste exercício.

## **3\. REQUISITOS DO SISTEMA**

### **3.1 Requisitos Funcionais (RF)**

*Descrevem as ações que o sistema deve ser capaz de executar.*

* **RF001 — Listar equipamentos:** o sistema deve exibir os equipamentos cadastrados, apresentando nome, número de patrimônio, categoria e situação. Quando não houver registros, deve informar que a lista está vazia.  
* **RF002 — Cadastrar equipamento:** o sistema deve permitir cadastrar um equipamento com nome, número de patrimônio, categoria e situação.  
* **RF003 — Consultar equipamento:** o sistema deve permitir visualizar os dados de um equipamento específico.  
* **RF004 — Editar equipamento:** o sistema deve permitir alterar os dados de um equipamento já cadastrado. Ao editar, o sistema não deve considerar o patrimônio do próprio equipamento como duplicado.  
* **RF005 — Excluir equipamento:** o sistema deve permitir excluir um equipamento, solicitando confirmação antes de concluir a ação.  
* **RF006 — Validar os dados:** o sistema deve impedir o cadastro ou a gravação de equipamentos com campos obrigatórios ausentes ou inválidos.  
* **RF007 — Impedir patrimônio duplicado:** o sistema deve garantir que cada equipamento tenha um número de patrimônio único e informar o problema quando o valor já estiver cadastrado.  
* **RF008 — Controlar a situação:** o sistema deve aceitar somente as situações disponível, em manutenção ou fora de uso. Ao cadastrar um equipamento, a situação inicial deve ser disponível, salvo se outra opção válida for informada.  
* **RNF001 — Compatibilidade:** a interface deve funcionar em navegadores atuais, tanto em computadores quanto em celulares.  
* **RNF002 — Usabilidade:** as mensagens de validação devem indicar com clareza qual campo precisa ser corrigido; a situação do equipamento não deve ser identificada apenas por uma cor.  
* **RNF003 — Segurança dos formulários:** o sistema deve proteger os formulários contra requisições CSRF e validar os dados no servidor, não dependendo somente da validação feita pelo navegador.  
* **RNF004 — Segurança na apresentação:** os valores informados pelos usuários devem ser exibidos com escape, seguindo o comportamento padrão do Blade.  
* **RNF005 — Integridade dos dados:** o banco de dados deve impedir patrimônios duplicados, inclusive por meio de uma restrição de unicidade.  
* **RNF006 — Manutenibilidade:** o código deve seguir as convenções e a versão do Laravel já adotadas no projeto, mantendo responsabilidades organizadas entre modelos, controllers, rotas e views.  
* **RNF007 — Instalação e execução:** o projeto deve conter um README com objetivo, pré-requisitos, configuração e instruções para instalar e executar o sistema.  
* **RNF008 — Testabilidade:** o projeto deve conter testes que verifiquem as operações principais do CRUD e regras como campos obrigatórios e patrimônio único.  
* **RNF009 — Proteção de informações:** arquivos de exemplo de configuração, como .env.example, não devem conter senhas, tokens ou dados reais.  
* **RF009 — Informar o resultado das ações:** o sistema deve apresentar mensagens de sucesso após operações concluídas e mensagens de erro que ajudem a corrigir dados inválidos.

### **3.3 Modelagem / telas**

* **1\. Listagem de equipamentos:** tabela ou cartões com nome, patrimônio, categoria e situação; ação para adicionar, consultar, editar ou excluir.  
* **2\. Formulário de cadastro:** campos e mensagens de validação.  
* **3\. Detalhe do equipamento:** dados cadastrados e ações disponíveis.  
* **4\. Formulário de edição:** dados atuais preenchidos e opção de salvar ou cancelar.

**5\. Confirmação de exclusão:** pergunta clara antes de remover o registro.

## **4\. REQUISITOS TÉCNICOS DO PROJETO**

*Definição da arquitetura e ferramentas utilizadas.*

* **Linguagem:** PHP e Blade/HTML, seguindo a configuração existente.  
* **Framework:** Laravel, usando a versão do projeto.  
* **Persistência:** banco de dados configurado no repositório; migrations para criar a tabela.  
* **Arquitetura:** Model Eloquent Equipment, controller de recurso, rotas web, views Blade e validação no servidor.  
* **Controle de versão:** Git; repositório remoto definido pela equipe.  
* **Testes:** testes de funcionalidade para as operações de CRUD e regras de validação.  
* **IA de apoio:** uso opcional para planejamento, explicação e sugestão de código; toda mudança deve ser revisada e testada pela equipe.  
* **Serviços de terceiros:** não necessários para a versão inicial.

## 

## **5\. IDEIAS FUTURAS (BACKLOG)**

*Funcionalidades planejadas para versões posteriores (V2, V3).*

* autenticação e permissões por perfil;  
* empréstimo e devolução de equipamentos;  
* histórico de alterações;  
* filtros por categoria e situação;  
* exportação de inventário.

[image1]: <data:image/png;base64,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>