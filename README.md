## UML Class Diagram
@startuml
skinparam classAttributeIconSize 0

package "com.mycompany.transactionfrauddetection" {
    class Main {
        + start(primaryStage: Stage): void
        + main(args: String[]): void
    }
}

package "com.mycompany.transactionfrauddetection.model" {
    class Transaction {
        - transactionId: String
        - accountId: String
        - amount: double
        - location: String
        - timestamp: LocalDateTime
        - category: String
        + Transaction(transactionId: String, accountId: String, amount: double, location: String, timestamp: LocalDateTime, category: String)
        + getTransactionId(): String
        + getAccountId(): String
        + getAmount(): double
        + getLocation(): String
        + getTimestamp(): LocalDateTime
        + getCategory(): String
    }

    class Account {
        - accountId: String
        - holderName: String
        - homeLocation: String
        - dailyLimit: double
        - recentTransactions: List<Transaction>
        + Account(accountId: String, holderName: String, homeLocation: String, dailyLimit: double)
        + getAccountId(): String
        + getHolderName(): String
        + getHomeLocation(): String
        + getDailyLimit(): double
        + getRecentTransactions(): List<Transaction>
        + addRecentTransaction(transaction: Transaction): void
    }

    enum Severity {
        LOW
        MEDIUM
        HIGH
    }

    class FraudAlert {
        - transactionId: String
        - riskScore: double
        - reason: String
        - severity: Severity
        + FraudAlert(transactionId: String, riskScore: double, reason: String, severity: Severity)
        + getTransactionId(): String
        + getRiskScore(): double
        + getReason(): String
        + getSeverity(): Severity
    }

    FraudAlert +-- Severity
    Account "1" o-- "*" Transaction : recentTransactions
}

package "com.mycompany.transactionfrauddetection.rules" {
    interface FraudRule {
        + evaluate(tx: Transaction, acc: Account): double
    }

    class HighAmountRule {
        - defaultThreshold: double
        - riskPoints: double
        + HighAmountRule()
        + HighAmountRule(defaultThreshold: double, riskPoints: double)
        + evaluate(tx: Transaction, acc: Account): double
    }

    class LocationMismatchRule {
        - riskPoints: double
        + LocationMismatchRule()
        + LocationMismatchRule(riskPoints: double)
        + evaluate(tx: Transaction, acc: Account): double
    }

    class VelocityRule {
        - windowMinutes: long
        - maxTransactionsInWindow: int
        - riskPoints: double
        + VelocityRule()
        + VelocityRule(windowMinutes: long, maxTransactionsInWindow: int, riskPoints: double)
        + evaluate(tx: Transaction, acc: Account): double
    }

    FraudRule <|.. HighAmountRule
    FraudRule <|.. LocationMismatchRule
    FraudRule <|.. VelocityRule
}

package "com.mycompany.transactionfrauddetection.service" {
    class FraudDetectionEngine {
        - rules: List<FraudRule>
        + FraudDetectionEngine()
        + FraudDetectionEngine(rules: List<FraudRule>)
        + addRule(rule: FraudRule): void
        + evaluateTransaction(tx: Transaction, acc: Account): FraudAlert
        + evaluateAll(transactions: List<Transaction>, accounts: List<Account>): List<FraudAlert>
        - resolveSeverity(riskScore: double): Severity
        - findAccountById(accounts: List<Account>, accountId: String): Account
    }

    FraudDetectionEngine "1" o-- "*" FraudRule : rules
    FraudDetectionEngine ..> Transaction
    FraudDetectionEngine ..> Account
    FraudDetectionEngine ..> FraudAlert
}

package "com.mycompany.transactionfrauddetection.io" {
    class InvalidTransactionException {
        + InvalidTransactionException(message: String)
        + InvalidTransactionException(message: String, cause: Throwable)
    }

    class TransactionFileManager {
        + loadAccounts(filePath: Path): List<Account>
        + loadTransactions(filePath: Path): List<Transaction>
        + writeAlertsToFile(filePath: Path, alerts: List<FraudAlert>): void
        + appendAuditLog(filePath: Path, message: String): void
    }

    TransactionFileManager ..> InvalidTransactionException : throws
    TransactionFileManager ..> Account
    TransactionFileManager ..> Transaction
    TransactionFileManager ..> FraudAlert
}

package "com.mycompany.transactionfrauddetection.ui" {
    class FraudDashboardView {
        - fileManager: TransactionFileManager
        - engine: FraudDetectionEngine
        - allAlerts: ObservableList<FraudAlert>
        - filteredAlerts: ObservableList<FraudAlert>
        - alertTable: TableView<FraudAlert>
        - loadedAccounts: List<Account>
        + FraudDashboardView(fileManager: TransactionFileManager, engine: FraudDetectionEngine)
        + getView(): Parent
        - setupTableColumns(): void
        - setupEvents(): void
        - handleLoadAccounts(): void
        - handleLoadAndScanTransactions(): void
        - handleExportAlerts(): void
        - applyFilter(query: String): void
    }

    FraudDashboardView --> TransactionFileManager
    FraudDashboardView --> FraudDetectionEngine
    FraudDashboardView o-- "*" FraudAlert
    FraudDashboardView o-- "*" Account
}

Main ..> TransactionFileManager : creates
Main ..> FraudDetectionEngine : creates
Main ..> FraudDashboardView : creates
@enduml
    Main --> FraudDashboardView : initializes
    FraudDashboardView ..> FraudAlert : displays
