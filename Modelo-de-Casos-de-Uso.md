# **Casos de Uso**  

>O facto de utilizar um template de caso de uso não assegura clareza, esta dependerá sempre de quem elabora o caso de uso.

#### ITENS DE PREENCHIMENTO DE UM CASO DE USO

| NOME | DESCRIÇÃO |
|--|--|
| Número do Caso de Uso | [Numeração de controle do caso de uso.] UCNNN |
| Nome do Caso de Uso | O nome do caso de uso deve ser escrito em formato de verbo/substantivo e ser suficiente para o utilizador perceber a que se refere o caso de uso.|
| Ator(es) | Atores que participam do caso de uso.  |
| Descrição | Neste item é apresentado o propósito do caso de uso de forma detalhada.|
| Pré-condições | Condições que devem estar satisfeitas para que o caso de uso possa ser iniciado. |
| Pós-condições | Condições que devem ser satisfeitas após o término do caso de uso. Podem ou não ocorrer |
| Cenário principal | Descrição, passo a passo, de “o quê” o sistema deve fazer.Também deverão ser escritas as regras de negócio específicas para este caso de uso, quando houver.<br/>   1 - passo1 ...<br/>2 - passo2 ...(CA 002 – este passo pode, em determinada condição, remeter ao cenário alternativo número 002)  |
| Cenário alternativo |CA NNN – Fluxos Alternativos - Descrição de cada cenário alternativo possível para este caso de uso, detalhando os passos a serem seguidos.  |
| Exceções  |EXC NNN – Exceção - Descrição dos passos a serem seguidos para exceção identificada para o caso de uso.|
|Inclusão  | (includes) Apresenta os casos de uso incluídos neste - <<include>> |
| Extensões |(extend) Apresenta os casos de uso que o estendem - <<extends>>  |
| Regras de Negócio | Lista das Regras de negócio associadas a este Caso de Uso, se houver. |
| Autor e data|  Listagem dos autores e datas das várias versões revistas.|
```
```


## Exemplo Real
---

| Item| Descrição|
| ------:| -------|
| ID UC |  UC001 |
| Nome UC |  Autenticar usuario |
| Atores	 |   funcionários da empresa e externos |
| Descrição | Este caso de uso tem por objetivo autenticar usuários de acordo com seus perfis.|
| Pré-condições | O usuário deve ser adicionado ao sistema e ter nome e senha |
| Pós-condições | O usuário deve ser capaz de visualizar e interagir com o sistema |
| Cenário principal |  1 - O sistema apresenta a tela de autenticação. <br/>2 - O sistema solicita nome e senha do usuário.<br/> |
| Cenário alternativo |CA 001 – O sistema permite autenticação por conta microsoft. O usuário estando logado em sua conta poderá ser autenticado. |
| Exceções  |EXC 001 - O usuário pode esquecer a senha ou nome e pode solicitar lembrar senha na tela de autenticação.|
|Inclusão  | não se aplica  |
| Extensões |não se aplica |
| Regras de Negócio | O sistema deve permitir o login em dois cenários: <br>- através de um ID Microsoft  - quando usuário interno colaborador da empresa<br/>- através de nome usuário e senha - quando usuário externo atribuído a parceiros. |
| Autor e data|  @user 22/02/2022|

```
```

| Item| Descrição|
| ------:| -------|
| ID UC |  UC002 |
| Nome UC |  Consultar Usuários|
| Atores	 | pessoas cadastradas com perfil administrador |
| Descrição | Este caso de uso tem por objetivo apresentar usuários cadastrados e habilitar a inclusão, alteração ou exclusão de usuários. |
| Pré-condições | O usuário deve estar autenticado e ter perfil administrador |
| Pós-condições | O usuário deve visualizar as opções de interação com dados de usuários. |
| Cenário principal |  1. O sistema exibe lista de todos os usuários cadastrados<br/><br/>2. O sistema oferece ao usuário: <br>&nbsp;&nbsp;2.1. Selecionar um usuário, para alterar seu cadastro.<br/>&nbsp;&nbsp;2.2. Localizar um usuário por meio de pesquisa.<br/>&nbsp;&nbsp;2.3. Clicar na opção de “Adicionar usuário”.<br/><br/>3. Inclusão de usuário.<br/>&nbsp;&nbsp;3.1. <<Include Caso de Uso Manter usuário>><br/><br/>4. Seleção de usuário.<br/>&nbsp;&nbsp;4.1. Após selecionar um usuário, o sistema habilita as opções de “alterar usuário” e “excluir usuário”.<br/>&nbsp;&nbsp;4.2. Se o usuário selecionar uma dessas opções, o sistema aciona o cadastro do usuário. <<Include Caso de Uso Manter usuário>>|
| Cenário alternativo |não se aplica |
| Exceções  |EXC 001 - Exclusão de usuário não permitida. Não é possível excluir usuário administrador.|
|Inclusão  | Include Caso de Uso Manter usuário  |
|Extensões |não se aplica |
| Regras de Negócio | O usuário precisa ter perfil de administrador para executar essas funcionalidades|
| Autor e data|  @user 22/02/2022|
```
```
| Item| Descrição|
| ------:| -------|
| ID UC |  UC003 |
| Nome UC |  Manter usuário |
| Atores |   Usuário do sistema com perfil Administrador |
| Descrição | Este caso de uso tem por objetivo permitir a inclusão, alteração ou exclusão de dados ligados ao cadastro de usuários. |
| Pré-condições | O usuário deve estar autenticado e ter perfil administrador |
| Pós-condições | O usuário deve ser capaz de alterar, adicionar e excluir demais usuários |
| Cenário principal |1. Manutenção do Cadastro  <br/>&nbsp;&nbsp;1.1. Em caso de “Inclusão”, o sistema habilita a edição dos dados.<br/>&nbsp;&nbsp;1.2. Em caso de “Alteração”, o sistema exibe os dados cadastrados e os habilita para edição.<br/>&nbsp;&nbsp;1.3 No caso de "Visualização" o sistema exibe os dados cadastrados desabilitados para edição, porém dando opção de alterações em formato de botão ao final da lista de exibição.<br/>&nbsp;&nbsp; 1.4 No caso de exclusão o sistema solicita a confirmação.<br/>Se confirmado (EXC001)<br/><br/>2. O usuário informa, no caso de “Alteração” ou “Inclusão”.<br/>&nbsp;&nbsp;2.1. nome do usuário.<br/>&nbsp;&nbsp;2.2. sobrenome<br/>&nbsp;&nbsp;2.3. e-mail<br/>&nbsp;&nbsp;2.4. CPF<br/>&nbsp;&nbsp;2.5. matrícula<br/>&nbsp;&nbsp;2.6. telefone fixo<br/>&nbsp;&nbsp;2.7. celular<br/>&nbsp;&nbsp;2.8. endereço<br/>&nbsp;&nbsp;2.9. foto<br/>&nbsp;&nbsp;2.10. tipo usuário<br/>&nbsp;&nbsp;2.11. Se administrador<br/>&nbsp;&nbsp;2.12. Se ativo ou inativo<br/>&nbsp;&nbsp;2.3. Seleção de perfis que podem ser atribuídos ao usuário.<br/><br/>3. O usuário confirma a operação realizada.<br/><br/>4. O sistema atualiza os dados cadastrais do cliente<br/>&nbsp;&nbsp;4.1. No caso de inclusão, o sistema gera automaticamente um código de identificação. |
| Cenário alternativo |não se aplica |
| Exceções  |EXC002 - Exclusão não permitida.Não é possível excluir um cliente que esteja associado a um perfil ou sistema |
|Inclusão  | não se aplica|
|Extensões |não se aplica |
| Regras de Negócio | não se aplica|
| Autor e data|  @user 22/02/2022|
```
```


### Método Simplificado

MÓDULO PERFIL

**UC004 - Manter Perfil**
_Cenário Principal_
O sistema deve permitir incluir, alterar, visualizar e excluir Perfis de usuários.
1. Manutenção Perfil  <br/>&nbsp;&nbsp;1.1. Em caso de “Inclusão”, o sistema habilita a edição dos dados.<br/>&nbsp;&nbsp;1.2. Em caso de “Alteração”, o sistema exibe os dados cadastrados e os habilita para edição.<br/>&nbsp;&nbsp;1.3 No caso de "Visualização" o sistema exibe os dados cadastrados desabilitados para edição, porém dando opção de alterações em formato de botão ao final da lista de exibição.<br/>&nbsp;&nbsp; 1.4 No caso de exclusão o sistema solicita a confirmação.<br/>Se confirmado (EXC003)<br/><br/>2. O usuário informa, no caso de “Alteração” ou “Inclusão”.<br/>&nbsp;&nbsp;2.1. nome do perfil.<br/>&nbsp;&nbsp;2.2. situação do perfil(se ativo ou inativo)<br/>&nbsp;&nbsp;2.3. Recursos e Permissões (disponíveis/selecionados)<br/>&nbsp;&nbsp;3. O usuário confirma a operação realizada.<br/><br/>4. O sistema atualiza os dados do perfil<br/>&nbsp;&nbsp;4.1. No caso de inclusão, o sistema gera automaticamente um código de identificação.

_Cenário Alternativo_

_Regra de Negócio_
No caso de **Exclusão** do registro do perfil, o sistema deve exibir mensagem de confirmação para a ação e se confirmado (EXC003) a mensagem que o registro foi excluído com sucesso.
Quando a atividade é realizada com sucesso o sistema deverá emitir uma mensagem ao usuário do sistema.
Quando há falha na execução da atividade o sistema deverá tipificar a falha e apresentar um formato amigável de erro exibido em tela com instruções para o usuário.

_Exceções_ 
EXC003 - Exclusão de perfil não permitida - Não é possível excluir perfil administrador.
Autor: @user
Data: 22/02/2022

---

MÓDULO PERMISSÃO

**UC004 - Manter Permissão**
_Cenário Principal_
O sistema deve permitir incluir, alterar, visualizar e excluir Permissão associadas a perfis cadastrados no sistema.
1. Manutenção de Permissão <br/>&nbsp;&nbsp;1.1. Em caso de “Inclusão”, o sistema habilita a edição dos dados.<br/>&nbsp;&nbsp;1.2. Em caso de “Alteração”, o sistema exibe os dados cadastrados e os habilita para edição.<br/>&nbsp;&nbsp;1.3 No caso de "Visualização" o sistema exibe os dados cadastrados desabilitados para edição, porém dando opção de alterações em formato de botão ao final da lista de exibição.<br/>&nbsp;&nbsp; 1.4 No caso de exclusão o sistema solicita a confirmação.<br/>Se confirmado (EXC003)<br/><br/>2. O usuário informa, no caso de “Alteração” ou “Inclusão”.<br/>&nbsp;&nbsp;2.1. nome e tipo permissão.<br/>&nbsp;&nbsp;2.2. situação do perfil(se ativo ou inativo)<br/>&nbsp;&nbsp;3. O usuário confirma a operação realizada.<br/><br/>4. O sistema atualiza os dados do perfil<br/>&nbsp;&nbsp;4.1. No caso de inclusão, o sistema gera automaticamente um código de identificação.

_Cenário Alternativo_

_Regra de Negócio_
No caso de Exclusão do registro da permissão, o sistema deve exibir mensagem de confirmação para a ação e se confirmado (EXC004) a mensagem que o tipo de permissão foi excluído com sucesso.
Quando a atividade é realizada com sucesso o sistema deverá emitir uma mensagem ao usuário do sistema.
Quando há falha na execução da atividade o sistema deverá tipificar a falha e apresentar um formato amigável de erro exibido em tela com instruções para o usuário.
_Exceções_ 
EXC004 - Exclusão de permissão não permitida - Não é possível excluir permissões associadas a perfis.
Autor: @user
Data: 22/02/2022
<br>