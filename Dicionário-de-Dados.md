## Base de dados

A base de dados do sistema deve possuir o nome `healtime`. Ela deve ser executada nativamente utilizando o SQLite instalado no aparelho.

## Diagrama

<img alt="Diagrama Relacional" src="https://github.com/user-attachments/assets/f61563eb-d5e1-4884-a3bb-53e5fd960c5e" />

## Tabelas

Abaixo estão descritas as tabelas modeladas no banco.

### `medications`

| Nome da Coluna     | Tipo de Dado | Obrigatório | Descrição                                                                 |
|--------------------|--------------|-------------|---------------------------------------------------------------------------|
| `id`               | INTEGER      | Sim (PK)    | Identificador único do medicamento. Gerado automaticamente (autoincrement). |
| `name`             | TEXT         | Sim         | Nome do medicamento.                                                      |
| `type`             | TEXT         | Sim         | Tipo do medicamento (Comprimido, Injeção, Gotas, Pomada, Inalador, Líquido). |
| `frequency_type`   | TEXT         | Sim         | Tipo de frequência (Dias, Horas, Semanas, Vezes ao dia). |
| `frequency_value`  | NUMERIC      | Sim         | Valor numérico da frequência (8 -> "de 8 em 8 horas").                 |
| `duration`         | NUMERIC      | Sim         | Duração do tratamento (em dias). |
| `quantity`         | NUMERIC      | Sim         | Quantidade total do medicamento a ser administrada durante o tratamento. |
| `first_medication` | TEXT         | Sim         | Data e hora da primeira dose (formato `YYYY-MM-DDTHH:MM:SS`). |

**Descrição da tabela:**  
A tabela `medications` armazena os dados de cada medicamento cadastrado no sistema, incluindo nome, tipo, frequência de uso, duração do tratamento e quantidade total. Ela serve como base para o agendamento das doses e para o controle do tratamento.

---

### `users`

| Nome da Coluna     | Tipo de Dado | Obrigatório | Descrição                                                                 |
|--------------------|--------------|-------------|---------------------------------------------------------------------------|
| `id`               | INTEGER      | Sim (PK)    | Identificador único do usuário. Gerado automaticamente (autoincrement). |
| `name`             | TEXT         | Sim         | Nome do usuário.                                                      |
| `birth_date`       | TEXT         | Sim         | Data de nascimento do usuário. |
| `active`           | INTEGER      | Sim         | Identifica o usuário Padrão. |

**Descrição da tabela:**  
A tabela `users` guarda as informações pessoais dos usuários do sistema, permitindo identificar quem está em tratamento. Ela possibilita associar os medicamentos e seus respectivos agendamentos a cada paciente.

---

### `medication_schedule`

| Nome da Coluna     | Tipo de Dado | Obrigatório | Descrição                                                                 |
|--------------------|--------------|-------------|---------------------------------------------------------------------------|
| `id`               | INTEGER      | Sim (PK)    | Identificador único da medicação a ser tomada. Gerado automaticamente (autoincrement). |
| `date`             | TEXT         | Sim         | Data na qual o medicamento deve ser tomado.                                                      |
| `status`           | TEXT         | Sim         | Status da medicação sendo eles: "Pendente", "Tomado", "Atrasado", "Esquecido". |
| `medication_id`    | INTEGER      | Sim         | Identificador da medicação registrada. |

**Descrição da tabela:**  
A tabela `medication_schedule` registra o cronograma de administração dos medicamentos. Cada linha representa uma dose programada, vinculada a um medicamento específico, com data e status de execução.

### `user_medication`

| Nome da Coluna     | Tipo de Dado | Obrigatório | Descrição                                                                 |
|--------------------|--------------|-------------|---------------------------------------------------------------------------|
| `id`               | INTEGER      | Sim (PK)    | Identificador único da medicação a ser tomada. Gerado automaticamente (autoincrement). |
| `user_id`             | TEXT         | Sim         | Identificador do usuário registrado.                                                     |
| `medication_id`    | INTEGER      | Sim         | Identificador da medicação registrada. |

**Descrição da tabela:**  
A tabela `user_medication` vincula uma medicação ao seu usuário. Cada linha representa uma medicação, vinculada a um usuário.