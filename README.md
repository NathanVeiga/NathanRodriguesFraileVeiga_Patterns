# Design Patterns

Projeto desenvolvido em Java para demonstrar três padrões de projeto, um de cada categoria.

## Tecnologias
- Java 24
- IntelliJ IDEA

## Patterns implementados

### 1. Strategy (Comportamental)
Sistema de descontos para um carrinho de compras, permitindo trocar estratégias em tempo de execução.
- NoDiscount
- PercentageDiscount
- FixedDiscount

### 2. Adapter (Estrutural)
Adaptação de uma biblioteca legada de logs para uma nova interface Logger.
- Logger
- LegacyLogger
- LegacyLoggerAdapter

### 3. Prototype (Criacional)
Clonagem de personagens existentes, permitindo modificar suas propriedades sem recriar todos os atributos.
- Personagem
- Método clone()

## Execução

Execute as seguintes classes principais:

- `strategy.Main`
- `adapter.Main`
- `prototype.Main`