# Gerador de Relatórios em Excel com VBA

Este projeto é um gerador de relatórios simples em Excel utilizando VBA (Visual Basic for Applications). Ele coleta dados de uma planilha chamada "Dados" e gera um relatório estruturado em uma nova planilha, que inclui um total geral.

## Funcionalidades

- **Coleta de Dados:** O código lê os dados da planilha "Dados", que deve conter informações com cabeçalhos como "Item", "Quantidade" e "Preço".
- **Criação do Relatório:** Gera uma nova planilha chamada "Relatório" que possui:
  - Um título centralizado.
  - Colunas para Item, Quantidade, Preço e Total.
  - Cálculo automático do total para cada item.
  - Total geral no final, destacado.
  - Formatação visual para facilitar a leitura.

## Estrutura da Planilha "Dados"

A planilha "Dados" deve ser estruturada da seguinte forma:

| **Item**    | **Quantidade** | **Preço** |
|-------------|----------------|-----------|
| Produto A   | 10             | 5.00      |
| Produto B   | 5              | 20.00     |
| Produto C   | 2              | 15.00     |

### Instruções para Uso

1. **Abra o arquivo** do Excel habilitado para macros (*.xlsm).
2. **Crie uma planilha chamada "Dados"** com a estrutura mencionada acima.
3. **Pressione `ALT + F11`** para abrir o Editor VBA e insira o código fornecido.
4. **Execute a macro** `GerarRelatorioEstruturado`.
5. Um novo relatório será gerado com os dados da planilha "Dados".

## Pré-requisitos

- Microsoft Excel (com suporte para macros).
- Conhecimento básico em VBA para ajustes e modificações.

## Licença

Este projeto está sob a licença [MIT](LICENSE).

## Contato

Se você tiver alguma dúvida ou sugestão, sinta-se à vontade para entrar em contato.
