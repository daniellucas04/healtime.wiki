| Campos                 |                                                                           |
|------------------------|---------------------------------------------------------------------------|
| **Descrição**          | Este requisito é iniciado quando o usuário acessa a tela inicial de usuários.  |
| **Entradas**           | Sem entrada |
| **Origem**             | Este requisito é executado sempre que o usuário acessar a tela inicial de usuários |
| **Saída**              | Lista paginada contendo Nome do Usuário, e Data de Nascimento do Usuário obtidos da tabela users.                       |
| **Destino**            | Tela Inicial de Usuários |
| **Ação**               | Ao acessar a tela inicial usuários, o sistema recupera do banco de dados e exibe o Nome do Usuário e Data de Nascimento do Usuário.                |
| **Pré-condição**       | O usuário deve acessar a tela inicial de usuários.                                |
| **Pós-condição**       | Nenhuma modificação nos dados.                  |
| **Efeitos colaterais** | Nenhum.                                                                   |

## Diagrama de sequência

<img width="219" height="179" alt="diagrama-sequencia-listar-users" src="https://github.com/user-attachments/assets/1ca194c8-96cb-426c-9f42-a97bee994dd6" />

<br>

Ao entrar na tela inicial de usuários o sistema consulta a tabela users no banco de dados e exibe uma lista como todos os registros da tabela.