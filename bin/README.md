# Bank Management API (Assignment 3)

## A. Project Overview
Этот проект представляет собой API для управления банковской системой. Он позволяет регистрировать клиентов, открывать различные типы счетов, выполнять транзакции пополнение и снятие а еще валидировать данные перед сохранением в базу данных.

**Основные сущности:**
* **Customer:** Клиент банка Имя, Email.
* **BankAccount (Abstract):** Базовый класс для всех счетов.
* **SavingsAccount:** Сберегательный счет имеет процентную ставку, нельзя уходить в минус.
* **CheckingAccount:** Расчетный счет имеет лимит овердрафта, можно уходить в минус.

## B. OOP Design Documentation
Проект демонстрирует ключевые принципы ООП:

1.  **Abstraction (Абстракция):**
    * Класс BankAccount является абстрактным, так как мы не можем создать "просто счет", только конкретный тип.
    * Метод withdraw() является абстрактным, заставляя подклассы реализовать свою логику снятия средств.

2.  **Inheritance (Наследование):**
    * SavingsAccount и CheckingAccount наследуются от BankAccount. Они переиспользуют поля id, balance, owner.

3.  **Polymorphism (Полиморфизм):**
    * В классе BankService метод withdraw принимает любой BankAccount.
    * Java автоматически определяет, какую реализацию вызвать (с проверкой овердрафта или без), в зависимости от типа объекта.

4.  **Encapsulation (Инкапсуляция):**
    * Все поля классов private или protected. Доступ к ним осуществляется через геттеры и сеттеры.

5.  **Composition (Композиция):**
    * Класс BankAccount содержит поле private Customer owner. Счет не может существовать без владельца.

6.  **Interfaces (Интерфейсы):**
    * Интерфейс Validatable гарантирует, что все ключевые сущности имеют метод validate() для проверки корректности данных.

### UML Diagram
```mermaid
classDiagram
    class Validatable {
        <<interface>>
        +validate() boolean
    }

    class Customer {
        -int id
        -String name
        -String email
        +validate() boolean
    }

    class BankAccount {
        <<abstract>>
        #int id
        #String accountNumber
        #double balance
        #Customer owner
        +deposit(double)
        +withdraw(double)*
    }

    class SavingsAccount {
        -double interestRate
        +withdraw(double)
    }

    class CheckingAccount {
        -double overdraftLimit
        +withdraw(double)
    }

    Validatable <|.. Customer
    Validatable <|.. BankAccount
    BankAccount <|-- SavingsAccount
    BankAccount <|-- CheckingAccount
    BankAccount *-- Customer : Composition