DataBase Schema


**Users **
   id        - integer      - not null, PK
   firstName - varchar(100) - not null
   lasttName - varchar(100) - not null
   userName  - varchar(100) - not null, indexed, unique
   email     - varchar(100) - not null, indexed, unique
   createdAt -datatimestamp - notnull
   updatedAt -datatimestamp - notnull
   

  