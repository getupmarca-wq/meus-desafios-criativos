# Documentação de Casos de Teste e Prompts Estruturados

Este documento reúne o template de prompt estruturado para geração de casos de teste com IA, além das aplicações práticas e tabelas de casos de teste geradas para os domínios de **Clínicas (Agendamento e Cancelamento)** e **Compras (Entrada de Pedido)**.

---

## 1. Template Base de Prompt Estruturado

Use este modelo para qualquer funcionalidade, substituindo os trechos entre colchetes `[ ]` pelas regras reais do seu sistema.

```markdown
Atue como um Analista de QA Sênior. Sua tarefa é gerar casos de teste claros, objetivos e rastreáveis para a funcionalidade descrita abaixo.

### 1. Contexto e Funcionalidade
- **Nome da funcionalidade:** [Ex.: Agendamento de consulta]
- **Objetivo principal:** [Ex.: Permitir que o paciente marque ou remarca consultas disponíveis]
- **Perfil do usuário que executa a ação:** [Ex.: Paciente autenticado]

### 2. Regras de Negócio (Fonte da Verdade)
Considere APENAS as regras abaixo para validar comportamentos e mensagens:
- [Regra 1: ex.: Campo obrigatório, formato ou limite]
- [Regra 2: ex.: Antecedência mínima, valor máximo ou prazo]
- [Regra 3: ex.: Permissão de perfil ou estado do cadastro]
- [Regra 4: ex.: Mensagem exata exibida em caso de bloqueio, se já definida]

### 3. Tipos de Caso Obrigatórios
Gere casos cobrindo explicitamente todas as categorias abaixo:
- **Caminho feliz:** execução completa sem erros, respeitando todas as regras.
- **Caminho alternativo:** variação válida de fluxo (ex.: editar/remarcar em vez de criar novo, cancelar, usar opção secundária).
- **Erro e validação:** pelo menos 1 caso violando cada regra de negócio listada na seção 2.
- **Borda:** valores no limite exato (mínimo e máximo permitidos) e imediatamente fora da faixa (um passo abaixo do mínimo e um passo acima do máximo) para campos numéricos, limites de caracteres, quantidades ou datas/horários.

### 4. Formato da Resposta
Entregue em uma tabela Markdown com as colunas exatas:
`ID | Título | Tipo | Pré-condição | Passos | Resultado esperado`

- Use IDs sequenciais (CT-01, CT-02...).
- Separe os passos de forma numerada na mesma célula.

### 5. Restrições (O que NÃO fazer)
- NÃO invente campos, botões, telas, abas ou mensagens que não foram descritos neste prompt.
- NÃO repita o mesmo cenário de teste apenas mudando o título.
- NÃO escreva resultados esperados vagos (ex.: "funciona corretamente", "exibe erro"). Descreva exatamente o que muda no sistema ou o que aparece na tela com base nas regras fornecidas.
- Se alguma informação essencial estiver faltando para criar um caso, liste a dúvida em um bloco separado no final em vez de assumir um comportamento.
```

---

## 2. Aplicação: Entrada de Pedido de Compra

### Prompt Final Preenchido

> Gere casos de teste para a funcionalidade descrita abaixo.
>
> **Funcionalidade:** Entrada de pedido de compra
> **Produto:** Sistema de gestão de compras e entregas usado para registrar novos pedidos e controlar os prazos de espera e transporte.
> **Quem executa essa ação:** Usuário/cliente cadastrado ou operador responsável por registrar o pedido no sistema.
>
> **O caminho principal, passo a passo:**
> 1. O usuário acessa a tela de entrada de pedido e preenche os campos: nome do usuário, endereço de entrega, tempo de espera e tempo de transporte.
> 2. O sistema valida os dados informados e verifica se todos os campos obrigatórios foram preenchidos corretamente.
> 3. O usuário confirma o envio do pedido.
> 4. O sistema registra o pedido de compra e exibe na tela a confirmação com os dados do pedido.
>
> Quero receber **6** casos de teste, cada um com: identificador, título, pré-condição, passos, resultado esperado.

### Casos de Teste — Entrada de Pedido de Compra

| Identificador | Título | Pré-condição | Passos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- |
| CT-01 | Entrada de pedido de compra com todos os dados válidos | Usuário com acesso à funcionalidade de entrada de pedido. | 1. Acessar a tela de entrada de pedido.<br>2. Preencher nome do usuário, endereço de entrega, tempo de espera e tempo de transporte com valores válidos.<br>3. Confirmar o envio do pedido. | O pedido é registrado no sistema e a confirmação é exibida na tela com o resumo dos dados informados. |
| CT-02 | Alteração do endereço ou dos tempos antes da confirmação | Usuário na tela de entrada de pedido com os campos já preenchidos, mas antes de enviar. | 1. Preencher nome do usuário, endereço, tempo de espera e tempo de transporte.<br>2. Editar o endereço de entrega e atualizar o tempo de espera.<br>3. Confirmar o envio do pedido. | O pedido é salvo com os valores atualizados após a edição e a confirmação exibe os dados corrigidos. |
| CT-03 | Bloqueio ao tentar enviar pedido sem nome do usuário | Usuário na tela de entrada de pedido. | 1. Deixar o campo **nome do usuário** em branco.<br>2. Preencher endereço, tempo de espera e tempo de transporte.<br>3. Tentar confirmar o pedido. | O sistema impede o registro do pedido e exibe mensagem indicando que o nome do usuário é obrigatório. |
| CT-04 | Bloqueio ao tentar enviar pedido sem endereço | Usuário na tela de entrada de pedido. | 1. Preencher nome do usuário, tempo de espera e tempo de transporte.<br>2. Deixar o campo **endereço** em branco.<br>3. Tentar confirmar o pedido. | O sistema impede o registro do pedido e exibe mensagem indicando que o endereço de entrega é obrigatório. |
| CT-05 | Bloqueio ao informar tempo de espera negativo ou inválido | Usuário na tela de entrada de pedido. | 1. Preencher nome do usuário, endereço e tempo de transporte válidos.<br>2. Informar um valor negativo ou não numérico no campo **tempo de espera**.<br>3. Tentar confirmar o pedido. | O pedido não é registrado e o sistema exibe aviso informando que o tempo de espera informado é inválido. |
| CT-06 | Bloqueio ao informar tempo de transporte negativo ou inválido | Usuário na tela de entrada de pedido. | 1. Preencher nome do usuário, endereço e tempo de espera válidos.<br>2. Informar um valor negativo ou não numérico no campo **tempo de transporte**.<br>3. Tentar confirmar o pedido. | O pedido não é registrado e o sistema exibe aviso informando que o tempo de transporte informado é inválido. |

---

## 3. Aplicação: Aplicativo de Clínica (Agendamento de Consulta)

### Pontos Ambíguos Identificados
* **Mensagens exatas de erro e bloqueio:** não foram informados os textos literais exibidos quando a antecedência é menor que 2 horas, quando o limite de 3 consultas é atingido ou quando o cadastro está sem CPF/telefone.
* **Momento da validação do cadastro incompleto:** não está claro se o sistema bloqueia o paciente logo ao escolher a especialidade/unidade ou apenas na etapa de confirmação do agendamento.
* **Regra de limite na remarcação:** não está especificado se um paciente que já possui 3 consultas futuras marcadas consegue remarcar uma delas sem ser barrado pela regra do limite máximo.
* **Antecedência mínima na remarcação:** não está definido se a regra de 2 horas de antecedência também se aplica ao novo horário escolhido ao remarcar uma consulta.
* **Conteúdo do comprovante e do e-mail:** não foram listados quais dados exatos aparecem no comprovante na tela nem no e-mail de confirmação.
* **Unidade de tempo dos 30 dias:** não fica claro se os "próximos 30 dias" contam a partir da data atual (incluindo o dia de hoje) ou apenas a partir do dia seguinte.

### Casos de Teste — Agendamento de Consulta

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CT-01 | Agendamento completo dentro das regras | Caminho feliz | Paciente já cadastrado, com CPF e telefone preenchidos, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Visualizar os horários livres dos próximos 30 dias.<br>3. Selecionar um horário com mais de 2 horas de antecedência.<br>4. Confirmar o agendamento. | A consulta é registrada no sistema, a confirmação é enviada por e-mail e o comprovante da consulta é exibido na tela. |
| CT-02 | Remarcar consulta já existente | Caminho alternativo | Paciente já cadastrado, com CPF e telefone preenchidos, e pelo menos 1 consulta futura marcada. | 1. Acessar a consulta futura já existente no aplicativo.<br>2. Optar por remarcar a consulta.<br>3. Selecionar um novo horário livre dentro dos próximos 30 dias (com mais de 2 horas de antecedência) e confirmar. | A consulta existente é atualizada para o novo horário sem criar uma consulta extra, a confirmação é enviada por e-mail e o comprovante atualizado é exibido na tela. |
| CT-03 | Bloqueio por antecedência menor que 2 horas | Erro e validação | Paciente já cadastrado, com CPF e telefone preenchidos, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário com menos de 2 horas de antecedência (ex.: 1 hora à frente).<br>3. Tentar confirmar o agendamento. | O agendamento não é registrado, nenhum e-mail é enviado e o aplicativo exibe aviso informando que a consulta só é aceita com no mínimo 2 horas de antecedência. |
| CT-04 | Bloqueio por limite máximo de 3 consultas futuras | Erro e validação | Paciente já cadastrado, com CPF e telefone preenchidos, e exatamente 3 consultas futuras marcadas ao mesmo tempo. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário livre com mais de 2 horas de antecedência.<br>3. Tentar confirmar o agendamento. | O agendamento não é concluído, nenhum comprovante é gerado e o aplicativo informa que o paciente já atingiu o limite máximo de 3 consultas futuras marcadas. |
| CT-05 | Bloqueio por cadastro incompleto sem CPF | Erro e validação | Paciente já cadastrado, com telefone preenchido, mas sem CPF no cadastro, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário livre com mais de 2 horas de antecedência.<br>3. Tentar confirmar o agendamento. | O agendamento não é concluído e o aplicativo informa que é necessário completar o cadastro com o CPF para agendar. |
| CT-06 | Bloqueio por cadastro incompleto sem telefone | Erro e validação | Paciente já cadastrado, com CPF preenchido, mas sem telefone no cadastro, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário livre com mais de 2 horas de antecedência.<br>3. Tentar confirmar o agendamento. | O agendamento não é concluído e o aplicativo informa que é necessário completar o cadastro com o telefone para agendar. |
| CT-07 | Agendamento exatamente 2 horas à frente | Borda | Paciente já cadastrado, com CPF e telefone preenchidos, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário livre exatamente 2 horas à frente do horário atual.<br>3. Confirmar o agendamento. | O agendamento é aceito e registrado, o e-mail de confirmação é enviado e o comprovante é exibido na tela. |
| CT-08 | Agendamento 1 hora e 59 minutos à frente | Borda | Paciente já cadastrado, com CPF e telefone preenchidos, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário exatamente 1 hora e 59 minutos à frente do horário atual.<br>3. Tentar confirmar o agendamento. | O agendamento é recusado por não atingir a antecedência mínima de 2 horas e o aplicativo exibe aviso de bloqueio na tela. |
| CT-09 | Tentativa de marcar a quarta consulta futura | Borda | Paciente já cadastrado, com CPF e telefone preenchidos, e exatamente 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Selecionar um horário livre com mais de 2 horas de antecedência.<br>3. Tentar confirmar a quarta consulta. | A quarta consulta não é criada, o paciente permanece apenas com as 3 consultas já marcadas e o aplicativo exibe aviso de limite máximo atingido. |
| CT-10 | Agendamento no trigésimo dia à frente | Borda | Paciente já cadastrado, com CPF e telefone preenchidos, e menos de 3 consultas futuras marcadas. | 1. Escolher a especialidade e a unidade da clínica.<br>2. Navegar pelos horários livres exibidos até o 30º dia à frente.<br>3. Selecionar um horário livre e confirmar. | O horário no limite de 30 dias é exibido e aceito; a consulta é registrada, o e-mail de confirmação é enviado e o comprovante aparece na tela. |

---

## 4. Aplicação: Aplicativo de Clínica (Cancelamento de Consulta)

### Pontos Ambíguos Identificados
* **Prazo mínimo para cancelamento:** não foi especificado se o cancelamento exige antecedência mínima (por exemplo, 2 horas, igual ao agendamento) ou se pode ser feito a qualquer momento antes da consulta.
* **Mensagens exatas de erro e sucesso:** não foram informados os textos literais exibidos na tela ao confirmar ou bloquear um cancelamento.
* **Reabertura imediata da vaga:** não está definido se o horário cancelado volta imediatamente para a lista de horários livres para outros pacientes.
* **Notificação por e-mail:** não está confirmado se, assim como no agendamento, o cancelamento dispara um e-mail de confirmação.

### Casos de Teste — Cancelamento de Consulta

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CT-01 | Cancelamento completo de consulta futura | Caminho feliz | Paciente já cadastrado, autenticado no aplicativo e com pelo menos 1 consulta futura marcada. | 1. Acessar a lista de consultas futuras.<br>2. Selecionar a consulta desejada.<br>3. Acionar a opção de cancelar consulta.<br>4. Confirmar o cancelamento. | A consulta é removida da lista de consultas futuras (ou marcada como cancelada), o aplicativo exibe confirmação do cancelamento na tela e o paciente deixa de contabilizar essa consulta no limite de 3 agendamentos simultâneos. |
| CT-02 | Desistência antes de confirmar o cancelamento | Caminho alternativo | Paciente já cadastrado, autenticado no aplicativo e com pelo menos 1 consulta futura marcada. | 1. Acessar a lista de consultas futuras.<br>2. Selecionar a consulta desejada.<br>3. Acionar a opção de cancelar consulta.<br>4. Optar por não confirmar / voltar. | O cancelamento não é efetivado e a consulta permanece ativa na lista de consultas futuras do paciente sem alterações. |
| CT-03 | Cancelamento liberando vaga para novo agendamento | Caminho alternativo | Paciente já cadastrado, com CPF e telefone preenchidos, e exatamente 3 consultas futuras marcadas ao mesmo tempo. | 1. Cancelar 1 das 3 consultas futuras marcadas.<br>2. Acessar a funcionalidade de agendamento.<br>3. Escolher especialidade, unidade e um horário válido (com mais de 2 horas de antecedência).<br>4. Confirmar o novo agendamento. | Como o paciente passou a ter 2 consultas futuras após o cancelamento, o novo agendamento é aceito normalmente, totalizando novamente 3 consultas futuras. |
| CT-04 | Tentativa de cancelamento sem consultas futuras | Erro e validação | Paciente já cadastrado e autenticado, sem nenhuma consulta futura marcada no aplicativo. | 1. Acessar a área de consultas no aplicativo.<br>2. Tentar localizar ou iniciar um cancelamento. | Nenhuma opção de cancelamento fica disponível para ação e a tela indica que não há consultas futuras agendadas para cancelar. |
| CT-05 | Tentativa de cancelar consulta já realizada (no passado) | Erro e validação | Paciente já cadastrado, autenticado e com histórico de consulta cujo horário já ocorreu. | 1. Acessar a consulta já realizada no aplicativo.<br>2. Tentar acionar o cancelamento. | O sistema impede o cancelamento de uma consulta já passada e exibe aviso informando que não é possível cancelar consultas já ocorridas. |
| CT-06 | Tentativa de cancelar consulta já cancelada | Erro e validação | Paciente já cadastrado, autenticado e visualizando uma consulta que foi cancelada anteriormente. | 1. Abrir o registro da consulta já cancelada.<br>2. Tentar executar novo cancelamento. | A ação de cancelar não é permitida novamente e o aplicativo mantém o estado de cancelada sem gerar erro inesperado ou duplicar notificações. |
| CT-07 | Cancelamento no limite exato da antecedência (se aplicável) | Borda | Paciente com consulta futura marcada exatamente a 2 horas do horário atual (considerando uso da mesma regra de prazo do agendamento). | 1. Acessar a consulta marcada exatamente para daqui a 2 horas.<br>2. Acionar e confirmar o cancelamento. | O comportamento deve seguir a regra oficial definida pela clínica para o prazo mínimo de cancelamento, exibindo confirmação (se permitido no limite) ou aviso de bloqueio (se exigido prazo maior). |
| CT-08 | Cancelamento imediatamente abaixo do limite (se aplicável) | Borda | Paciente com consulta futura marcada a 1 hora e 59 minutos do horário atual. | 1. Acessar a consulta marcada para daqui a 1 hora e 59 minutos.<br>2. Tentar acionar e confirmar o cancelamento. | Caso a clínica adote a antecedência mínima de 2 horas para cancelamento, a ação é bloqueada e a consulta permanece agendada com aviso na tela. |