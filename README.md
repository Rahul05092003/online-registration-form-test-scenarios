# Online Registration Form: Test Scenarios

Manual test scenarios for the fields of an online registration form, covering UI checks, valid input, invalid input and length limits.

## Coverage

| Component | IDs | Scenarios |
|---|---|---|
| [First Name](test-scenarios/01-first-name.md) | TS-001 to TS-017 | 17 |
| [Last Name](test-scenarios/02-last-name.md) | TS-018 to TS-034 | 17 |
| [User Name](test-scenarios/03-user-name.md) | TS-035 to TS-053 | 19 |
| [Email](test-scenarios/04-email.md) | TS-054 to TS-072 | 19 |
| [Address](test-scenarios/05-address.md) | TS-073 to TS-085 | 13 |
| [Mobile Number](test-scenarios/06-mobile-number.md) | TS-086 to TS-096 | 11 |
| [Select City](test-scenarios/07-select-city.md) | TS-097 to TS-107 | 11 |
| **Total** | | **107** |

## Structure

```
.
├── README.md
├── test-scenarios.csv     # all scenarios in one file, for spreadsheets or test tools
├── test-scenarios/        # one Markdown file per component
└── open-questions.md      # requirements still to be confirmed
```
