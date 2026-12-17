## UML Class Diagram

```mermaid
classDiagram
    class Severity {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
    }

    class Transaction {
        -transactionId: String
        -accountId: String
        -amount: double
        -location: String
        -timestamp: LocalDateTime
        -category: String
    }

    class Account {
        -accountId: String
        -holderName: String
        -homeLocation: String
        -dailyLimit: double
        -recentTransactions: List~Transaction~
        +addTransaction(tx: Transaction) void
        +getRecentTransactions() List~Transaction~
    }

    class FraudAlert {
        -transactionId: String
        -riskScore: double
        -reason: String
        -severity: Severity
    }

    class FraudRule {
        <<abstract>>
        +evaluate(tx: Transaction, acc: Account)* double
    }

    class HighAmountRule {
        +evaluate(tx: Transaction, acc: Account) double
    }

    class LocationMismatchRule {
        +evaluate(tx: Transaction, acc: Account) double
    }

    class VelocityRule {
        +evaluate(tx: Transaction, acc: Account) double
    }

    class FraudDetectionEngine {
        -rules: List~FraudRule~
        +evaluateTransaction(tx: Transaction, acc: Account) FraudAlert
    }

    class InvalidTransactionException {
        <<exception>>
    }

    class TransactionFileManager {
        +loadAccounts(filePath: String) Map~String, Account~
        +loadTransactions(filePath: String) List~Transaction~
        +exportAlerts(alerts: List~FraudAlert~, filePath: String) void
        +appendAuditLog(message: String) void
    }

    class FraudDashboardView {
        +buildView() Parent
    }

    class Main {
        +start(stage: Stage) void
        +main(args: String[]) void
    }

    Account "1" o-- "*" Transaction : recentTransactions
    FraudAlert --> Severity : severity

    FraudRule <|-- HighAmountRule
    FraudRule <|-- LocationMismatchRule
    FraudRule <|-- VelocityRule

    FraudDetectionEngine o-- "*" FraudRule : rules
    FraudDetectionEngine ..> Transaction : evaluates
    FraudDetectionEngine ..> Account : inspects
    FraudDetectionEngine ..> FraudAlert : produces

    TransactionFileManager ..> Account : reads
    TransactionFileManager ..> Transaction : reads
    TransactionFileManager ..> FraudAlert : exports
    TransactionFileManager ..> InvalidTransactionException : throws

    Main --> TransactionFileManager : initializes
    Main --> FraudDetectionEngine : initializes
    Main --> FraudDashboardView : initializes
    FraudDashboardView ..> FraudAlert : displays
