
A decentralized cross-border payment system for remote work stipends built on Stacks blockchain. RemotePay enables companies to distribute tokenized stipends to remote employees globally, providing transparent, automated, and efficient payroll management.

## 🌟 Overview

RemotePay addresses the challenges of international payroll for remote teams by:
- **Tokenizing Stipends**: Convert traditional payments into blockchain tokens
- **Cross-Border Payments**: Enable instant global transfers without traditional banking delays
- **Automated Distribution**: Schedule recurring payments with smart contracts
- **Transparent Tracking**: Immutable record of all payments and employment data
- **Multi-Currency Support**: Handle various stipend types (housing, internet, equipment, etc.)

## 🏗️ System Architecture

### Smart Contracts

1. **remotepay-token.clar** - Token Management
   - ERC-20 style token for stipend payments
   - Mint, transfer, and allowance functions
   - Balance management and tracking

2. **remote-payroll.clar** - Payroll Management
   - Employee and employer registration
   - Stipend schedule configuration
   - Payment processing and history
   - Cross-border compliance tracking

### Key Features

#### Employee Management
- **Registration**: Employees register with work details and payment preferences
- **Profile Management**: Update personal information and payment settings
- **Status Tracking**: Active, inactive, or pending employee states

#### Stipend Management
- **Multiple Stipend Types**: Housing, internet, equipment, wellness, etc.
- **Flexible Scheduling**: Weekly, bi-weekly, monthly payment cycles
- **Currency Conversion**: Support for various base currencies
- **Amount Adjustment**: Dynamic stipend amount updates

#### Payment Processing
- **Automated Distribution**: Smart contract-based payment scheduling
- **Batch Processing**: Efficient handling of multiple employee payments
- **Payment History**: Complete audit trail of all transactions
- **Compliance Tracking**: Cross-border payment documentation

#### Employer Dashboard
- **Team Overview**: Manage multiple employees and stipend types
- **Payment Scheduling**: Set up and modify payment schedules
- **Budget Management**: Track spending and allocate funds
- **Reporting**: Generate payment reports and analytics

## 🚀 Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for testing
- Node.js and npm for development

### Installation

```bash
git clone <repository-url>
cd RemotePay
clarinet check
```

### Deployment

1. **Deploy Token Contract**
```bash
clarinet deploy --network testnet remotepay-token
```

2. **Deploy Payroll Contract**
```bash
clarinet deploy --network testnet remote-payroll
```

### Basic Usage

#### For Employers

1. **Register as Employer**
```clarity
(contract-call? .remote-payroll register-employer 
  "Tech Corp Inc" 
  "USD" 
  u1000000000000) ;; 1M tokens budget
```

2. **Add Employee**
```clarity
(contract-call? .remote-payroll register-employee 
  'ST1EMPLOYEE...
  "John Doe"
  "Software Engineer"
  "United States")
```

3. **Set Stipend Schedule**
```clarity
(contract-call? .remote-payroll set-stipend-schedule
  'ST1EMPLOYEE...
  "housing"
  u1000000000 ;; 1000 tokens
  u604800)    ;; Weekly (7 days in seconds)
```

#### For Employees

1. **Check Balance**
```clarity
(contract-call? .remotepay-token get-balance 'ST1EMPLOYEE...)
```

2. **View Payment History**
```clarity
(contract-call? .remote-payroll get-payment-history 'ST1EMPLOYEE...)
```

3. **Transfer Tokens**
```clarity
(contract-call? .remotepay-token transfer 
  u500000000 
  'ST1EMPLOYEE... 
  'ST1RECIPIENT... 
  none)
```

## 💡 Use Cases

### 1. Global Tech Company
- **Challenge**: Paying remote developers in 15+ countries
- **Solution**: Automated monthly salary + weekly stipends for home office setup
- **Benefits**: Reduced payment processing time from weeks to minutes

### 2. Digital Nomad Agency
- **Challenge**: Managing varying living costs across different cities
- **Solution**: Location-based housing stipends with automatic adjustments
- **Benefits**: Fair compensation regardless of location

### 3. Remote Education Platform
- **Challenge**: Compensating teachers with different equipment needs
- **Solution**: Category-specific stipends (internet, teaching tools, workspace)
- **Benefits**: Transparent allocation of education budgets

## 🔧 Configuration

### Token Economics
- **Total Supply**: 1 billion RPAY tokens
- **Decimals**: 6 (1 RPAY = 1,000,000 microunits)
- **Initial Distribution**: Minted to payroll contract for distribution

### Payment Schedules
- **Minimum Interval**: 1 day (86400 seconds)
- **Maximum Stipend**: Configurable per employer
- **Grace Period**: 24 hours for payment processing

### Security Features
- **Access Control**: Only authorized employers can manage employees
- **Payment Limits**: Daily and monthly spending limits
- **Emergency Pause**: Ability to halt payments if needed
- **Audit Trail**: Immutable record of all transactions

## 📊 Smart Contract Functions

### Token Contract (remotepay-token.clar)
- `transfer` - Send tokens between addresses
- `mint` - Create new tokens (restricted to authorized minters)
- `get-balance` - Check token balance
- `get-total-supply` - View total token supply

### Payroll Contract (remote-payroll.clar)
- `register-employer` - Add new employer to system
- `register-employee` - Add employee under employer
- `set-stipend-schedule` - Configure payment schedule
- `process-payments` - Execute scheduled payments
- `get-employee-info` - Retrieve employee details
- `get-payment-history` - View payment records

## 🛡️ Security Considerations

- **Access Control**: Function-level permissions for employers and employees
- **Input Validation**: Comprehensive checks on all user inputs
- **Reentrancy Protection**: Safe state updates before external calls
- **Integer Overflow**: SafeMath-style operations for all arithmetic
- **Emergency Controls**: Pause functionality for critical situations

## 🌍 Cross-Border Compliance

RemotePay is designed with international employment law in mind:
- **Tax Reporting**: Integration hooks for tax calculation services
- **KYC/AML**: Employee verification workflows
- **Regulatory Compliance**: Configurable rules per jurisdiction
- **Audit Support**: Comprehensive transaction logging

## 📈 Roadmap

### Phase 1: Core Functionality ✅
- Basic token and payroll contracts
- Employee registration and payment processing
- Simple stipend scheduling

### Phase 2: Enhanced Features
- Multi-currency support with oracle integration
- Advanced payment scheduling (holidays, bonuses)
- Employee self-service portal

### Phase 3: Integration & Analytics
- Payroll software integrations
- Advanced analytics and reporting
- Mobile application for employees

### Phase 4: DeFi Integration
- Yield farming for idle stipend funds
- Cross-chain bridge support
- Decentralized governance for protocol updates

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

- **Documentation**: [docs.remotepay.io](https://docs.remotepay.io)
- **Discord**: [RemotePay Community](https://discord.gg/remotepay)
- **Email**: support@remotepay.io
- **GitHub Issues**: Report bugs and request features

## 🙏 Acknowledgments

- Stacks Foundation for blockchain infrastructure
- Clarinet team for development tools
- Remote work community for feedback and testing

---

*Empowering the future of work, one stipend at a time.* 🚀