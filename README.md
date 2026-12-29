# API de Registro de Veículos com Minimal APIs e JWT

API REST em **.NET 7 com Minimal APIs** para cadastro de veículos e administradores, com autenticação **JWT**, autorização por **perfil** (Adm e Editor), persistência em **MySQL com Entity Framework Core** e testes automatizados com **MSTest**. Projeto desenvolvido em um lab prático da trilha .NET da DIO.

## Tecnologias

- C# / .NET 7 · ASP.NET Core Minimal APIs
- Entity Framework Core 7 + Pomelo (MySQL), com Migrations e seed do administrador
- Autenticação JWT Bearer e autorização por papéis
- Swagger / OpenAPI com suporte ao token JWT
- MSTest, `WebApplicationFactory` (testes de requisição) e mocks de serviço

## Endpoints

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/` | Público | Informações da API e link para o Swagger |
| `POST` | `/administradores/login` | Público | Autentica e devolve o token JWT |
| `GET` | `/administradores?pagina=` | Adm | Lista administradores (paginado) |
| `GET` | `/administradores/{id}` | Adm | Busca um administrador |
| `POST` | `/administradores` | Adm | Cadastra administrador (com validação) |
| `POST` | `/veiculos` | Adm, Editor | Cadastra veículo (com validação) |
| `GET` | `/veiculos?pagina=` | Autenticado | Lista veículos (paginado) |
| `GET` | `/veiculos/{id}` | Adm, Editor | Busca um veículo |
| `PUT` | `/veiculos/{id}` | Adm | Atualiza veículo |
| `DELETE` | `/veiculos/{id}` | Adm | Remove veículo |

**Validações:** nome e marca obrigatórios; ano de fabricação a partir de 1950; e-mail, senha e perfil obrigatórios no cadastro de administrador. Os erros voltam como uma lista de mensagens (`ErrosDeValidacao`).

## Como executar

Pré-requisitos: [.NET 7 SDK](https://dotnet.microsoft.com/download) e MySQL.

1. Ajuste a connection string `MySql` em `Api/appsettings.json` (padrão: `Server=localhost;Database=minimal_api;Uid=root;Pwd=root;`).
2. Crie o banco aplicando as migrations (inclui o administrador inicial):
   ```bash
   dotnet tool install --global dotnet-ef
   dotnet ef database update --project Api
   ```
3. Rode a API:
   ```bash
   dotnet run --project Api
   ```
4. Abra o Swagger em `http://localhost:5004/swagger`.
5. Faça login em `POST /administradores/login` com o administrador do seed:
   ```json
   { "email": "administrador@teste.com", "senha": "123456" }
   ```
   Copie o token, clique em **Authorize** no Swagger e teste as rotas protegidas.

## Testes

```bash
dotnet test
```

- **Entidades:** get/set das propriedades de `Administrador`.
- **Serviços:** salvar e buscar administrador por id, contra o banco `minimal_apitest` (configurado em `Test/appsettings.json`).
- **Requisições:** login via `WebApplicationFactory`, com o serviço de administradores substituído por um mock.

## Estrutura

```
Api/
├── Dominio/
│   ├── DTOs/           LoginDTO, AdministradorDTO, VeiculoDTO
│   ├── Entidades/      Administrador, Veiculo
│   ├── Enuns/          Perfil (Adm, Editor)
│   ├── Interfaces/     IAdministradorServico, IVeiculoServico
│   ├── ModelViews/     Home, AdministradorLogado, ErrosDeValidacao...
│   └── Servicos/       AdministradorServico, VeiculoServico
├── Infraestrutura/Db/  DbContexto (EF Core)
├── Migrations/         Migrations e seed
├── Program.cs
└── Startup.cs          Serviços, JWT, Swagger e endpoints
Test/
├── Domain/             Testes de entidades e serviços
├── Helpers/Setup.cs    WebApplicationFactory
├── Mocks/              AdministradorServicoMock
└── Requests/           Testes de requisição
```

## Próximos passos

- Guardar senhas com hash (hoje o seed usa senha em texto puro, apenas para estudo).
- Mover a chave JWT para variáveis de ambiente / User Secrets.
- Ampliar os testes para os endpoints de veículos.

## Autor

**Renato Lemos** · [LinkedIn](https://www.linkedin.com/in/renato-lemos-limongi/) · [GitHub](https://github.com/limongi1234)
