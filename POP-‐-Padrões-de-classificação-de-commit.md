# Padrões de classificação de commits

## Sintaxe

Abaixo está a sintaxe de um commit:

```
<tipo>(<escopo opcional>): <descrição curta>
```

## Exemplos

```
feat(server): Adição do script principal que inicia um servidor websockets
```

```
fix(cliente): Conserto do redimensionamento do terminal conforme o tamanho da tela
```

```
chore: Criado o projeto Angular e removido os arquivos de placeholder
```

---

## Tipos

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Mudanças só em documentação |
| `style` | Formatação (espaços, ponto e vírgula), sem mudar lógica |
| `refactor` | Reestruturação de código sem mudar comportamento |
| `test` | Adição ou ajuste de testes |
| `build` | Mudanças no build ou dependências (npm, webpack) |
| `chore` | Tarefas de manutenção que não afetam o código de produção |
| `revert` | Reverte um commit anterior |