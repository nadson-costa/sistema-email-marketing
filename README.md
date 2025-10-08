# Plataforma interna de e-mail marketing
Desenvolvida para resolver um gargalo operacional crítico da agência de marketing digital. A aplicação centraliza a gestão e o disparo de campanhas de e-mail marketing para múltiplos clientes, oferecendo uma solução robusta, escalável e de baixo custo que não era atendida pelas ferramentas de mercado disponíveis.

Este repositório serve como uma vitrine para a arquitetura e as funcionalidades do projeto, mas o código-fonte permanece privado por ser uma solução proprietária.

## Contexto
A agência enfrentava desafios operacionais que limitavam seu crescimento:

1.  **Falta de centralização:** A gestão de campanhas para diferentes clientes era descentralizada, aumentando a complexidade e o risco de erros manuais.
2.  **Limitações de ferramentas:** As soluções de mercado avaliadas apresentavam ou **custos altos** para a base de clientes da agência ou **limitações técnicas** que engessavam a operação.
3.  **Incapacidade de escalar:** Cada novo cliente adicionava uma sobrecarga operacional significativa, tornando o crescimento da receita de e-mail marketing insustentável.

Em vez de depender de soluções de terceiros, construiríamos uma ferramenta interna, moldada exatamente para as nossas necessidades.

## Solução
Desenvolvemos uma API RESTful completa, servindo como o backend para uma interface de frontend. A plataforma foi projetada para ser uma solução multi-tenant, onde a agência pode realizar o onboarding de seus clientes e gerenciar suas operações de e-mail de forma totalmente isolada e segura.

## Principais funcionalidades
-   **Gestão multi-cliente:** Cadastro e gerenciamento de múltiplos clientes, cada um com suas próprias configurações de remetente (domínio autenticado via SendGrid).
-   **Autenticação e autorização por papéis:** Sistema seguro de login com JWT, com diferentes níveis de permissão (`admin` e `equipe`) para proteger as operações.
-   **Envio de campanhas flexível:**
    -   Suporte para campanhas criadas com **HTML puro**.
    -   Integração total com os **Dynamic Templates do SendGrid**, permitindo que a equipe de marketing crie designs visualmente sem precisar de código.
-   **Processamento assíncrono:** O envio de campanhas em massa é delegado a uma fila de tarefas (Celery), garantindo que a API permaneça rápida e responsiva, mesmo ao disparar para milhares de contatos.
-   **Gestão de contatos inteligente:**
    -   Importação de contatos em massa via arquivos **CSV**.
    -   **Validação automática de e-mails** e detecção de duplicados durante o upload.
    -   **Relatório de erros** na importação, permitindo que a equipe corrija e reimporte os dados facilmente.
-   **Auditoria e rastreamento:** O sistema registra qual usuário foi responsável pelo envio de cada campanha.
-   **API para e-mails transacionais:** Um endpoint seguro (autenticado por API Key) permite a integração com sistemas externos (ex: webhooks da Hotmart), possibilitando o disparo de e-mails automáticos baseados em eventos.

## Stack
A aplicação foi construída sob o paradigma de **monolito desacoplado com fila de tarefas**, utilizando tecnologias modernas para garantir performance, escalabilidade e manutenibilidade.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql)
![Celery](https://img.shields.io/badge/Celery-3776AB?style=for-the-badge&logo=celery)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy)
![SendGrid](https://img.shields.io/badge/SendGrid-22BCE3?style=for-the-badge&logo=sendgrid)

| Categoria              | Tecnologias                               |
| ---------------------- | ----------------------------------------- |
| **Backend** | Python 3.11+, FastAPI                     |
| **Banco de Dados** | PostgreSQL                                |
| **ORM & Migrações** | SQLAlchemy com Alembic                    |
| **Fila de Tarefas** | Celery com Redis                          |
| **Validação de Dados** | Pydantic                                  |
| **Autenticação** | JWT (`passlib`, `python-jose`)            |
| **Containerização** | Docker e Docker Compose                   |

## Resultado e impacto
-   **Redução do tempo operacional:** O tempo gasto para configurar e disparar campanhas para múltiplos clientes foi drasticamente reduzido.
-   **Escalabilidade desbloqueada:** A agência agora pode realizar o onboarding de novos clientes sem aumentar a complexidade ou a carga de trabalho manual.
-   **Autonomia e flexibilidade:** A capacidade de adicionar novas funcionalidades sob demanda, como o endpoint de e-mails transacionais, permite que a agência se adapte rapidamente às necessidades do mercado.
-   **Redução de custos:** A solução interna se provou muito mais econômica do que as alternativas de mercado, otimizando o investimento em tecnologia.

Este projeto é um exemplo prático de como o desenvolvimento de software sob medida pode resolver problemas de negócio complexos e se tornar um diferencial competitivo estratégico.
