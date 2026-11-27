# VH Burguer

Aplicação web para gerenciamento e apresentação de produtos, categorias e promoções da VH Burguer. O repositório está organizado em um frontend Next.js/React, uma API ASP.NET Core e um script SQL Server para criar e popular o banco. 

> **Importante — arquivos necessários ainda não estão no repositório:** no clone analisado, `UI/vh-burguer/package.json` não existe, então não é possível instalar ou iniciar o frontend com npm. A API também depende das configurações `Jwt:Key`, `Jwt:Issuer` e `Jwt:Audience`, que não estão versionadas. Antes de executar, siga os pré-requisitos abaixo e obtenha/prepare esses arquivos localmente. O `.gitignore` da raiz contém `*.json`, regra que também impede o versionamento do `package.json` e dos arquivos JSON de configuração. 

## Tecnologias

- **Frontend:** Next.js, React e TypeScript (`UI/vh-burguer`)

- **Backend:** ASP.NET Core / .NET 8 (`API/VHBurguer/VHBurguer`)

- **Banco de dados:** Microsoft SQL Server; o contexto da API está configurado para SQL Server LocalDB

- **Testes do backend:** projeto xUnit em `API/VHBurguer/VHBurguer.Tests`

## Pré-requisitos

- Git

- **.NET SDK 8**

- **Node.js e npm**, nas versões compatíveis com o `package.json` do frontend (esse arquivo precisa ser restaurado/adicionado ao repositório antes da instalação)

- **SQL Server LocalDB** no Windows, ou uma instância SQL Server compatível

- SQL Server Management Studio (SSMS) ou outra ferramenta para executar o script SQL


## 1. Clonar o repositório

```bash
git clone https://github.com/guirrs/VH-Burguer.git
cd VH-Burguer
```

## 2. Preparar o banco de dados

1. Inicie uma instância do SQL Server. No Windows, o código do contexto usa por padrão `(localdb )\MSSQLLocalDB`.

1. Abra `Banco/Banco VH Burguer.sql` no SSMS e execute o script. Ele cria o banco `VH_Burguer`, as tabelas, relacionamentos, triggers e alguns dados de exemplo.

1. Confirme que o banco foi criado e que a instância está acessível ao usuário que executará a API.

> O script cria o banco e contém dados iniciais; execute-o em uma instância de desenvolvimento. Se usar outro servidor ou sistema operacional, a conexão `Server=(localdb)\\MSSQLLocalDB` fixada em `API/VHBurguer/VHBurguer/Contexts/VH_BurguerContext.cs` precisa ser adaptada para a sua instância. O `Program.cs` também lê `ConnectionStrings:Default`; mantenha essa configuração coerente com a conexão efetivamente utilizada pelo contexto.

## 3. Configurar e executar a API .NET

A API tem como alvo o **.NET 8**. Como as chaves JWT não são fornecidas no repositório, crie localmente `API/VHBurguer/VHBurguer/appsettings.Development.json` com valores próprios de desenvolvimento:

```json
{
  "ConnectionStrings": {
    "Default": "Server=(localdb)\\MSSQLLocalDB;Database=VH_Burguer;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "SUBSTITUA_POR_UMA_CHAVE_LOCAL_FORTE_COM_PELO_MENOS_32_CARACTERES",
    "Issuer": "VH-Burguer",
    "Audience": "VH-Burguer"
  }
}
```

Use uma chave secreta própria e **não publique nem versione** esse arquivo ou segredos reais. O código de `VH_BurguerContext` atualmente contém a conexão LocalDB diretamente em `OnConfiguring`; por isso, editar somente `ConnectionStrings:Default` não muda essa conexão hardcoded. Para usar outro servidor, ajuste o código do contexto também.

No terminal, a partir da raiz do repositório:

```bash
dotnet restore API/VHBurguer/VHBurguer/VHBurguer.csproj
dotnet run --project API/VHBurguer/VHBurguer/VHBurguer.csproj --urls "https://localhost:7217"
```

A porta `7217` é a usada atualmente pelo cliente HTTP do frontend (`UI/vh-burguer/src/pages/api/api.ts` ). Em ambiente de desenvolvimento, a documentação Swagger deve ficar disponível em:

```
https://localhost:7217/swagger
```

Se o certificado HTTPS de desenvolvimento não estiver instalado, execute `dotnet dev-certs https --trust` e aceite a instalação do certificado conforme solicitado pelo sistema operacional.

### Executar os testes da API

Em outro terminal, na raiz do repositório:

```bash
dotnet test API/VHBurguer/VHBurguer.Tests/VHBurguer.Tests.csproj
```

## 4. Preparar e executar o frontend

O frontend está em `UI/vh-burguer` e o código usa Next.js. **O clone atual não contém ****`package.json`**** nem arquivo de lock do npm**, portanto os comandos npm abaixo só funcionarão depois que o manifesto original do projeto for restaurado/adicionado, com as dependências e scripts corretos. Não há informação suficiente no repositório para determinar com segurança as versões e scripts exatos.

Com o manifesto correto disponível, em um terminal:

```bash
cd UI/vh-burguer
npm install
npm run dev
```

Depois, acesse [http://localhost:3000](http://localhost:3000). Confira no `package.json` quais scripts estão disponíveis; não execute `npm run dev` se o script não estiver definido.

O cliente frontend está configurado para chamar a API em `https://localhost:7217/api/`. Se alterar a porta ou a URL da API, atualize a constante `apiLocal` em `UI/vh-burguer/src/pages/api/api.ts` antes de iniciar o frontend.

## 5. Ordem de inicialização

1. Inicie o SQL Server e crie/popule o banco com o script da seção 2.

1. Configure as chaves JWT localmente e inicie a API .NET na porta `7217`.

1. Restaure o `package.json`/lockfile do frontend e inicie o Next.js na porta `3000`.

1. Abra [http://localhost:3000](http://localhost:3000) no navegador.

## Estrutura do repositório

```
.
├── API/
│   └── VHBurguer/
│       ├── VHBurguer/        # API ASP.NET Core
│       └── VHBurguer.Tests/  # testes automatizados
├── Banco/
│   └── Banco VH Burguer.sql  # criação e dados de exemplo do SQL Server
└── UI/
    └── vh-burguer/           # frontend Next.js
```

## Problemas conhecidos para corrigir no repositório

- Restaurar e versionar o `UI/vh-burguer/package.json` e o lockfile correspondente. Revise a regra global `*.json` em `.gitignore` para permitir os manifestos npm sem passar a versionar arquivos locais que contenham segredos.

- Documentar/fornecer um modelo de configuração da API sem segredos reais. O `appsettings.Development.json` deve permanecer local; as chaves JWT precisam ser criadas por cada ambiente.

- A conexão SQL Server está hardcoded em `VH_BurguerContext.OnConfiguring`; para facilitar a execução em outros ambientes, considere mover a conexão para a configuração e validar `ConnectionStrings:Default`.
