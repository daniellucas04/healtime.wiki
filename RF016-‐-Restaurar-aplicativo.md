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

<img width="1001" height="526" alt="diagrama-sequencia-restauracao-app" src="https://github.com/user-attachments/assets/586d1611-6305-48df-b691-422fb12dc079" />

<br>

Ao entrar na tela menu, o usuário visualizará o botão para restauração do sistema.

O processo segue conforme os passos abaixo:

Ao abrir a tela MenuView():
O sistema inicializa o botão de restauração do sistema.

O usuário pressiona o botão de restauração e então:

A tela chama o método Authenticate.requestAuth() do Authenticate helper:
O sistema solicita autenticação do usuário.

Caso não possua permissão, o aplicativo volta para o menu sem nenhuma ação tomada.

Caso o usuário conceda a permissão, o processo continua normalmente.

A tela exibe um alerta e solicita uma confirmação para prosseguir com a restauração do sistema através do showDialog().

Caso não possua confirmação o aplicativo volta para o menu sem nenhuma ação tomada.

Caso o usuário confirme a restaução, o processo continua normalmente.

Através da chamada DatabaseHelper.instance.resetDatabase(), o aplicativo obtém a instância atual do banco de dados SQLite, e realiza o reset do banco de dados, excluindo os dados cadastrados nas tabelas.

Através da chamada notification.cancelAllNotifications(), o aplicativo irá remover todas as notificações que estão agendadas.

Por fim, o sistema irá redirecionar o usuário com a chamada Navigator.pushNamedAndRemoveUntil(), enviando o usuário para a tela de introdução do aplicativo.

Conclusão do processo:
Após restauração do aplicativo, o usuário é redirecionado a tela de introdução do aplicativo, finalizando a restauração.
