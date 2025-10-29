| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado após a finalização do cadastro de um medicamento. O sistema deve permitir ao usuário definir o tipo de notificação desejada (sem notificação, no horário, com adiantamento ou com atraso). Com base nessa escolha, o aplicativo agenda notificações locais no dispositivo para lembrar o usuário de tomar o medicamento nos horários programados. |
| **Entradas**           | O usuário deve selecionar uma das opções de notificação disponíveis: **Não notificar**, **Notificar no horário**, **Notificar com adiantamento (5 min antes)** ou **Notificar com atraso (5 min depois)**. |
| **Origem**             | Este requisito é executado ao final do fluxo de cadastro do medicamento, na tela “Notificações”. |
| **Saída**              | Notificações locais agendadas de acordo com o tipo de notificação selecionado. |
| **Destino**            | Após a seleção do tipo de notificação e finalização do agendamento, o aplicativo deve redirecionar o usuário para a tela inicial. |
| **Ação**               | Na tela de notificações do medicamento o sistema exibe quatro opções de notificação: <br> **O usuário escolhe uma opção e confirma.** <br> **O método _finishNotifications(type) é chamado** e dentro dele é verificado se o aplicativo possui permissão de notificação, caso não tenha é solicitado a permissão por meio de um _AlertDialog_. <br> **Com permissão concedida**, acessa o banco de dados na tabela **medication_schedule** (por meio do `DAO`) para obter os horários e dados dos medicamentos cadastrados. <br> **Agenda as notificações locais** por meio do serviço `NotificationService.scheduleMedicationNotifications()` com base na forma de notificação selecionada. Cada tipo de notificação deve possuir um texto padrão, sendo eles: <br> `No horário`: "Está na hora de tomar o seu medicamento: Paracetamol 💊", <br> `adiantada`: "Lembrete: em breve será hora de tomar Paracetamol às 14:00 ⏰" e <br> `atrasada`: "Parece que você ainda não tomou Paracetamol 😕 (programado para 14:00)" <br> **Ao término**, o sistema exibe um loading enquanto o processo é executado e, após concluir, redireciona o usuário para a tela inicial. |
| **Pré-condição**       | O medicamento deve estar cadastrado e possuir horários definidos no banco de dados. |
| **Pós-condição**       | As notificações são agendadas e estarão disponíveis conforme os horários e tipos definidos. |
| **Efeitos colaterais** | Exibição de notificações locais no dispositivo conforme o tipo e horário configurados. |

## Diagrama de sequência

<img width="927" height="697" alt="diagrama-sequencia-medicamento-cadastro" src="https://github.com/user-attachments/assets/9ceed099-020e-4209-bb9e-f86ee97b45d2" />

<br>

Ao entrar na tela de cadastro o `primeiro passo` deve ser exibido:
- Após inserção da entrada e tocar no botão próximo, o `segundo passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `terceiro passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `quarto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `quinto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `sexto passo` deve ser exibido. 
- Após inserção da entrada e tocar no botão próximo, o `sétimo passo` deve ser exibido.

Após todas os passos serem preechidos e o tocar no botão finalizar. O controller deverá receber os dados e instânciar um objeto da classe `Medication` para popular os dados e logo após instânciar um objeto do tipo `MedicationDao`. Ao instânciar os objetos deverá utilizar o método `insert`, passando como entrada o objeto da classe `Medication`. No fim da operação, o usuário será redirecionado para a página inicial

