# Teste Prático - Iniflex | PROJEDATA

Este projeto foi desenvolvido como parte de um teste técnico para a vaga de desenvolvedor. O objetivo é demonstrar competências em manipulação de coleções, lógica de programação, cálculos financeiros com precisão e gestão de datas em Java.

## 🚀 Funcionalidades

O sistema é um CRUD interativo via consola que permite realizar as seguintes operações:

1.  **Inserção de Dados**: Cadastro automático dos funcionários conforme a tabela base.
2.  **Remoção Segura**: Remoção de funcionários específicos (Ex: "João") tratando exceções de modificação concorrente.
3.  **Listagem Formatada**: Exibição de dados com datas no formato `dd/MM/yyyy` e valores monetários no padrão brasileiro (R$).
4.  **Reajuste Salarial**: Aplicação de 10% de aumento em todos os salários utilizando `BigDecimal`.
5.  **Agrupamento (MAP)**: Organização dos funcionários por função num `Map<String, List<Funcionario>>`.
6.  **Filtros de Data**: Listagem de funcionários que fazem aniversário nos meses 10 (Outubro) e 12 (Dezembro).
7.  **Cálculo de Idade**: Identificação do funcionário mais velho e cálculo exato da sua idade usando a API `java.time`.
8.  **Ordenação**: Exibição da lista de funcionários em ordem alfabética.
9.  **Totalização**: Cálculo do somatório total da folha de pagamento.
10. **Cálculo de Salários Mínimos**: Relação de quantos salários mínimos cada funcionário recebe (Base: R$ 1.212,00).

## 🛠️ Tecnologias Utilizadas

-   **Java 17+** (ou versão utilizada)
-   **API java.time**: Uso de `LocalDate` e `Period` para gestão precisa de datas.
-   **java.math.BigDecimal**: Para cálculos financeiros sem erros de arredondamento.
-   **Java Collections**: Uso de `List`, `ArrayList`, `Map` e `HashMap`.
-   **Lambdas e Streams**: Código moderno e legível para iterações e filtros.

## 📋 Como Executar

1. Clona o repositório:
   ```bash
   git clone [https://github.com/allysonsr/Teste-Pratico-PROJEDATA.git](https://github.com/allysonsr/Teste-Pratico-PROJEDATA.git)
