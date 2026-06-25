# GBFX Solutions — Integrador Autônomo ERP Winthor ↔ CRM

Solução robusta de integração bidirecional assíncrona desenvolvida para sincronização estrutural de dados e execução de regras de negócio entre o ecossistema PC Sistemas (Winthor) operando em bases Oracle Database (11g / 19c) e plataformas de CRM via Web Service SOAP corporativo.

---

## 📄 Documentação Técnica Oficial

O documento PDF detalhado com diagramas arquiteturais e mapeamento completo de rotinas está disponível para consulta rápida na raiz deste repositório:

📎 **[Abrir Manual de Implantação Técnico (PDF)](./Documentacao%20GBFX.pdf)**

---

## 🏗️ Arquitetura e Pré-requisitos de Infraestrutura

* **Sistema Operacional Hospedeiro:** Windows 10 / Windows Server 2016 / 2019 / 2022 (x64).
* **Framework Base:** .NET Framework 4.7.2 (Runtime).
* **Camada de Dados (BD):** Instâncias Oracle Database 11g (11.2.0.x) ou Oracle Database 19c.
* **Driver de Dados:** Utiliza o componente nativo `Oracle.ManagedDataAccess` (ODP.NET Gerenciado). **Dispensada a necessidade de instalação de Oracle Client/Instant Client no host.**
* **Requisitos de Firewall / Redes:**
  - Liberação de tráfego TCP/IP na porta padrão do listener Oracle (1521).
  - Permissão de conexões de saída HTTP (80) e HTTPS (443) para os endpoints SOAP do CRM parceiro.

---

## 📁 Árvore de Diretórios para Implantação

Para garantir o correto carregamento dinâmico de dependências e a integridade da comunicação entre processos irmãos, a estrutura de arquivos em produção deve seguir rigorosamente o padrão abaixo:

```text
📦 [Diretório de Destino (Ex: D:\GBFX)]
│
├── 📂 Integracao GBFX/
│   ├── ⚙️  GBFX Solutions.exe             # Core Executável do Integrador (Serviço)
│   └── 🔗  Oracle.ManagedDataAccess.dll   # Assemblies ODP.NET Gerenciados
│
└── 📂 Mod01/
    └── ⚙️  GFBX_DescExc.exe               # Módulo Satélite de Desconto Exclusivo
```

> ⚠️ **Aviso de Conformidade e Segurança (LGPD/Compliance):** O arquivo local `config.dat` gerado dinamicamente após a parametrização inicial contém as strings de conexão e credenciais criptografadas do banco de dados do cliente. Ele está estritamente protegido via `.gitignore` e **nunca** deve ser persistido ou compartilhado no repositório.

---

## ⚡ Fluxos Operacionais e Arquitetura de Background (Timers)

O motor do integrador gerencia threads de execução em segundo plano isoladas, orientadas pelos registros dinâmicos mantidos na tabela de controle `GFBX_TIMERS`:

1. **Ciclo de Sincronização de Clientes [Timer: `CLIENTE`]**
   - Varredura periódica de novos registros ou modificações nas tabelas nativas de cadastro de clientes do Winthor.
   - Processamento de payloads assíncronos e envio via SOAP com tratamento nativo de filas.

2. **Ciclo de Sincronização de Vendas [Timer: `VENDAS`]**
   - Captura eventos de faturamento diretamente na tabela de fila estrutural `GFBX_FILA_VENDAS`.
   - Tempo mínimo parametrizado em produção: `60000 ms` (1 minuto).

3. **Ciclo de Atualização de Cidades [Timer: `CIDADE`]**
   - Alinhamento geográfico de divisões de praças e códigos de cidades entre o ERP e o CRM.

4. **Módulo de Desconto Exclusivo [Mod01 — `GFBX_DescExc.exe`]**
   - Aplicação satélite instanciada e monitorada em tempo real pelo Core do integrador.
   - Responsável pelo cálculo, validação e concessão automática de margens de descontos promocionais originadas nas campanhas ativas do CRM.

---

## 🗄️ Esquema de Objetos do Banco de Dados Oracle

O assistente interno acessado através do menu **Configurações > Implantação ("Executar Implantação")** realiza a abordagem de DDL e cria de forma automatizada todas as estruturas proprietárias necessárias no schema ativo do Winthor.

### 🔀 Diferenças de Compilação por Versão do Engine (11g vs 19c)

O integrador detecta a versão da instância de banco de dados e adapta a criação de metadados:

* **Oracle 11g:** Utiliza geradores de sequências tradicionais (`CREATE SEQUENCE`) acoplados a triggers `BEFORE INSERT` para emular colunas de autoincremento.
* **Oracle 19c:** Implementa a cláusula nativa ANSI SQL `GENERATED AS IDENTITY` para otimização de performance e redução de travas em inserções massivas.

### 📋 Dicionário de Dados do Integrador (Tabelas Proprietárias)

#### 🔧 Tabela: `GFBX_TIMERS` — Gerenciamento de Threads

Configuração de execução dos intervalos dos motores assíncronos.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `MÓDULO` | VARCHAR2 | Identificador único da thread (`CLIENTE`, `VENDAS`, `CIDADE`). |
| `TIMER` | NUMBER | Intervalo em milissegundos entre execuções. Mínimo de `60000` para vendas. |

#### 📊 Tabela: `GFBX_FILA_VENDAS` — Fila de Integração de Faturamento

Armazena os identificadores de vendas pendentes capturados via triggers.

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `ID_FILA` | NUMBER | Chave primária (Identity / Sequence dependendo da versão Oracle). |
| `NUMPED` | NUMBER | Número do pedido de venda nativo do Winthor. |
| `STATUS_INTEGRACAO` | VARCHAR2 | Estado do registro: `Pendente`, `Processado`, `Erro`. |

#### 🏢 Tabela: `GFBX_PADRAO_FILIAL` — Mapeamento de Empresas

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `CODFILIAL` | VARCHAR2 | Código da filial no Winthor (**Padrão Alfanumérico VARCHAR2**). |
| `FIERP` | NUMBER | Mapeamento correspondente da organização na API externa. |

#### 📄 Tabela: `GFBX_PADRAO_DOCEMISSAO`

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `DOCEMISSAO` | VARCHAR2 | Tipo de documento de emissão mapeado para integração. |
| `ATIVO` | NUMBER | Flag booleano (`1` = Ativo, `0` = Inativo) para validação interna. |

---

## 🚨 Diagnóstico de Exceções e Resolução de Problemas (Troubleshooting)

O ecossistema mantém logs detalhados de auditoria em `gbfx.log` contendo número do erro, contexto do método invocado e stack trace completo da aplicação.

| Sintoma Identificado | Causa Provável do Incidente | Ação Corretiva Recomendada |
| :--- | :--- | :--- |
| **Clientes não são inseridos no Oracle** | Erro `ORA-01006` — parâmetro sem bind variable no SQL. | Verificar integridade em `DALClient.cs`. Certificar que todo `OracleParameter` possui coluna correspondente mapeada no comando SQL. |
| **Vendas não entram na fila `GFBX_FILA_VENDAS`** | Triggers nativas desabilitadas ou tipo de documento não parametrizado. | Certificar que `GFBX_PADRAO_DOCEMISSAO` possui registro com `ATIVO = 1` e que `GFBX_PADRAO_FILIAL` está com o campo `FIERP` devidamente mapeado. |
| **Threads/Timers não disparam** | Campo `TIMER` configurado com valor nulo, negativo ou zerado. | Ajustar os valores de milissegundos diretamente na tabela `GFBX_TIMERS`. Mínimo recomendado para vendas: `60000`. |
| **Módulo `Mod01` falha ao inicializar** | Executável `GFBX_DescExc.exe` corrompido ou ausente no diretório. | Validar a estrutura de instalação. A pasta `Mod01` precisa estar obrigatoriamente no mesmo nível hierárquico (pasta irmã) do executável principal do integrador. |

