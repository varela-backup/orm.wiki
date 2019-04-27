Schema
===

...

## Responsavel por: <br name=1>

- [ ] Criar/Atualiza/conectar no esquema relacional do SGBD
- [ ] Transformar EntityManagers em tabelas no SGBD

### Atributos <br name=1.1>

- [x] [_readonly_] EntityManager: [EntityManager_Vs_Schema](Class―EntityManager_Vs_Schema)

### Métodos <br name=1.2>

- [x] construtor([Dialect](Class―Dialect), name?: string)
  - ~~Se o parâmetro `name` não for definido a classe automaticamente busca o nome da classe e a converte para um formato compreensivel para o banco de dados (utilizando [Dialect::sanitizeSchemaName](Class―Dialect#)), os nomes `schema` e `schema_vs_dialect` não são aceitos como nomes válidos, o que obriga a definição de um `name` caso o objeto criado não seja de uma class não anonima que extende [Schema](Class―Schema) ou [Schema_Vs_Dialect](Class―Schema_Vs_Dialect)~~.
- [x] [_static_] build([Dialect](Class―Dialect)): [Schema_Vs_Dialect](Class―Dialect)
  - Factory function que constroi uma classe do tipo [Schema_Vs_Dialect](Class―Dialect), fixando o parâmetro [Dialect](Class―Dialect) do construtor como um objeto fixo.
