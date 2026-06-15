Jeferson Rosa de Azevedo - 202322094

Documentação

O projeto foi desenvolvido utilizando Node.js com o framework Express, estruturando uma API REST robusta e modular. Para gerenciamento de variáveis sensíveis, foi utilizado o dotenv com arquivo .env, garantindo segurança na configuração do ambiente. A autenticação foi implementada com JWT (JSON Web Token), permitindo controle de acesso seguro entre cliente e servidor. Além disso, foram aplicados mecanismos de autorização para proteger rotas específicas.

A aplicação utiliza dois tipos de banco de dados: SQL (MySQL) com Sequelize para gerenciamento de usuários e NoSQL (MongoDB) com Mongoose para os recursos de carro, moto e marca de roupa, caracterizando uma arquitetura híbrida. Para segurança, foram adotadas boas práticas baseadas no OWASP, incluindo uso de helmet, rate-limit, xss-clean e mongo-sanitize.

Os testes de integração foram implementados com Jest e Supertest, garantindo o funcionamento correto de todos os endpoints da aplicação. A documentação da API foi gerada automaticamente com Swagger, facilitando o entendimento e uso dos endpoints.

A aplicação foi containerizada com Docker, incluindo Dockerfile e docker-compose para orquestração dos serviços, garantindo portabilidade e padronização do ambiente. O projeto segue uma arquitetura organizada em camadas, promovendo escalabilidade, manutenção e boas práticas de desenvolvimento backend.


