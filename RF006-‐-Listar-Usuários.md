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

<img width="392" height="285" alt="diagrama-sequencia-listar-medicamentos" src="https://github.com/user-attachments/assets/b8599d17-1e46-462b-b4e5-e6a385d53dab" />

<br>

Ao entrar na tela inicial de usuários o sistema consulta a tabela users no banco de dados e exibe uma lista como todos os registros da tabela.