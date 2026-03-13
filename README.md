# QA Docker Compose Lab 
 
Acest proiect demonstreaza configurarea unui mediu de testare multi-container folosind Docker Compose. 
 
## Servicii configurate: 
- **Baza de date (db)**: PostgreSQL 16-alpine cu Healthcheck activ. 
- **Cache (cache)**: Redis 7-alpine. 
- **Interfata (adminer)**: Adminer pentru gestionarea bazei de date (disponibil la portul 8888). 
 
## Ce am invatat: 
- Definirea dependintelor intre containere (depends_on). 
- Configurarea variabilelor de mediu pentru securitatea bazei de date. 
- Utilizarea volumelor pentru persistenta datelor. 
- Validarea mediului prin comenzi SQL intr-o interfata web. 
