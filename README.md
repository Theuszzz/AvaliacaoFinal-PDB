🚗 EasyCar – Sistema de Gestão de Aluguel de Veículos


Sistema backend em Django REST Framework para informatização, controle e segurança no processo de aluguel de veículos.
📌 Sobre o Projeto

A EasyCar é uma locadora de veículos que busca modernizar suas operações com um sistema digital centralizado. Este projeto implementa o backend RESTful da plataforma, com foco em:

    ✅ Informatização do processo de aluguel  
    🗃️ Centralização de dados (clientes, veículos, contratos)  
    🔐 Controle de acesso por perfis (funcionários e clientes)  
    📄 Documentação clara e interativa da API

A arquitetura segue boas práticas de desenvolvimento ágil, com backlog priorizado em Épicos e Histórias de Usuário, alinhados aos objetivos estratégicos do negócio.
🧩 Estrutura do Projeto (Backlog em Camadas)
Camada
	
Descrição
🎯 Objetivos de Negócio
	
Por que estamos construindo isso?<br>- Informatizar aluguéis<br>- Centralizar dados<br>- Garantir segurança por permissões
📦 Épicos
	
Grandes funcionalidades entregáveis<br>1. Autenticação e Gestão de Acesso<br>2. Gestão de Inventário de Carros<br>3. Gestão de Contratos de Aluguel<br>4. Acesso do Cliente e Consulta<br>5. Documentação da API
📝 Histórias de Usuário
	
Tarefas concretas no backlog (ex: “Como Funcionário, quero cadastrar um carro…”)<br>➡️ Priorizadas (Alta/Média/Baixa) e com critérios de aceitação claros

➡️ Confira o Backlog Detalhado abaixo.
🛠️ Tecnologias Utilizadas

    Backend: Python 3.10+  
    Framework: Django 4.2 + Django REST Framework (DRF)  
    Autenticação: Token Authentication (DRF)  
    Permissões: Django Groups + Custom Permissions  
    Documentação: drf-spectacular (OpenAPI 3.0 / Swagger UI)  
    Banco de Dados: PostgreSQL (recomendado) / SQLite (desenvolvimento)  
    Testes: pytest + factory_boy (em desenvolvimento)

📦 Instalação e Execução (Desenvolvimento)
Pré-requisitos

    Python 3.10+
    pip
    virtualenv (ou venv)
    PostgreSQL (opcional para produção)

Passo a passo

bash
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25

Acesse

    🌐 API: http://localhost:8000/api/  
    📚 Documentação interativa (Swagger): http://localhost:8000/api/schema/swagger-ui/  
    👨‍💼 Django Admin: http://localhost:8000/admin/

🔐 Autenticação

A API utiliza Token Authentication do DRF:

bash
1
2
3
4
5
6
7

Use o token nas requisições protegidas:

http
1
2

📋 Backlog do Produto (Resumo)
🎯 Épico 1: Autenticação e Gestão de Acesso
Prioridade
	
História de Usuário
⭐ Alta
	
Como Admin, quero criar os grupos Funcionários e Clientes.
⭐ Alta
	
Como Usuário, quero me autenticar via token seguro.
🟨 Média
	
Como Desenvolvedor, quero garantir que endpoints restritos exijam token válido.
🚙 Épico 2: Gestão de Inventário de Carros
Prioridade
	
História de Usuário
⭐ Alta
	
Como Funcionário, quero cadastrar um novo carro (marca, modelo, placa, status).
🟨 Média
	
Como Funcionário, quero listar carros com filtro por status (disponível/alugado).
🟨 Média
	
Como Funcionário, quero atualizar o status de um carro via PATCH.
📝 Épico 3: Gestão de Contratos de Aluguel
Prioridade
	
História de Usuário
⭐ Alta
	
Como Funcionário, quero registrar um contrato (cliente + carro), atualizando o status do carro para Alugado.
🟨 Média
	
Como Funcionário, quero finalizar um contrato, devolvendo o carro ao status Disponível.
👤 Épico 4: Acesso do Cliente e Consulta
Prioridade
	
História de Usuário
🟨 Média
	
Como Cliente, quero visualizar apenas meus próprios aluguéis.
🟨 Média
	
Como Desenvolvedor, quero impedir que clientes modifiquem dados de carros ou contratos.
📚 Épico 5: Documentação da API
Prioridade
	
História de Usuário
🟩 Baixa
	
Como Desenvolvedor Front-end, quero acessar a documentação interativa (Swagger/OpenAPI).

➡️ As histórias de alta prioridade já estão em desenvolvimento na Sprint 1.
🤝 Como Contribuir

    Faça um fork do projeto  
    Crie uma branch para sua feature: git checkout -b feat/nova-funcionalidade  
    Commit suas mudanças: git commit -m "feat: descrição clara"  
    Push para a branch: git push origin feat/nova-funcionalidade  
    Abra um Pull Request 🚀
    → Siga as Convenções de Commit

📌 Importante: Todas as PRs devem incluir:

    Testes unitários (quando aplicável)
    Atualização da documentação, se necessário
    Link para a história de usuário no backlog (ex: EPICO-3 #12)

📜 Licença

Distribuído sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.
📞 Contato

Equipe de Desenvolvimento EasyCar
📧 dev@easycar.com.br
🔗 github.com/easycar-dev

    “Facilitando mobilidade com tecnologia segura e eficiente.”  

