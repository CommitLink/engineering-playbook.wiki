BRANCH NAMING: 

[TYPE]-[short summary]-#[JIRA_TICKET_ID]

Example: ft-contact-form-#12222

COMMIT MESSAGE: 

[TYPE](feature): description

ft(contact): implement exactly once delivery

PULL REQUEST:

#[JIRA_TICKET_ID] [Story description]

Example: #122342 implementing contact form validation


CODE FORMATTING:
Configure EsLint & Prettier code formatters
Configure Husky (pre-commit action rules)

FILE NAMING:
Component name should contain the action being worked on
File name should be in camelCase format

When it comes to Unit testing we may use VITEST

All these rules should be evaluated before committing or pushing the codes.