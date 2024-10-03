# Explanation
1. Looking at messages table in [ERD](https://github.com/activecourses/disworse/wiki/ERD-Decisions), one can't help but think... how many Nullable FKs it is going to eventually have? How would that effect contributors to the project? Will it make our lives harder?

# Current Schema
- [See](https://github.com/activecourses/disworse/wiki/ERD-Decisions).
1. Caveat more than one nullable Foreign key that will need to be validated by application-level.
2. Advantage adding more features (maybe: forums?, threads?, ...) in the future means that we will add a new table + another nullable FK in `messages` table.

# A discussed alternative (1)
- Do note that this doesn't have to represent valid ERD. It is for demonstration purposes.
![disworse-messages-table-alternative](https://github.com/user-attachments/assets/10fead21-da74-4299-9bdb-4c40f8006daa)
1. Advantage messages have only one not null FK.
2. Caveat with each new feature you **might** be adding two new tables.
  1. Do note, that the new relation table may not mean actual M-N relation.

# Decision
1. ...

# Sources
1. [Discord thread - 1](https://discord.com/channels/950993900720492574/1284516874192949412)
2. [Discord thread - 2](https://discord.com/channels/950993900720492574/1288310296192094259)