# Sistema de Cadastro de Pacientes

## Descrição Atividade

O objetivo desta atividade é desenvolver um sistema para gerenciamento de pacientes de uma clínica ou consultório médico.

A aplicação deve permitir o cadastro, consulta, atualização e remoção de pacientes, aplicando MVC e boas práticas de programação.


## Objetivos

- Desenvolver uma aplicação utilizando os conceitos aprendidos em aula.
- Implementar operações CRUD (Create, Read, Update e Delete).
- Trabalhar com validações de dados.
- Aplicar organização e padronização de código.
- Utilizar persistência de dados.

## Requisitos Funcionais

### 1. Cadastro de Pacientes

O sistema deve permitir o cadastro de pacientes contendo, no mínimo:

- Nome completo
- CPF
- Data de nascimento
- Sexo
- Telefone
- E-mail
- Endereço

### 2. Consulta de Pacientes

O sistema deve permitir:

- Listar todos os pacientes cadastrados.
- Buscar paciente por nome.
- Buscar paciente por CPF.

### 3. Atualização de Dados

O usuário deve conseguir editar as informações de um paciente já cadastrado.

### 4. Exclusão de Pacientes

O usuário deve conseguir remover um ou mais pacientes do sistema.


## Regras de Negócio

### Obrigatórias

- O CPF deve ser único.
- Nome é obrigatório.
- CPF é obrigatório.
- Data de nascimento é obrigatória.
- Não permitir cadastro com CPF duplicado.
- Não permitir datas futuras para nascimento.
- Validar formato básico de e-mail.
- Validar formato básico de CPF.


## Modelo de Dados

### Paciente

| Campo | Tipo | Obrigatório |
|---------|---------|---------|
| id | Long / Integer | Sim |
| nome | String | Sim |
| cpf | String | Sim |
| dataNascimento | Date | Sim |
| sexo | String | Não |
| telefone | String | Não |
| email | String | Não |
| endereco | String | Não |


## Documentações
Dentro da pasta docs existe uma tela pré construida, com bootstrap, da aplicação que pode ser usada. A tela não está completa e deverá se melhorada de acordo com as especificações.

## O que deve ser entregue

1 -  O sistema funcional

2 - O sistema deve conter:
- O script de criação do banco de dados e tabelas dentro da pasta ``.\docs\db``
- Um readme.md na pasta raiz que deverá ensinar como instalar o sistema.