# Oracle VPD + Application Context + Select AI + APEX

Tutorial prático para Oracle AI Database 26ai / Autonomous Database Serverless. Este roteiro começa do zero e documenta a arquitetura testada. Comandos de criação pressupõem ambiente novo; não os repita em objetos existentes.

## 1. Objetivo e arquitetura

Usuários APEX diferentes consultam a mesma tabela por meio do chatbot Select AI. A aplicação identifica o login, consulta uma tabela de autorizações e inicializa o Application Context na sessão de banco; o VPD restringe os registros independentemente do SQL gerado pela IA.

| Login APEX | Departamento | Registros esperados |
|---|---:|---|
| TIAGO | 10 | ANA, CARLOS |
| MARIA | 20 | BRUNO |
| JOAO | 30 | DIANA |

Fluxo: login APEX → `APEX$SESSION.APP_USER` → `VPD_ADMIN.INICIALIZAR_CTX_APEX` → `APP_CTX.DEPARTAMENTO` → política VPD → `ADMIN.FUNCIONARIOS_VPD` → chatbot.

**Ambiente do laboratório:** Autonomous Database Serverless, Oracle AI Database 26ai (23.26.4.1.0), SQLcl 26.3, APEX workspace `VPD_LAB`, aplicação `BOT_ORACLE`, schema de dados `ADMIN`, schema APEX `VPD_ADMIN`, perfil Select AI `PROFILE_N2SQL`.

## 2. Criar a tabela e inserir os dados (ADMIN)

```sql
CREATE TABLE ADMIN.FUNCIONARIOS_VPD (
    ID NUMBER PRIMARY KEY,
    NOME VARCHAR2(100),
    DEPARTAMENTO NUMBER,
    SALARIO NUMBER
);

INSERT INTO ADMIN.FUNCIONARIOS_VPD VALUES (1, 'ANA', 10, 5000);
INSERT INTO ADMIN.FUNCIONARIOS_VPD VALUES (2, 'BRUNO', 20, 7000);
INSERT INTO ADMIN.FUNCIONARIOS_VPD VALUES (3, 'CARLOS', 10, 6000);
INSERT INTO ADMIN.FUNCIONARIOS_VPD VALUES (4, 'DIANA', 30, 8000);
COMMIT;

SELECT * FROM ADMIN.FUNCIONARIOS_VPD ORDER BY ID;
```

Esperado: quatro linhas, distribuídas pelos departamentos 10, 20 e 30.

## 3. Criar o package que define o contexto (ADMIN)

```sql
CREATE OR REPLACE PACKAGE ADMIN.PKG_APP_CTX AS
    PROCEDURE SET_DEPARTAMENTO(P_DEPARTAMENTO IN VARCHAR2);
END PKG_APP_CTX;
/

CREATE OR REPLACE PACKAGE BODY ADMIN.PKG_APP_CTX AS
    PROCEDURE SET_DEPARTAMENTO(P_DEPARTAMENTO IN VARCHAR2) AS
    BEGIN
        DBMS_SESSION.SET_CONTEXT(
            NAMESPACE => 'APP_CTX',
            ATTRIBUTE => 'DEPARTAMENTO',
            VALUE => P_DEPARTAMENTO
        );
    END SET_DEPARTAMENTO;
END PKG_APP_CTX;
/

CREATE CONTEXT APP_CTX USING ADMIN.PKG_APP_CTX;
```

Teste na mesma sessão:

```sql
BEGIN
    ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO('10');
END;
/
SELECT SYS_CONTEXT('APP_CTX', 'DEPARTAMENTO') AS DEPARTAMENTO FROM DUAL;
```

Esperado: `10`. Contextos locais pertencem à sessão física do Oracle.

**Atenção:** o procedimento aceita um departamento arbitrário. Ele é **somente didático**; não exponha sua execução indiscriminadamente em produção.

## 4. Criar a função e a política VPD (ADMIN)

```sql
CREATE OR REPLACE FUNCTION ADMIN.FN_VPD_FUNCIONARIOS (
    P_SCHEMA IN VARCHAR2,
    P_OBJECT IN VARCHAR2
) RETURN VARCHAR2 AS
BEGIN
    RETURN 'DEPARTAMENTO = SYS_CONTEXT(''APP_CTX'', ''DEPARTAMENTO'')';
END;
/

BEGIN
    DBMS_RLS.ADD_POLICY(
        OBJECT_SCHEMA   => 'ADMIN',
        OBJECT_NAME     => 'FUNCIONARIOS_VPD',
        POLICY_NAME     => 'POL_FUNCIONARIOS',
        FUNCTION_SCHEMA => 'ADMIN',
        POLICY_FUNCTION => 'FN_VPD_FUNCIONARIOS',
        STATEMENT_TYPES => 'SELECT',
        POLICY_TYPE     => DBMS_RLS.STATIC
    );
END;
/
```

Verificação:

```sql
SELECT POLICY_NAME, POLICY_TYPE, SEL, ENABLE
FROM DBA_POLICIES
WHERE OBJECT_OWNER = 'ADMIN' AND OBJECT_NAME = 'FUNCIONARIOS_VPD';
```

A política `STATIC` é apropriada aqui porque o **texto** do predicado não muda: o valor de `SYS_CONTEXT` é consultado durante a execução. O laboratório também testou `DYNAMIC` com sucesso. Se o atributo não estiver inicializado, o predicado compara com `NULL` e não retorna funcionários.

## 5. Validar a política com um usuário de teste

Como `ADMIN`:

```sql
CREATE USER TESTE_VPD IDENTIFIED BY "SubstituaPorSenhaForte";
GRANT CREATE SESSION TO TESTE_VPD;
GRANT SELECT ON ADMIN.FUNCIONARIOS_VPD TO TESTE_VPD;
GRANT EXECUTE ON ADMIN.PKG_APP_CTX TO TESTE_VPD;
```

Conecte-se como `TESTE_VPD` (não conceda `EXEMPT ACCESS POLICY`):

```sql
BEGIN
    ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO('10');
END;
/
SELECT * FROM ADMIN.FUNCIONARIOS_VPD ORDER BY ID;
```

Esperado: ANA e CARLOS. Em seguida:

```sql
BEGIN
    ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO('20');
END;
/
SELECT * FROM ADMIN.FUNCIONARIOS_VPD ORDER BY ID;
```

Esperado: somente BRUNO. Um `EXPLAIN PLAN` com `DBMS_XPLAN.DISPLAY` mostrou o filtro baseado em `SYS_CONTEXT` aplicado pelo Oracle.

## 6. Preparar o schema da aplicação APEX (ADMIN)

```sql
CREATE USER VPD_ADMIN IDENTIFIED BY "SubstituaPorOutraSenhaForte";
GRANT CREATE SESSION TO VPD_ADMIN;
GRANT CREATE TABLE TO VPD_ADMIN;
GRANT CREATE VIEW TO VPD_ADMIN;
GRANT CREATE PROCEDURE TO VPD_ADMIN;
GRANT CREATE SEQUENCE TO VPD_ADMIN;
GRANT CREATE TRIGGER TO VPD_ADMIN;
GRANT SELECT ON ADMIN.FUNCIONARIOS_VPD TO VPD_ADMIN;
GRANT EXECUTE ON ADMIN.PKG_APP_CTX TO VPD_ADMIN;
GRANT EXECUTE ON DBMS_CLOUD_AI TO VPD_ADMIN;
```

Se o usuário já existir, omita `CREATE USER`. **Não conceda `EXEMPT ACCESS POLICY`**. Para o laboratório, o schema deve possuir quota de armazenamento adequada para criar sua tabela; verifique a configuração do ADB caso `CREATE TABLE` falhe.

## 7. Criar o workspace e importar o chatbot APEX

1. Acesse **APEX Administration Services** com a conta administradora.
2. Crie o workspace `VPD_LAB`, associado ao schema existente `VPD_ADMIN`.
3. Entre no workspace e abra **App Builder → Import**.
4. Importe o arquivo `.sql` de exportação da aplicação **Ask Oracle**, usando **Application, Page or Component Export** e Parsing Schema `VPD_ADMIN`.
5. No laboratório, a aplicação ficou denominada `BOT_ORACLE` (Application ID 100).

**Dependência externa:** o arquivo de exportação do chatbot não é gerado por este roteiro; obtenha-o separadamente. A aplicação pode exigir objetos e configurações adicionais conforme a versão.

## 8. Configurar Credential e Select AI Profile

Pelo Database Actions / Data Studio, no contexto do schema `VPD_ADMIN`, configure a credencial de acesso ao OCI Generative AI e o perfil NL2SQL. Não publique chaves ou segredos na Wiki.

Configuração usada no laboratório:

| Atributo | Valor |
|---|---|
| Profile | `PROFILE_N2SQL` |
| Credential | `OCI_GENERATIVE_AI` |
| Provider | `oci` |
| Region | `sa-saopaulo-1` |
| Model | `openai.gpt-6.1-sol` |
| Object List Mode | `all` |

A credencial, o modelo e as permissões OCI dependem da tenancy e da disponibilidade no ambiente. O perfil precisa reconhecer `ADMIN.FUNCIONARIOS_VPD`.

Teste como `VPD_ADMIN` no SQLcl:

```sql
BEGIN
    DBMS_CLOUD_AI.SET_PROFILE('PROFILE_N2SQL');
END;
/

SELECT AI SHOWSQL
Liste os funcionarios da tabela ADMIN.FUNCIONARIOS_VPD;
```

O Select AI gerou com sucesso SQL equivalente a:

```sql
SELECT "f".* FROM "ADMIN"."FUNCIONARIOS_VPD" "f";
```

Para comprovar geração **e execução** com VPD na mesma sessão SQLcl:

```sql
BEGIN
    ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO('10');
END;
/

SELECT AI RUNSQL
Liste os funcionarios da tabela ADMIN.FUNCIONARIOS_VPD;
```

**Resultado observado:** ANA e CARLOS. Esse teste funcionou após o perfil estar ativo na sessão.

## 9. Criar usuários finais do APEX

No workspace `VPD_LAB`, acesse **Workspace Administration → Manage Users and Groups → Create User**. Crie `TIAGO`, `MARIA` e `JOAO` como usuários finais, sem privilégios de desenvolvimento ou administração do workspace. Não são necessários usuários Oracle individuais.

Certifique-se de que a aplicação utiliza um esquema de autenticação que reconheça essas contas APEX.

## 10. Criar a tabela de autorização (VPD_ADMIN)

```sql
CREATE TABLE VPD_ADMIN.USUARIOS_DEPARTAMENTOS (
    USUARIO VARCHAR2(255) PRIMARY KEY,
    DEPARTAMENTO NUMBER NOT NULL
);

INSERT INTO VPD_ADMIN.USUARIOS_DEPARTAMENTOS VALUES ('TIAGO', 10);
INSERT INTO VPD_ADMIN.USUARIOS_DEPARTAMENTOS VALUES ('MARIA', 20);
INSERT INTO VPD_ADMIN.USUARIOS_DEPARTAMENTOS VALUES ('JOAO', 30);
COMMIT;

SELECT * FROM VPD_ADMIN.USUARIOS_DEPARTAMENTOS ORDER BY DEPARTAMENTO;
```

## 11. Criar a inicialização do contexto a partir do login APEX (VPD_ADMIN)

```sql
CREATE OR REPLACE PROCEDURE VPD_ADMIN.INICIALIZAR_CTX_APEX
AUTHID DEFINER
AS
    V_USUARIO VARCHAR2(255);
    V_DEPARTAMENTO NUMBER;
BEGIN
    V_USUARIO := SYS_CONTEXT('APEX$SESSION', 'APP_USER');

    -- Limpa o valor que possa ter permanecido na sessão reutilizada.
    ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO(NULL);

    SELECT DEPARTAMENTO
      INTO V_DEPARTAMENTO
      FROM VPD_ADMIN.USUARIOS_DEPARTAMENTOS
     WHERE UPPER(USUARIO) = UPPER(V_USUARIO);

    ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO(TO_CHAR(V_DEPARTAMENTO));
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO(NULL);
END;
/
```

**Nota:** esta é a procedure utilizada no laboratório. Em produção, trate também erros inesperados com política *fail-closed* e elimine a possibilidade de invocação arbitrária do setter de departamento.

## 12. Ativar a inicialização automática na aplicação

No APEX, abra **App Builder → BOT_ORACLE → Shared Components → Security Attributes → Database Session**. No campo **Initialization PL/SQL Code**, informe:

```sql
BEGIN
    VPD_ADMIN.INICIALIZAR_CTX_APEX;
END;
```

Salve em **Apply Changes**. Esse código prepara o contexto para a requisição APEX, sem depender de valores previamente definidos no SQLcl. Na aplicação, selecione o perfil `PROFILE_N2SQL` e o modo NL2SQL/Database.

## 13. Testes finais no chatbot

Faça logout entre os testes e entre com cada conta APEX. Pergunte:

> Liste os funcionários da tabela ADMIN.FUNCIONARIOS_VPD.

| Usuário | Resultado esperado |
|---|---|
| TIAGO | ANA e CARLOS |
| MARIA | BRUNO |
| JOAO | DIANA |

**Evidência observada:** o chatbot retornou a contagem `1` para a pergunta sobre quantos funcionários havia quando a aplicação estava sendo testada com o usuário `JOAO`, consistente com o departamento 30. Os resultados detalhados de TIAGO e MARIA são testes previstos para validação adicional; não foram apresentados como execuções comprovadas.

Se um usuário não estiver na tabela de autorização, o contexto fica sem departamento e a consulta não deve retornar funcionários.

## 14. Observações de segurança e produção

1. **Não disponibilize `ADMIN.PKG_APP_CTX.SET_DEPARTAMENTO` livremente:** no laboratório ele aceita valores arbitrários. Em produção, proteja a definição do contexto por meio de uma interface confiável que valide a identidade e determine o departamento, e restrinja os privilégios de execução.
2. **Gerencie pooling de sessões:** limpe e inicialize os atributos a cada requisição relevante. Uma sessão física pode ser reutilizada por outro usuário APEX.
3. **Mantenha o mapeamento protegido:** apenas administradores autorizados devem alterar `VPD_ADMIN.USUARIOS_DEPARTAMENTOS`.
4. **Privilégio mínimo:** o schema da aplicação não deve possuir `EXEMPT ACCESS POLICY`, e permissões administrativas de desenvolvimento não devem ser mantidas sem necessidade.
5. **VPD não depende do prompt:** mesmo que o modelo gere `SELECT *`, o Oracle aplica a política à consulta.
6. **Valide o caminho real de execução:** a identidade `APEX$SESSION.APP_USER` deve ser obtida no contexto de uma requisição autenticada; não confunda com a sessão SQLcl.
7. **Este é um laboratório didático, não um modelo pronto para produção:** faça revisão de segurança e testes completos de isolamento entre usuários antes da implantação.

## 15. Resultado

Foram comprovados: criação do Application Context, filtragem VPD por departamento, alteração dinâmica do departamento na mesma sessão, execução de `SELECT AI RUNSQL` com VPD e resposta do chatbot APEX compatível com o departamento do usuário JOAO.

A arquitetura permite evoluir para um único chatbot que atende vários usuários e delega a segurança por linha ao Oracle Database, desde que o mapeamento de identidade e a interface de inicialização sejam protegidos adequadamente.
