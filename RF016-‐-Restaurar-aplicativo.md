| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito permite ao usuário restaurar o aplicativo para suas configurações iniciais, removendo medicamentos cadastrados, horários, notificações programadas e demais dados persistidos. É uma operação irreversível e o sistema deve solicitar autenticação e exibir um alerta para que o usuário confirme a ação antes de executá-la. |
| **Entradas**           | O usuário deve acionar o botão "Restaurar aplicativo" na tela de menu do aplicativo. |
| **Origem**             | Este requisito é executado na tela "Menu". |
| **Saída**              | Aplicativo limpo, banco de dados reinicializado e notificações canceladas. |
| **Destino**            | Após a restauração, o sistema redireciona o usuário para a tela de tutorial, sendo necessário passar por todo processo de introdução inicial. |
| **Ação**               | Na tela de menu do sistema deve ser exibido um botão "Restaurar sistema". Com o acionamento do botão deverá ser solicitado autenticação do usuário para confirmar identidade, após confirmação deverá ser exibido um alerta com o título "Atenção!" e a mensagem "A restauração do aplicativo resulta na perda de todos os dados já registrados. Recomenda-se realizar um backup antes de realizar esta ação. Tem certeza que deseja restaurar o aplicativo?". O alerta deve contar com dois botões um **Cancelar** e um **Confirmar**. Se o usuário pressionar o botão cancelar, nenhuma restauração será realizada e o alerta será fechado. Caso contrário, será iniciado o processo de restauração do sistema e o usuário será redirecionado para tela de introdução, devendo passar pelo processo novamente. |
| **Pré-condição**       | Usuário deve se identificar com autenticação e confirmar a ação antes da execução. |
| **Pós-condição**       | Aplicativo totalmente limpo, sem medicamentos, horários ou notificações. |
| **Efeitos colaterais** | Perda total de dados cadastrados e cancelamento de todas as notificações. |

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
