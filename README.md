# C-Backend-Developer
C++ Backend Developer with focus on clean architecture and banking domain. Experience in core banking simulations, interest accrual, deposits and tax handling. Open to relocation in Germany.
Вернуться к заполнению github, readme, полноценная банковская программа на языке C++ для подсчёта баланса дня и месяца и процентов и налогов с прибыли и штрафов за досрочное закрытие счета и что со счётом если с него снимать часть.
- SavingsAccount        (накопительный)
- FixedDepositAccount   (срочный вклад)
- CheckingAccount       (расчётный)
class Account {
protected:
    double balance;
    double interestRate;
    bool isClosed;

public:
    virtual void deposit(double amount) = 0;
    virtual void withdraw(double amount) = 0;
    virtual double calculateDailyInterest() const = 0;
    virtual void applyMonthlyInterest() = 0;
    virtual void closeAccount() = 0;

    double getBalance() const;
};

class FixedDepositAccount : public Account {
private:
    double earlyClosePenalty;
    double taxRate;

public:
    double calculateDailyInterest() const override;
    void applyMonthlyInterest() override;
    void closeAccount() override;
};
class FixedDepositAccount : public Account {
private:
    double earlyClosePenalty;
    double taxRate;

public:
    double calculateDailyInterest() const override;
    void applyMonthlyInterest() override;
    void closeAccount() override;
};
dailyInterest = balance * (annualRate / 365)
Если withdraw < balance:
  баланс уменьшается
  проценты дальше считаются от нового баланса
  для FixedDeposit → штраф или снижение ставки
Баланс: 10 000 €
Снятие: 2 000 €
Новый баланс: 8 000 €
Проценты дальше считаются с 8 000 €
balance → 0
account → closed

penalty = balance * 0.05
balance -= penalty

core-banking-system/
│
├── README.md
├── CMakeLists.txt
│
├── src/
│   ├── main.cpp
│   ├── bank.cpp
│   ├── account.cpp
│   ├── savings_account.cpp
│   ├── fixed_deposit_account.cpp
│
├── include/
│   ├── bank.h
│   ├── account.h
│   ├── savings_account.h
│   ├── fixed_deposit_account.h
│
├── tests/
│   └── interest_tests.cpp
