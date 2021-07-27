Este repositório foi desenvolvido como atividade didática para a matéria Sistemas Embarcados 2021 (EESC-USP).

***
### Contextualização
**Objetivo:** Controlar o acesso de funcionários em grandes obras.

**Premissas e requisitos:**
1. Existem n portões de entrada/saída;
1. Não é possível entrar ou sair duas vezes consecutivas;
1. Os sistemas estão conectados a um único banco de dados.
***
### Desenvolvimento

O projeto se divide em 3 grandes partes:

1. **Banco de Dados** (Docker / MySQL): 
Um container com banco de dados SQl que contém a Tabela de Funcionários, a Tabela de Obras e a Tabela de Pontos do Funcionário. Pode ser usado na nuvem ou em um servidor local. *Observação - Neste trabalho utilizamos o docker para simular um computador, pois o período de testes da ferramenta de banco de dados online FreeSQL expirou antes da conclusão do projeto.*
1. **Computador do Gestor** (Docker / Python / Pandas / SQLA):
	Um container com Python 3.8 e as bibliotecas necessárias para o programa principal de controle das obras e cadastro de funcionários. O computador do gestor tem controle sobre as tabelas do banco de dados, sendo possível visualizar e editar as obras em andamento, funcionários cadastrados, registro de ponto e portão de acesso utilizado.
1. **Sistemas Embarcados** (Docker / Python / Pandas / SQLA):
	Três containers com Python 3.8 e as bibliotecas necessárias para simular o Portão de Entrada 1, o Portão de Entrada 2 e o Portão de Entrada 3. Para cada novo portão, um container é preciso para simular o sistema embarcado.
***
### Informações
	
No arquivo *docker-compose.yml* temos 5 containers mapeados (banco de dados, computador do gestor e 3 portões de acesso) conectados na rede embarcados que usa o driver bridge para a conexão. Para cada portão de acesso novo, um container deve ser configurado neste arquivo, com isso respeitados o requisito número 1.

|Comando | Função|
|---|----|
| docker-compose build | configurar o docker |
| docker-compose up | rodar os containers mapeados |
| docker ps | lista os containers em execução |
| docker exec -it < NOME DO CONTAINER > bash | acessa o container escolhido |
| python filename.py | executa o arquivo python com o programa específico para o container escolhido |

| Nome do Container| Conteúdo | Arquivo Python / Comando|
|---|---|---|
| database | Parte 1 - banco de dados | mysql |
| gestor | Parte 2 - computador do gestor | gestor.py|
| ponto1 | Parte 3 - portão de acesso número 1| registro_pontos.py|
| ponto2 | Parte 3 - portão de acesso número 2| registro_pontos.py|
| ponto3 | Parte 3 - portão de acesso número 3| registro_pontos.py|

***
