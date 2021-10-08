>**Devido a necessidade de uma definição de Metodologia de Testes, bem como um Plano de testes que seja padrão para as aplicações web, foram criados os modelos de Plano de Testes, Suíte e Casos de Testes, e respectivas instruções de uso, dentro da wiki do Projeto Engenharia e Qualidade.**


## Cenário Atual

Atualmente é utilizado os testes dinâmicos e unitários. A Recomendação é que sejam realizados testes complementares: Dinâmicos e Estáticos pela equipe de Desenvolvimento e Testes Dinâmicos por parte dos Analistas de Negócio/Teste.

Assim o fluxo para o Ciclo de testes para o projeto seria:

[![](https://mermaid.ink/img/eyJjb2RlIjoiXG5ncmFwaCBUQjtcbnN1YmdyYXBoIElOQk9VTkRbIF1cblBMQU5FSkFNRU5UTyAtLT4gUExBTk8rREUrVEVTVEVcblBMQU5PK0RFK1RFU1RFW1BMQU5PK0RFK1RFU1RFXSAtLWNvbnTDqW0tLT5TVcONVEUrREUrVEVTVEU7XG5TVcONVEUrREUrVEVTVEUgLS1jb250w6ltLS0-IENBU09TK0RFK1RFU1RFO1xuUExBTkVKQU1FTlRPIC0tcmXDum5lLS0-IFJFUVVJU0lUT1NcblJFUVVJU0lUT1MgLS1iYXNlIGRlIGNyaWHDp8OjbyAtLT4gQ0FTT1MrREUrVEVTVEU7XG5lbmRcbiIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In0sInVwZGF0ZUVkaXRvciI6ZmFsc2UsImF1dG9TeW5jIjp0cnVlLCJ1cGRhdGVEaWFncmFtIjpmYWxzZX0)](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoiXG5ncmFwaCBUQjtcbnN1YmdyYXBoIElOQk9VTkRbIF1cblBMQU5FSkFNRU5UTyAtLT4gUExBTk8rREUrVEVTVEVcblBMQU5PK0RFK1RFU1RFW1BMQU5PK0RFK1RFU1RFXSAtLWNvbnTDqW0tLT5TVcONVEUrREUrVEVTVEU7XG5TVcONVEUrREUrVEVTVEUgLS1jb250w6ltLS0-IENBU09TK0RFK1RFU1RFO1xuUExBTkVKQU1FTlRPIC0tcmXDum5lLS0-IFJFUVVJU0lUT1NcblJFUVVJU0lUT1MgLS1iYXNlIGRlIGNyaWHDp8OjbyAtLT4gQ0FTT1MrREUrVEVTVEU7XG5lbmRcbiIsIm1lcm1haWQiOiJ7XG4gIFwidGhlbWVcIjogXCJkZWZhdWx0XCJcbn0iLCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9)

Para facilitar a execução dos testes estáticos, estes podem ser automatizados pela ferramenta -- nome ferramenta.

Verificar na wiki o manual de uso da Ferramenta.

-----
## Entendendo o funcionamento de um Plano de Testes
 > O Plano de testes contém o planejamento e estrutura necessária para uma boa execução de testes de sistema. Subdivide-se em Suíte de Testes > Casos de testes.

### Descrição de campos utilizados no Plano de Testes:

- **Dados obrigatórios**  


|TIPO|DESCRIÇÃO  |
|---|---|
| Nome do Projeto   | Identificação do projeto. |
| Código da Validação | ID do Plano de Testes |
| Cronograma | Estabelece data de início e data fim das atividades de teste. Essas datas devem estar de acordo com o planejamento da Sprint. |
| Responsável pela execução do Plano de Testes | Pessoa que planeja e executa |
| Tipo do Teste  | **Funcional** - [testa a funcionalidade da tela]; <br/> **Integração** - [testa integração com diversos serviços e módulos]; <br/>  **Regressão** - [teste de toda a aplicação]; <br/> **Unitários** - [Feito pela equipe de desenvolvimento testa pequenos trechos de código ou rotinas]; <br/>  **Aceitação** - [testa conformidade com requisitos]; <br/>  **Operaçional** - [testa o sistema com o usuário final] |
| Ferramenta | Preencher com o tipo de ferramenta usada para executar testes, se manual, ferramantas de texto [excel], se automatizados listar plugin, software utilizado. |
| Ambiente do teste | Inserir nome do ambiente onde teste é realizado. |
| Versão do Sistema | Inserir a versão gerada do sistema ou pacote de serviços. |
| Objetivo do Teste | Descrição motivo pelo qual o teste está sendo executado.  |
| Recurso | Definir alocação de recursos (pessoal [analista(s) responsável(eis) pelo teste), ferramentas (plugin, software, framework que estou utilizando para realizar os testes), pré-condições(tudo que preciso para iniciar a testar o sistema, geralmente itens impeditivos como acesso, carga de dados, liberação de serviços) |


<br>

**Suíte de Testes**  são conjuntos de funcionalidades (que são os casos de testes) dentro de um plano de teste que permite a subdivisão das etapas dos testes da aplicação.

Esses conjuntos podem ser divididos através do grupo de funções ou módulos da aplicação. 

_Exemplificando:_ 

> Um sistema que tem um grupo de funcionalidade Cadastro - onde se tem várias funcionalidades como : criação, edição, exclusão e consultas. Logo, poderá ser criada uma suíte de testes "Cadastro" e dentro dela cada funcionalidade (criação, edição, exclusão e consultas) será um caso de teste.

Subdivisão Exemplo:
![image.png](https://dev.azure.com/tpclogistica/11916608-052d-4eea-b8c2-f4dfc490bd0f/_apis/git/repositories/ab0fb985-79a6-4e2c-98b5-e3ff0cbd5c6e/Items?path=/.attachments/image-90b1713f-cb3a-4ebd-84be-caf5dc96a2e6.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)


>**PAINEL** SUÍTE DE TESTES = FUNCIONALIDADES QUE SERÃO TESTADAS
Descrever funcionalidades que deverão ser testadas ou casos de uso (número e descrição).
Funcionalidade – pode ser o nome da tela
    
<br/>

**Casos de Testes** contém a descrição dos testes aplicados à funcionalidade da tela. Neles você irá inserir os **Steps** que são os passos para que tal funcionalidade ou tela possam ser testadas. O passo a passo deverá conter **todas** as ações executadas na tela.

Exemplo:
![image.png](https://dev.azure.com/tpclogistica/11916608-052d-4eea-b8c2-f4dfc490bd0f/_apis/git/repositories/ab0fb985-79a6-4e2c-98b5-e3ff0cbd5c6e/Items?path=/.attachments/image-4a39f564-dd04-4dd2-a6b5-f28f12c53a69.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)

<br/>

>**PAINEL DE DESCRIÇÃO DOS CASOS DE TESTES** - CAMPO OBSERVAÇÃO:
Descrever parâmetros usados nos testes, observações sobre o caso testado. As observações de correção devem ser inseridas na atividade como BUG.

<br/>

### O modelo abaixo se destina à definição de um modelo padrão com itens mínimos e obrigatórios para um plano de testes.

**Arquivo em Excel para testes manuais fora do DevOps** --> [PlanodeTeste (1).xlsx](https://dev.azure.com/tpclogistica/11916608-052d-4eea-b8c2-f4dfc490bd0f/_apis/git/repositories/ab0fb985-79a6-4e2c-98b5-e3ff0cbd5c6e/Items?path=/.attachments/PlanodeTeste%20(1)-310bcffa-6602-4ba0-ae98-5444f3b52aa6.xlsx&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
---

## Criando um Plano de Testes

### Introdução
---


-   **Planos de Teste**  agrupam suítes de teste da aplicação. Contém as informações abaixo e seus devidos parâmetros

- [ ] Nome do Projeto [_obrigatório_]
- [ ] Versão do Sistema  [_obrigatório_]
- [ ] Objetivo do Teste [_obrigatório_]
- [ ] Tipo do Teste [_obrigatório_]
- [ ] Recurso [_configurado automaticamente via TestPlans_]
- [ ] ID da Validação [_configurado automaticamente via TestPlans_]
- [ ] ID da Demanda [_a qual o teste foi solicitado_]
- [ ] Ambiente do teste [_desenvolvimento ou homologação_]
- [ ] Cronograma [_configurado automaticamente via TimeTracker_]

- **Suíte de Testes**  são grupos de testes em cenários separados ou agrupamento de funcionalidade dentro de um único plano de teste que permite um gerenciamento mais fácil e monitoramento desses conjuntos de casos de teste.
    
-   **Casos de Testes**  Descrição dos testes aplicados à funcionalidade da tela. Neles você irá inserir os **Steps** que são os passos para que tal funcionalidade ou tela tenham sido testadas. O passo a passo deverá conter todas as ações executadas na tela.

---

### Criando um novo Plano de Testes

**Passo 01**

No DevOPS - Clique no projeto em que deseja criar o Plano de Testes, em seguida clique no menu TestPlans - TestPlans e na opção + New Test Plan.

![image.png](1)

![image.png](2)

Em + New Test Plan, preencha a Area Path (time de projeto) e a Iteration (Sprint) como referência para execução dos testes.
<br> 

> Para cada ciclo de desenvolvimento e liberação do seu produto, você cria um Plano de teste. <br>
_<span style="color:red">Para casos em que os testes sejam no mesmo projeto, com mesma característica de algum outro Plano de Testes criado anteriormente, com os mesmos dados e contendo as mesmas suítes e caso de testes, você terá a opção de copiar este plano de testes já existente desde que sejam mantidos os parâmetros e configurações, pois **qualquer alteração que você faça irá interferir nos testes anteriores**._ <br>
_<span style="color:red">Para utilizar as **mesmas suítes de testes e casos de testes**, porém com **parâmetros diferentes e alterações diversas** deverá fazer **cópia ou clonar** a suíte de testes. Assim os testes anteriores, ao qual você estará fazendo a cópia, não serão alterados._ 

<br><br>
**Passo 02**

Depois de criar um novo Plano de Teste, _desde que não seja cópia de um outro_, clique com o botão direito para editá-lo. Você irá preencher os campos das configurações de teste, testadores e demais informações solicitadas no formulário.

<span style="color:brown">!Lembre-se de preencher todos os campos pois tais informações proporcionarão um melhor acompanhamento do teste.

![image.png](3)
![image.png](/4)

## Criando uma Suíte de Testes
### Agora que você criou o plano de testes, vamos criar a suíte. 
---

Como foi explicado no tutorial anterior, a suíte de testes corresponde a conjuntos de cenários de testes, ou agrupamento de funcionalidade dentro de um único plano de teste que permite um gerenciamento mais fácil e monitoramento desses conjuntos de casos de teste.

Esses conjuntos podem ser divididos através do grupo de funções ou módulos da aplicação.

**Exemplificando:**

Um sistema que tem um grupo de funcionalidade Cadastro - onde se tem várias funcionalidades, criação, edição, exclusão, consultas poderá ter uma suíte de testes dedicada a esse grupo e dentro dele, cada funcionalidade será um caso de teste.


---

### Vamos ao Tutorial
<br>

**Passo 01**

- No DevOPS - Clique no projeto em seguida no Plano de Testes que deseja inserir a **Suíte de Testes**
- Em Seguida o sistema mostrará a tela a seguir. 

![image.png](/.attachments/image-8935058f-0960-494c-bda1-0de926ec98ec.png)

Temos as opções:
- Static suite => Testes estáticos [whitebox]
- Requirements-Based suite => Este item considera a realização de testes manuais em um backlog, podendo ser requirements, user story ou work items. Cada caso de teste criado é associado ao work item automaticamente, o que permite rastrear o status dos testes de todas as tarefas do seu backlog.
- Query based suite => teste com base em uma consulta que executa uma instrução

No nosso exemplo, escolhemos a Static Suíte, para testes estaticos de funcionalidade.
<br>

**Passo 02**
> Crie uma suíte de testes para cada grupo de funcionalidades.

![image.png](/.attachments/image-cc76a87b-f28f-4504-b848-6325754b39bb.png)

![image.png](/.attachments/image-c96de6fd-466d-418b-8b05-0f08d718ba75.png)

**Passo 03**
Preencha com as informações que achar relevantes e salve. Agora você poderá criar os Casos de Testes para sua Suíte de Testes.

![image.png](/.attachments/image-7f68c224-f574-45e4-9d91-838d664021e1.png)

![image.png](/.attachments/image-0c604829-d7bc-4133-be20-7fa948f113ee.png)

### **Atenção**
No caso de Testes que se repetem, tendo os mesmos parâmetros, mesmas configurações, você pode importar a suíte de testes de um plano de testes existente. Mas lembrando, <span style="color:red">qualquer alteração que você faça nos parâmetros irá interferir nos testes anteriores.

Para isso, basta clicar nos três pontinhos ao lado do nome do seu Plano de testes e escolher a última opção "import test suites". Preencha os campos do formulário de importação e o conjunto de testes estará disponível.

![image.png](/.attachments/image-4bcf85aa-bafa-4b00-9341-44b71b3c4c68.png)

![image.png](/.attachments/image-aa7196e5-7af5-4273-8513-eb97ffe02b5f.png)

<span style="color:red">Lembrando que uma vez importada, essa Suíte de Testes não deverá ser alterada, pois **qualquer alteração que você faça irá interferir na Suíte e Casos de Testes anteriores**.


## Criando Casos de Teste
>Esta tela permite configurar passos, ações e resultados esperados durante os testes. Inserir anexos, parâmetros e automações associadas.

Ao executar o caso de teste, você terá os recursos de capturar tela, ações do usuário (log) e gravar a navegação. 

Também pode inserir comentários e anexos nesta validação. Após encerrar o teste, faça a atualização do status (pass, fail, pause, block ou not applicable)  para manter a visibilidade dos testes no backlog. Em caso de falha, você consegue criar um Bug imediatamente.

Visualize graficamente (em Charts) os resultados da execução dos testes ou o backlog dos casos de teste criados.

---

**Passo 01**

- No DevOPS - Clique no projeto em seguida no **Plano de Testes > Suíte de Testes > e no final da página clique no botão **Add Test Case**.

![image.png](/.attachments/image-ba63bfd9-5a0f-4f18-8496-029a4372bff8.png)

Caso você já tenha Test Cases inseridos clique na Suíte de testes e em seguida, à direita da página clique em **New Test Case**.

![image.png](/.attachments/image-d2f98abd-5657-4be7-a94e-41b4af6bc6ce.png)


**Passo 02**
Criado o Caso de teste, cadastre todos os passos para executar a funcionalidade ou serviço no painel STEPS. Descreva o passo a passo para o teste, especificando todos os detalhes, como por exemplo: 
-  acessar uma url (caminho) menu (descrição).
- inserir usuário e senha
- preencher um campo 

![image.png](/.attachments/image-7f68c224-f574-45e4-9d91-838d664021e1.png)

Para inserir parâmetros para os testes, adicione e símbolo '@' antes do tipo de parâmetro para criar uma tabela de parâmetros. 

![image.png](/.attachments/image-63224dc4-d580-40b1-891b-05045b2e37b2.png)

Note que automaticamente é criada uma tabela de parâmetros que você deverá preencher com os dados utilizados no seu teste.

**Passo 03**

Caso queira fazer cópia de testes, para que esses possam ser modificados, clique na caixa de seleção em Title para selecionar todos, ou selecione o teste que queira copiar e em seguida "copiar testes".

![image.png](/.attachments/image-761fbc39-885e-48f3-b337-96d7c6ef283f.png).


## Executando Testes
Criados os Casos de Testes, chegou o momento de executá-los:

---

**Passo 01**
Na Suíte de testes, no painel onde são exibidos os Casos de Testes [Steps] clique na **aba Execute**. Em seguida clique no Caso de Teste com o botão direito ou nos três pontinhos ao lado do nome do Caso de Teste para abrir o menu de contexto e escolha a opção "Run" - Web Application ou Desktop Application, a terceira opção abordaremos em um outro momento.

![image.png](/.attachments/image-0c604829-d7bc-4133-be20-7fa948f113ee.png)

Para apenas acessar os testes já executados, clique duas vezes sobre o título do Caso de Testes.


**Passo 02**
Uma nova janela do navegador será aberta, verifique o seu bloqueador de popup. 
Nessa nova janela você irá fazer as verificações de acordo o andamento dos testes, assinalando com um Check verde cada passo que for finalizado com sucesso.

![image.png](/.attachments/image-831d35e6-8aa6-4383-82d2-04664d562324.png)


Do contrário você deverá inserir comentários, anexos, captura de tela que descrevam o erro apresentado. Assinale um X em vermelho na janela e no menu de contexto  escolha a opção "Fail".

![image.png](/.attachments/image-8a94ee20-dfdc-4da1-b735-ee96a76f36ef.png)
![image.png](/.attachments/image-5a54386a-b48f-49e4-b18c-35289906f78b.png)

Se a falha apresentada impedir o andamento do teste, você deverá clicar no sinalizador ao lado do nome do Caso de Teste e escolher a opção Blocked. E também criar uma tarefa do tipo correção de BUG utilizando os dados apresentados.

![image.png](/.attachments/image-5af9c1c0-7b95-4f93-b962-357a48f27ae3.png)

![image.png](/.attachments/image-d40f63e0-2773-491f-aece-a832b4823fce.png)

![image.png](/.attachments/image-0490a6b1-88e2-4356-9471-7c726b7f0dde.png)

![image.png](/.attachments/image-dec311c1-9898-4fc6-b6ef-74be24567bc9.png)









