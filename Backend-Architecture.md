N-layer architecture

1. Route - To decide which path (middleware + operation) it should go
2. (optional) Middleware - Operations to be done before reaching Controller, such as req.body data type validations.
3. Controller - Each controller can use multiple service
4. Service
5. DAO (Data Access Objects) - Javascript Object Scheme
6. DB - Postgres

Used Techniques
- Dependency Injection: Aims to make unit testing easier and smaller; Also help source codes to be less coupling to each other.

