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

<img width="1498" height="1463" alt="diagrama-sequencia-realizar-backup" src="https://github.com/user-attachments/assets/9cc4ce5e-8526-4f0e-805b-aa1f1fb54caa" />

<br>

Ao acessar a tela de Backup o usuário poderá selecionar entre duas opções.

**1. Gerar Backup:**

- Usuário clica em “Gerar novo Backup”.

- O sistema solicita permissão de armazenamento.

- Se permitido, gera um arquivo JSON de backup e salva em "/storage/emulated/0/Downloads" (Pasta padrão).

- E por fim exibe uma mensagem informando sucesso ou erro.

**2. Restaurar Backup:**

- Usuário clica em “Restaurar Backup”.

- O sistema busca o arquivo JSON na pasta padrão.

- Lê os dados e faz a inserção deles no banco de dados.

- E por fim exibe uma mensagem informando sucesso ou erro.