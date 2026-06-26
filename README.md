# Rust Persistência ORM Diesel

Projeto desenvolvido em Rust utilizando o **Diesel ORM** e **MySQL** para demonstrar operações de persistência de dados (CRUD) em um banco de dados relacional.

## Funcionalidades

O projeto implementa um cadastro simples de clientes, permitindo:

- Criar clientes
- Listar clientes
- Atualizar clientes
- Excluir clientes

Além disso, o projeto demonstra:

- Conexão com MySQL utilizando Diesel
- Migrations para criação do banco de dados
- Organização do projeto em módulos
- Separação entre modelos, repositórios e interface de usuário

## Estrutura do Projeto

```
src/
├── config/
│   ├── cnn.rs              # Conexão com o banco de dados
│   └── mod.rs
│
├── models/
│   ├── cliente.rs          # Modelo Cliente
│   ├── novo_cliente.rs     # Modelo utilizado para inserção
│   └── mod.rs
│
├── repositorios/
│   ├── cliente_repositorio.rs  # Operações CRUD
│   └── mod.rs
│
├── tela/
│   ├── display.rs          # Interface via terminal
│   └── mod.rs
│
├── main.rs                 # Ponto de entrada da aplicação
└── schema.rs               # Schema gerado pelo Diesel

migrations/
└── Histórico das migrations do banco
```

---

# Pré-requisitos

- Rust
- Cargo
- MySQL Server
- Diesel CLI

## Instalação do Diesel CLI

```shell
cargo install diesel_cli --no-default-features --features mysql
```

---

# Configuração

Crie um arquivo `.env` na raiz do projeto contendo a URL de conexão com o banco:

```env
DATABASE_URL=mysql://usuario:senha@localhost/nome_do_banco
```

Exemplo:

```env
DATABASE_URL=mysql://root:123456@localhost/clientes
```

---

# Inicializar o projeto

Criar o banco configurado no `.env`:

```shell
diesel setup
```

---

# Criar uma Migration

```shell
diesel migration generate create_clientes
```

---

# Executar as Migrations

```shell
diesel migration run
```

---

# Reverter a última Migration

```shell
diesel migration revert
```

---

# Executar a aplicação

```shell
cargo run
```

---

# Tecnologias

- Rust
- Diesel ORM
- MySQL
- dotenv

## Configuração do MySQL (Windows)

Caso o Diesel não encontre o cliente MySQL durante a compilação, configure as variáveis de ambiente:

```powershell
$env:MYSQLCLIENT_LIB_DIR="C:\Program Files\MySQL\MySQL Server 8.4\lib"
$env:MYSQLCLIENT_INCLUDE_DIR="C:\Program Files\MySQL\MySQL Server 8.4\include"
$env:MYSQLCLIENT_VERSION="8.4.9"
```

Depois execute:

```shell
cargo build
```