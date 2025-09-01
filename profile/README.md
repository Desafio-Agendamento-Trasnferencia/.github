
# Projeto de Agendamento de Transferências

Este projeto tem como objetivo permitir o **agendamento de transferências financeiras** entre contas, utilizando **Java 11** no backend (Spring Boot) e **Vue.js** no frontend. O projeto está dividido em dois repositórios principais:  

- **Backend:** API responsável por gerenciar contas, agendamentos e regras de negócio.  
- **Frontend:** SPA em Vue.js para interação com o usuário, consumindo a API do backend.

---

## Funcionalidades principais

- Visualização de saldo das contas.  
- Agendamento de transferências com datas futuras.  
- Cálculo automático de taxas baseado no prazo da transferência.

---

## Subindo o projeto rapidamente com Docker Compose

Para facilitar a execução completa do projeto, criamos um **repositório de infraestrutura** contendo um `docker-compose.yml` que sobe **frontend e backend juntos**.

1. Acesse o repositório de infraestrutura:


[Repositório](https://github.com/Desafio-Agendamento-Trasnferencia/transferencia-infra.git)

2. Clone o repositório e suba os containers:

```bash
git clone https://github.com/Desafio-Agendamento-Trasnferencia/transferencia-infra.git
cd transferencia-infra
docker-compose up -d
```

ou execute o segunte arquivo docker-compose

```yml
services:
  frontend:
    image: jonathancarvalho039/app-transferencia:latest
    container_name: frontend
    ports:
      - "80:80"
    restart: unless-stopped
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    image: jonathancarvalho039/api-transferencia:latest
    container_name: backend
    ports:
      - "8080:8080"
    restart: unless-stopped
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

- Frontend: [http://localhost](http://localhost)  
- Backend: [http://localhost:8080](http://localhost:8080)

> Todos os serviços estarão conectados na mesma rede Docker, permitindo que o frontend se comunique com o backend automaticamente.

---

## Inicialização individual

Caso deseje, **cada projeto pode ser executado de forma independente**:

### Backend
[Repositório](https://github.com/Desafio-Agendamento-Trasnferencia/api-transfereicia.git)
- Instruções completas para build e execução estão disponíveis dentro do próprio repositório do backend.  

### Frontend
[Repositório](https://github.com/Desafio-Agendamento-Trasnferencia/painel-transferencia.git)  
- Instruções completas para dev (`npm run dev`) estão no repositório do frontend.

---

## Tecnologias utilizadas

- **Backend:** Java 11, Spring Boot, Maven, H2 Database (runtime).  
- **Frontend:** Vue.js, Vite, TypeScript.  
- **Infraestrutura:** Docker, Docker Compose, Nginx (para frontend).  

---

## Estrutura do projeto

```
.
├── api-transfereicia/            # Repositório do backend
├── painel-transferencia/         # Repositório do frontend
├── transferencia-infra/          # Repositório de infraestrutura com docker-compose
└── .gitgub                       # Este arquivo
```
