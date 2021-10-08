## Campos específicos


| Nome do Campo | Descrição |
|--|--|
| Retro Steps | Use para fornecer informações suficientes para que outros membros da equipe possam entender totalmente o defeito do código. Inclua ações executadas para localizar ou reproduzir o bug e o comportamento correto que a tela deve ter. |
| System Info | Informações sobre a configuração do sistema, ambiente e a compilação em que ocorreu o bug.   |
| Acceptance Criteria | Forneça os critérios a serem atendidos antes que o bug possa ser fechado. Antes do início do trabalho, descreva os critérios de aceitação do cliente da maneira mais clara possível. Utiliza-se estes critérios como base para testes de aceitação e para avaliar se um item foi concluído satisfatoriamente. |
| Integrated in Build | Esse campo deve ser preenchido quando você resolver o bug pois ele especifica o nome da compilação que incorpora o código que corrige o bug.  |
| Priority | 1: o produto não deve ser fornecido sem a resolução bem-sucedida do item de trabalho. O bug deve ser resolvido assim que possível.<br/> 2: o produto não deve ser fornecido sem a resolução bem-sucedida do item de trabalho, mas não precisa ser resolvido imediatamente.<br/>3: a resolução do item de trabalho é opcional com base em recursos, tempo e risco.|
| Severity| classificação subjetiva do impacto de um bug no sistema. Valores permitidos e as diretrizes sugeridas:<br/><br/>**1-crítico:** deve corrigir. Um defeito que causa o encerramento de um ou mais componentes do sistema ou do sistema completo ou causa corrupção de dados extensiva. Além disso, não há métodos alternativos aceitáveis para obter os resultados necessários.<br/>**2-alto:** considere a correção. Um defeito que causa o encerramento de um ou mais componentes do sistema ou do sistema completo ou causa corrupção de dados extensiva. No entanto, existe um método alternativo aceitável para obter os resultados necessários.<br/>**3-médio:** (padrão) um defeito que faz com que o sistema produza resultados incorretos, incompletos ou inconsistentes.<br/>**4-baixo:** um defeito secundário ou superficial que tem soluções alternativas aceitáveis para obter os resultados necessários. |


## Rastreio de Bugs

Métodos e diferenças

### Rastreamento com Bug como Requisitos [no mesmo nível que a User - derivando-se da Epic]

- [ ] Priorizar bugs (classificação de pilha) junto com os requisitos
- [ ] Estimar o esforço de bugs para previsão
- [ ] Atualizar o status do bug no quadro Kanban
- [ ] Incluir Bugs nos gráficos do Velocity e em diagramas de Flow cumulativas
- [ ] Pode usar a ferramenta de previsão para dar suporte ao planejamento do Sprint
- [ ] Pode arrastar e soltar bugs no painel de planejamento para atribuir bugs a um Sprint
- [ ] Pode exibir bugs em planos de entrega


### Rastrear bugs como tarefas [criando work item dentro de uma user story]
- [ ] Estimar trabalho para bugs semelhantes a tarefas
- [ ] Atualizar o status do bug no projetos da Sprint
- [ ] Vincular bugs aos requisitos como itens filho
- [ ] Pode arrastar e soltar bugs no painel de planejamento para atribuir bugs a uma Sprint
- [ ] Os bugs são atribuídos à categoria de tarefa
- [ ] As histórias do usuário (Agile), são o tipo de item de trabalho pai  para bugs (User Story > Bug)
- [ ] Os bugs não estarão visíveis nos planos de entrega

## Outras Observações:
À medida que são identificados defeitos de código ou bugs, eles podem ser adicionados à pendência e rastreados de maneira semelhante aos requisitos de acompanhamento. Ou podem agendar bugs para serem corrigidos em um sprint junto com outras tarefas.
Quando você acompanha bugs como requisitos, eles aparecem nas pendências do produto e nos Boards. Quando você acompanha bugs como tarefas, os bugs aparecem nas Tabelas de Pendências do Sprint e nas Tabelas de Tarefas.

## Ciclos de vida e Status