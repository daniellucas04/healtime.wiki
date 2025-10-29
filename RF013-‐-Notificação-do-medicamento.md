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

<img width="1342" height="468" alt="diagrama-sequencia-medicamento-notificacao" src="https://github.com/user-attachments/assets/c9185ecf-e676-4507-928c-5ebf031df4e0" />

<br>

Ao entrar na tela de notificações de medicamento, o usuário visualizará as opções disponíveis para configurar o tipo de notificação desejada.

O processo segue conforme os passos abaixo:

Ao abrir a tela CreateMedicationStep9Notifications():
O sistema inicializa o componente de configuração de notificações e carrega os medicamentos recentemente cadastrados.

O usuário seleciona o tipo de notificação desejado:
As opções disponíveis são:
- Não notificar
- Notificar no horário
- Notificar com adiantamento (5 minutos antes)
- Notificar com atraso (5 minutos depois)

A tela chama o método hasPermission() do NotificationService:
O sistema verifica se o aplicativo possui permissão do sistema operacional para exibir notificações.

Caso não possua permissão, o aplicativo exibe um diálogo solicitando autorização ao usuário (via showDialog()), oferecendo a opção de conceder ou negar a permissão.

Caso o usuário conceda a permissão, o processo continua normalmente.

A tela solicita o acesso ao banco de dados local:
Através da chamada DatabaseHelper.instance, o aplicativo obtém a instância atual do banco de dados SQLite, utilizada para acessar os agendamentos dos medicamentos.

A tela acessa o DAO para buscar os agendamentos:
É instanciado o MedicationScheduleDao, e o método getByIdForScheduling(id) é chamado para recuperar os registros de horários associados ao(s) medicamento(s) recém-cadastrado(s).
O DAO consulta o banco de dados e retorna uma lista de objetos MedicationSchedule com as informações necessárias para o agendamento.

Agendamento das notificações:
A tela chama o método scheduleMedicationNotifications(medicationSchedule, type) do NotificationService, passando como parâmetros os dados de cada medicamento e o tipo de notificação selecionado.
O serviço então cria as notificações locais no sistema operacional conforme a configuração escolhida:

- inHour: notificação no horário exato.
- advance: notificação 5 minutos antes.
- delayed: notificação 5 minutos após o horário programado.
- off: nenhuma notificação é agendada.

Exibição do carregamento:
Enquanto o processo de agendamento é executado, o aplicativo exibe um indicador de carregamento (loading) para o usuário, informando que as notificações estão sendo configuradas.

Conclusão do processo:
Após o agendamento de todas as notificações, o sistema remove o indicador de carregamento e redireciona o usuário para a tela inicial do aplicativo, concluindo a configuração de notificações.
