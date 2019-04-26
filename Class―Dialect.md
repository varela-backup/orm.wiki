Dialect
===

Traduz ações da API para o SGBD alvo (MySQL, MariaDB, Postgre, SQLite).

As classes que estendem de Dialect, permitem conexão com o banco de dados, cada classe Dialect tem um configurações específicas para o banco de dados ao qual ela prove conexão.

## Responsavel por: <br name=1>

- [ ] ...

### Atributos <br name=1.1>

- [ ] [_readonly_] typeof Schema: [Schema_Vs_Dialect](Parented-Class―Schema_Vs_Dialect)

### Métodos <br name=1.2>

- [ ] [_public_] createDatabase([EntityManager](Class―EntityManager))
  - [ ] cria uma nova tabela no SGBD com base nas informações contidas em um EntityManager
- [ ] [_public_] storeEntity([Entity](Class―Entity))
  - [ ] executa _insert_ ou _update_ dos dados da entidade no SGBD
- [ ] [_public_] destroyEntity([Entity](Class―Entity))
  - [ ] exclui dados de uma entidade no SGBD