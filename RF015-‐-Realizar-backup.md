| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito permite ao usuário exportar os dados do aplicativo — incluindo medicamentos cadastrados e horários — gerando um arquivo JSON de backup. O backup deve ser salvo no dispositivo. |
| **Entradas**           | O usuário deve acessar o Sidebar e clicar no botão de Backup para acessar a tela de backup, onde deve existir um botão para efetuar o backup dos dados. |
| **Origem**             | Este requisito é executado no momento em que o usuário clica no botão "Gerar novo Backup". |
| **Saída**              | Arquivo JSON de backup salvo no armazenamento interno do dispositivo. |
| **Destino**            | Após gerar o backup, o aplicativo deve informar o usuário se obteve sucesso ou não e irá manter o usuário na tela de backup |
| **Ação**               | na tela de backup o sistema irá mostrar três informações principais: <br> **Data e hora do último backup** <br> **Botão para gerar um novo backup** que ao ser acionado deve solicitar permissão de armazenamento para o usuário e efetuar todo processo de salvamento do arquivo de backup no dispositivo, a pasta padrão para salvar o arquivo será em  "/storage/emulated/0/Downloads" (Pasta padrão de downloads). <br> Deverá possuir também um **botão de restauração do backup**, que irá buscar o arquivo de backup na pasta padrão e realizar a leitura para popular o banco de dados com as informações salvas anteriormente. Durante o processo de geração e restauração do backup deverá ser exibido um Snackbar que irá informar o estado atual das ações para o usuário. |
| **Pré-condição**       | O aplicativo precisa ter acesso ao armazenamento do dispositivo |
| **Pós-condição**       | Arquivo de backup criado e disponível para o usuário. |
| **Efeitos colaterais** | Criação de arquivo no armazenamento do dispositivo. |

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
