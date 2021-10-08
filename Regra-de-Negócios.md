
## Modelo para escrita de Regra de Negócio

| | |  
|--|--|
| ID | RN001 |  
| NOME | Validação da identificação de usuário administrador
| MÓDULO | Gestão de Usuários| 
| CRIAÇÃO | 06/09/2021 |
| AUTOR |  @<Albert Oliveira Lopes> 
| VERSÃO |  1.0|
| DEPENDÊNCIA|  | 
| DESCRIÇÃO| O usuário administrador deve se identificar através de login com permissões AZTX. Que deverá ser validado no sistema Gestão de Perfis, através de funcionalidade correspondente no módulo de controle de usuário.| 
| ÚLTIMA ALTERAÇÃO e AUTOR | 06/09/2021 - @<Cledione Mirelli Barreira Santos>|


## Explicando cada campo

|Campo|Descrição|
|--- |--- |
|Id|Sufixo seguido de um identificador único. O sufixo geralmente utilizado é RN (Regra de Negócio) e o identificador único geralmente é composto de quatro dígitos (podendo ser mais, conforme a o tamanho do sistema que está sendo especificado).|
|Nome|Nome curto da RN, mas que possibilite entender bem o que RN faz apenas pelo nome.|
|Módulo|Módulo ao qual o RF pertence. Se for um sistema pequeno que não possua nenhum módulo, somente o próprio sistema, deve ser preenchido com N/A (não se aplica).|
|Data de criação|Data da criação da RN, ou a data em que ela foi especificada.|
|Autor|Profissional que especificou a RN pela primeira vez, quem a criou.|
|Versão|Número da versão do RN. Geralmente utiliza-se algo simples, como 1, 2 etc. A versão inicial sempre é a 1, e a cada alteração incrementa-se a versão (na criação versão 1, na primeira alteração versão 2 etc.).|
|Dependências|Quais RFs (Requisitos Funcionais) são dependentes da RN para serem realizados. Coloca-se apenas o identificador dos RFs.|
|Descrição|Descrição detalhada (a mais detalhada possível) da RN.|
|Data da última alteração e Autor|Data em que houve a última alteração no documento e profissional que alterou a especificação da RN pela última vez.|
