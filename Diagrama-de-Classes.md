## Diagrama

<img width="700" height="700" alt="diagrama_classe" src="https://github.com/user-attachments/assets/8fcb3a3e-afdb-4b14-9656-fb51ce6c6543" />

## Classes

### MedicationDao

Realiza as operações de leitura, inserção, atualização e remoção do medicamento no banco de dados

#### Propriedades

- database: `object` → Instância de conexão do banco de dados
- table: `string` → Nome da tabela no banco de dados

#### Métodos

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Future<int> insert(Medication medication)` | Insere um novo medicamento no banco | `medication` → Objeto `Medication` com os dados a serem inseridos         | `int` → ID inserido ou 0 em caso de erro |
| `Future<int> update(Medication medication)` | Atualiza um medicamento no banco | `medication` → Objeto `Medication` com os dados a serem atualizados | `int` → ID atualizado ou 0 em caso de erro |
| `Future<int> delete(Medication medication)` | Deleta um medicamento no banco | `medication` → Objeto `Medication` a ser removido | `int` → ID do registro removido ou 0 em caso de erro |
| `Future<List<Medication>> getAll()` | Busca todos os registros do banco | N/A | `List<Medication>` → Uma lista com todos os registros na tabela ou `null` se não encontrar registros |
| `Future<Medication?> getById(int id)` | Busca apenas um registro do banco | `int` → ID do registro no banco | `Medication?` → O objeto do medicamento ou `null` se não encontrar o registro |

### Medication

Representa um objeto referente ao medicamento, possuindo métodos para mapear o medicamento para o banco de dados e aplicação

#### Propriedades

- name: `string` → Nome do medicamento,
- type: `string` → Tipo do medicamento,
- frequencyType: `string` → Tipo de frequência,
- frequencyValue: `int` → Valor do tipo de frequência,
- duration: `int` → Duração do medicamento,
- quantity: `int` → Quantidade de medicamento,
- firstMedication: `string` → Primeira data para ministrar o medicamento,

#### Métodos
| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Map<String, dynamic> toMap()` | Mapeia um objeto para `Map<String, dynamic>` | N/A | `Map<String, dynamic>` → Formato de mapeamento para interação com banco de dados |
| `Medication fromMap(Map<String, dynamic> map)` | Mapeia o formato `Map<String, dynamic>` para um objeto | `map` → Formato de mapeamento do banco de dados | `Medication` → objeto do medicamento |

<hr>

### MedicationScheduleDao

Realiza as operações de leitura, inserção, atualização e remoção dos medicamentos agendados no banco de dados

#### Propriedades

- database: `object` → Instância de conexão do banco de dados
- table: `string` → Nome da tabela no banco de dados

#### Métodos

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Future<int> insert(MedicationSchedule medicationSchedule)` | Insere um novo medicamento agendado no banco | `medicationSchedule` → Objeto `medicationSchedule` com os dados a serem inseridos         | `int` → ID inserido ou 0 em caso de erro |
| `Future<int> update(MedicationSchedule medicationSchedule)` | Atualiza um medicamento agendado banco | `medicationSchedule` → Objeto `MedicationSchedule` com os dados a serem atualizados | `int` → ID atualizado ou 0 em caso de erro |
| `Future<int> delete(MedicationSchedule medicationSchedule)` | Deleta um medicamento agendado banco | `medicationSchedule` → Objeto `MedicationSchedule` a ser removido | `int` → ID do registro removido ou 0 em caso de erro |
| `Future<List<Map<String, dynamic>>> getAll()` | Busca todos os registros do banco | N/A | `List<Map<String, dynamic>>` → Uma lista com todos os registros na tabela ou `null` se não encontrar registros |
| `Future<MedicationSchedule?> getById(int id)` | Busca apenas um registro do banco | `int` → ID do registro no banco | `MedicationSchedule?` → O objeto do medicamento agendado ou `null` se não encontrar o registro |

### MedicationSchedule

Representa um objeto referente ao medicamento agendado, possuindo métodos para mapear o agendamento para o banco de dados e aplicação

#### Propriedades

- date: `string` → Data agendada,
- status: `string` → Situação do medicamento,
- medication_id: `int` → Identificador do medicamento (o primeiro medicamento registrado),

#### Métodos
| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Map<String, dynamic> toMap()` | Mapeia um objeto para `Map<String, dynamic>` | N/A | `Map<String, dynamic>` → Formato de mapeamento para interação com banco de dados |
| `MedicationSchedule fromMap(Map<String, dynamic> map)` | Mapeia o formato `Map<String, dynamic>` para um objeto | `map` → Formato de mapeamento do banco de dados | `MedicationSchedule` → objeto do medicamento agendado |

<hr>

### UserDao

Realiza as operações de leitura, inserção, atualização e remoção dos usuários no banco de dados

#### Propriedades

- database: `object` → Instância de conexão do banco de dados
- table: `string` → Nome da tabela no banco de dados

#### Métodos

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Future<int> insert(User user)` | Insere um novo medicamento agendado no banco | `user` → Objeto `User` com os dados a serem inseridos | `int` → ID inserido ou 0 em caso de erro |
| `Future<int> update(User user)` | Atualiza um medicamento agendado banco | `user` → Objeto `User` com os dados a serem atualizados | `int` → ID atualizado ou 0 em caso de erro |
| `Future<int> delete(User user)` | Deleta um medicamento agendado banco | `user` → Objeto `User` a ser removido | `int` → ID do registro removido ou 0 em caso de erro |
| `Future<List<User>> getAll()` | Busca todos os registros do banco | N/A | `List<User>` → Uma lista com todos os registros na tabela ou `null` se não encontrar registros |
| `Future<User?> getById(int id)` | Busca apenas um registro do banco | `int` → ID do registro no banco | `User?` → O objeto do usuário ou `null` se não encontrar o registro |

### User

Representa um objeto referente ao usuário, possuindo métodos para mapear o usuário para o banco de dados e aplicação

#### Propriedades

- name: `string` → Nome do usuário,
- birthDate: `string` → Data de nascimento,

#### Métodos
| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Map<String, dynamic> toMap()` | Mapeia um objeto para `Map<String, dynamic>` | N/A | `Map<String, dynamic>` → Formato de mapeamento para interação com banco de dados |
| `User fromMap(Map<String, dynamic> map)` | Mapeia o formato `Map<String, dynamic>` para um objeto | `map` → Formato de mapeamento do banco de dados | `User` → objeto do medicamento agendado |

<hr>

### UserMedicationDao

Realiza as operações de leitura, inserção, atualização e remoção dos medicamentos relacionados a um usuário no banco de dados

#### Propriedades

- database: `object` → Instância de conexão do banco de dados
- table: `string` → Nome da tabela no banco de dados

#### Métodos

| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Future<int> insert(UserMedication userMedication)` | Insere um novo vinculo de medicamento e usuário no banco | `userMedication` → Objeto `UserMedication` com os dados a serem inseridos | `int` → ID inserido ou 0 em caso de erro |
| `Future<int> update(UserMedication userMedication)` | Atualiza um vinculo de medicamento e usuário no banco | `userMedication` → Objeto `UserMedication` com os dados a serem atualizados | `int` → ID atualizado ou 0 em caso de erro |
| `Future<int> delete(UserMedication userMedication)` | Deleta um vinculo de medicamento e usuário banco | `userMedication` → Objeto `UserMedicationDao` a ser removido | `int` → ID do registro removido ou 0 em caso de erro |
| `Future<List<UserMedication>> getAll()` | Busca todos os registros do banco | N/A | `List<UserMedication>` → Uma lista com todos os registros na tabela ou `null` se não encontrar registros |
| `Future<UserMedication?> getById(int id)` | Busca apenas um registro do banco | `int` → ID do registro no banco | `UserMedication?` → O objeto do vinculo de medicamento e usuário ou `null` se não encontrar o registro |

### UserMedication

Representa um objeto referente ao vinculo entre usuário e medicamento, possuindo métodos para mapear o vinculo para o banco de dados e aplicação

#### Propriedades

- user_id: `int` → Identificador do usuário,
- medication_id: `int` → Identificador do medicamento,

#### Métodos
| Método | Descrição | Parâmetros | Retorno |
|--------|-----------|------------|---------|
| `Map<String, dynamic> toMap()` | Mapeia um objeto para `Map<String, dynamic>` | N/A | `Map<String, dynamic>` → Formato de mapeamento para interação com banco de dados |
| `UserMedication fromMap(Map<String, dynamic> map)` | Mapeia o formato `Map<String, dynamic>` para um objeto | `map` → Formato de mapeamento do banco de dados | `UserMedication` → objeto do vinculo entre usuário e medicamento |