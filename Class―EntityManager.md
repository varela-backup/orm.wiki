EntityManager 
===

...

## Responsavel por: <br name=1>

- [ ] Criar moldes para criação de tabelas no banco de dados
- [ ] Criar entidades e relacionamento com outras entidades
- [ ] Criar novas instancias e salva-las no SGBD
- [ ] Instanciar novas entidades com base em dados contidos no SGBD
- [ ] Descrever os campos das entidades
- [ ] Descrever os relacionamentos entre as entidades

### Atributos <br name=1.1>

- [ ] [_readonly_] Entity: [Entity_Vs_ManagerEntity](Parented-Class―Entity_Vs_ManagerEntity)

### Métodos <br name=1.2>

- [x] construtor([Schema](Class―Schema), name?: string)
  - ~~Se o parâmetro `name` não for definido a classe automaticamente busca o nome da classe e a converte para um formato compreensivel para o banco de dados (utilizando [Dialect::sanitizeTableName](Class―Dialect#reviz)), os nomes `entity_manager` e `entity_manager_vs_schema` não são aceitos como nomes válidos, o que obriga a definição de um `name` caso o objeto criado não seja de uma class não anonima que extende [EntityManager](Class―EntityManager) ou [EntityManager_Vs_Schema](Class―EntityManager_Vs_Schema)~~.
- [ ] [_static_] build([Schema](Class―Schema)): [EntityManager_Vs_Schema](Parented-Class―EntityManager_Vs_Schema)
  - [x] Factory function que constroi uma classe do tipo [EntityManager_Vs_Schema](Parented-Class―EntityManager_Vs_Schema), fixando o parâmetro [Schema](Parented-Class―Schema) do construtor como um objeto fixo.
