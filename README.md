## UML Class Diagram

```mermaid
classDiagram
    namespace com_mycompany_transactionfrauddetection {
        class Main {
            +start(primaryStage: Stage) void
            +main(args: String[]) void
        }
    }

    namespace com_mycompany_transactionfrauddetection_model {
        class Transaction {
            -transactionId: String
            -accountId: String
            -amount: double
            -location: String
            -timestamp: LocalDateTime
            -category: String
            +getTransactionId() String
            +getAccountId() String
            +getAmount() double
            +getLocation() String
            +getTimestamp() LocalDateTime
            +getCategory() String
        }

        class Account {
            -accountId: String
            -holderName: String
            -homeLocation: String
            -dailyLimit: double
            -recentTransactions: List~Transaction~
            +getAccountId() String
            +getHolderName() String
            +getHomeLocation() String
            +getDailyLimit() double
            +getRecentTransactions() List~Transaction~
            +addRecentTransaction(transaction: Transaction) void
        }

        class Severity {
            <<enumeration>>
            LOW
            MEDIUM
            HIGH
        }

        class FraudAlert {
            -transactionId: String
            -riskScore: double
            -reason: String
            -severity: Severity
            +getTransactionId() String
            +getRiskScore() double
            +getReason() String
            +getSeverity() Severity
        }
    }

    namespace com_mycompany_transactionfrauddetection_rules {
        class FraudRule {
            <<interface>>
            +evaluate(tx: Transaction, acc: Account)* double
        }

        class HighAmountRule {
            -defaultThreshold: double
            -riskPoints: double
            +evaluate(tx: Transaction, acc: Account) double
        }

        class LocationMismatchRule {
            -riskPoints: double
            +evaluate(tx: Transaction, acc: Account) double
        }

        class VelocityRule {
            -windowMinutes: long
            -maxTransactionsInWindow: int
            -riskPoints: double
            +evaluate(tx: Transaction, acc: Account) double
        }
    }

    namespace com_mycompany_transactionfrauddetection_service {
        class FraudDetectionEngine {
            -rules: List~FraudRule~
            +addRule(rule: FraudRule) void
            +evaluateTransaction(tx: Transaction, acc: Account) FraudAlert
            +evaluateAll(transactions: List~Transaction~, accounts: List~Account~) List~FraudAlert~
            -resolveSeverity(riskScore: double) Severity
            -findAccountById(accounts: List~Account~, accountId: String) Account
        }
    }

    namespace com_mycompany_transactionfrauddetection_io {
        class InvalidTransactionException {
            <<exception>>
        }

        class TransactionFileManager {
            +loadAccounts(filePath: Path) List~Account~
            +loadTransactions(filePath: Path) List~Transaction~
            +writeAlertsToFile(filePath: Path, alerts: List~FraudAlert~) void
            +appendAuditLog(filePath: Path, message: String) void
        }
    }

    namespace com_mycompany_transactionfrauddetection_ui {
        class FraudDashboardView {
            -fileManager: TransactionFileManager
            -engine: FraudDetectionEngine
            -allAlerts: ObservableList~FraudAlert~
            -filteredAlerts: ObservableList~FraudAlert~
            -alertTable: TableView~FraudAlert~
            -loadedAccounts: List~Account~
            +getView() Parent
            -setupTableColumns() void
            -setupEvents() void
            -handleLoadAccounts() void
            -handleLoadAndScanTransactions() void
            -handleExportAlerts() void
            -applyFilter(query: String) void
        }
    }

    Account "1" o-- "*" Transaction : recentTransactions
    FraudAlert --> Severity
    FraudRule <|.. HighAmountRule : implements
    FraudRule <|.. LocationMismatchRule : implements
    FraudRule <|.. VelocityRule : implements
    FraudDetectionEngine "1" o-- "*" FraudRule : rules
    FraudDetectionEngine ..> Transaction
    FraudDetectionEngine ..> Account
    FraudDetectionEngine ..> FraudAlert
    TransactionFileManager ..> InvalidTransactionException : throws
    TransactionFileManager ..> Account
    TransactionFileManager ..> Transaction
    TransactionFileManager ..> FraudAlert
    FraudDashboardView --> TransactionFileManager
    FraudDashboardView --> FraudDetectionEngine
    FraudDashboardView o-- "*" FraudAlert
    FraudDashboardView o-- "*" Account
    Main ..> TransactionFileManager : creates
    Main ..> FraudDetectionEngine : creates
    Main ..> FraudDashboardView : creates
```
