# GUIA COMPLETO DE ADMINISTRAÇÃO DO SISTEMA TASY
## Hospital Pequeno Anjo — Instituto Santa Clara — Itajaí/SC
### Coordenador de T.I.: Gustavo
### Data: Junho/2026

---

## SUMÁRIO

1. [Introdução e Visão Geral do Sistema Tasy](#1-introdução-e-visão-geral-do-sistema-tasy)
2. [Arquitetura Técnica do Tasy Delphi](#2-arquitetura-técnica-do-tasy-delphi)
3. [Primeiros Passos — Acesso Administrativo](#3-primeiros-passos--acesso-administrativo)
4. [Administração de Usuários](#4-administração-de-usuários)
5. [Perfis de Acesso e Permissões](#5-perfis-de-acesso-e-permissões)
6. [Gerenciamento de Leitos](#6-gerenciamento-de-leitos)
7. [Travamentos e Bloqueios](#7-travamentos-e-bloqueios)
8. [Parâmetros do Sistema](#8-parâmetros-do-sistema)
9. [Scripts PL/SQL para Administração](#9-scripts-plsql-para-administração)
10. [Monitoramento e Performance do Banco Oracle](#10-monitoramento-e-performance-do-banco-oracle)
11. [Backup e Recuperação (RMAN)](#11-backup-e-recuperação-rman)
12. [Segurança e LGPD](#12-segurança-e-lgpd)
13. [Problemas Comuns e Soluções](#13-problemas-comuns-e-soluções)
14. [Migração para Tasy HTML5 (EMR)](#14-migração-para-tasy-html5-emr)
15. [Recursos de Treinamento](#15-recursos-de-treinamento)
16. [Checklist do Primeiro Mês](#16-checklist-do-primeiro-mês)

---


## 1. INTRODUÇÃO E VISÃO GERAL DO SISTEMA TASY

### O que é o Tasy?

O **Tasy** é um sistema de Prontuário Eletrônico do Paciente (PEP) e gestão hospitalar desenvolvido pela **Philips Healthcare**. É uma das soluções de informática em saúde mais utilizadas em hospitais brasileiros e na América Latina.

O sistema gerencia tanto dados **clínicos** (prontuário eletrônico, prescrição médica, resultados de exames) quanto dados **administrativos** (faturamento, internações, agendamentos, estoque de farmácia).

### Módulos Principais do Tasy

| Módulo | Função |
|--------|--------|
| **Atendimento/Recepção** | Cadastro de pacientes, agendamentos |
| **Internação** | Admissão, transferência, alta, gestão de leitos |
| **Ambulatório** | Consultas ambulatoriais |
| **Prescrição Médica** | Prescrição eletrônica, aprazamento |
| **Enfermagem** | SAE (Sistematização da Assistência de Enfermagem) |
| **Centro Cirúrgico** | Agendamento cirúrgico, mapa cirúrgico |
| **Farmácia** | Estoque, dispensação, controle de psicotrópicos |
| **Faturamento** | Contas hospitalares, SUS, convênios |
| **Laboratório** | Resultados de exames, integração com equipamentos |
| **Imagem/PACS** | Integração com diagnóstico por imagem |
| **Suprimentos** | Almoxarifado, compras |
| **Financeiro** | Contas a pagar/receber |
| **Administração do Sistema** | Usuários, perfis, parâmetros, auditoria |

### Versões do Tasy

| Versão | Tecnologia | Status |
|--------|-----------|--------|
| **Tasy Delphi** | Client desktop (Borland Delphi) + Oracle DB | Legado (em descontinuação) |
| **Tasy HTML5 (EMR)** | Web (AngularJS/HTML5) + Oracle DB | Versão atual/futura |
| **Tasy Java** | Middleware Java | Componente server-side |

> **Referência:** Oracle Documentation — [Implement Philips Tasy Healthcare System](https://docs.oracle.com/en/solutions/implement-philips-tasy-healthcare-system/)

---


## 2. ARQUITETURA TÉCNICA DO TASY DELPHI

### Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESTAÇÕES DE TRABALHO                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ Tasy.exe │  │ Tasy.exe │  │ Tasy.exe │  │ Tasy.exe │       │
│  │ (Delphi) │  │ (Delphi) │  │ (Delphi) │  │ (Delphi) │       │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │
│       │              │              │              │             │
└───────┼──────────────┼──────────────┼──────────────┼────────────┘
        │              │              │              │
        └──────────────┴──────┬───────┴──────────────┘
                              │
                    ┌─────────▼─────────┐
                    │  REDE LOCAL (LAN)  │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │  SERVIDOR ORACLE   │
                    │  ┌─────────────┐  │
                    │  │ Oracle DB   │  │
                    │  │ (Instance)  │  │
                    │  ├─────────────┤  │
                    │  │ PL/SQL      │  │
                    │  │ Packages    │  │
                    │  │ Procedures  │  │
                    │  │ Functions   │  │
                    │  │ Triggers    │  │
                    │  ├─────────────┤  │
                    │  │ Tablespaces │  │
                    │  │ TASY_DATA   │  │
                    │  │ TASY_INDEX  │  │
                    │  │ TASY_LOB    │  │
                    │  └─────────────┘  │
                    └───────────────────┘
```

### Componentes do Tasy Delphi

| Componente | Descrição |
|-----------|-----------|
| **Tasy.exe** | Executável client Delphi instalado em cada estação |
| **Oracle Client** | Driver de conexão Oracle (TNS) em cada estação |
| **Oracle Database** | Servidor de banco de dados Oracle (11g, 12c, 19c) |
| **PL/SQL** | Regras de negócio armazenadas no banco |
| **Oracle Net (TNS)** | Protocolo de comunicação client-server |
| **tnsnames.ora** | Arquivo de configuração de conexão nas estações |

### Arquivo tnsnames.ora (Exemplo)

```
TASY_PROD =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = srv-oracle-prod)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = TASY)
    )
  )
```

### Requisitos do Servidor Oracle (Referência)

| Recurso | Mínimo | Recomendado |
|---------|--------|-------------|
| **CPU** | 8 cores | 16+ cores |
| **RAM** | 32 GB | 64+ GB |
| **Storage** | 500 GB SSD | 1+ TB SSD NVMe |
| **Oracle Version** | 12c R2 | 19c |
| **SO** | Oracle Linux 7/8, Red Hat 7/8 | Oracle Linux 8 |
| **Rede** | 1 Gbps | 10 Gbps |

---


## 3. PRIMEIROS PASSOS — ACESSO ADMINISTRATIVO

### 3.1 Como Acessar o Tasy Delphi pela Primeira Vez

1. **Localize o ícone do Tasy** na área de trabalho da estação de trabalho (geralmente "Tasy" ou "Philips Tasy")
2. **Execute o Tasy.exe** — será aberta a tela de login
3. **Credenciais de administrador:** Solicite ao responsável anterior ou à equipe Philips:
   - **Usuário:** Geralmente `SYSADM`, `ADMINISTRADOR`, ou um usuário com perfil administrativo
   - **Senha:** A senha padrão DEVE ter sido alterada; caso contrário, solicite reset à Philips
4. **Selecione o estabelecimento:** Se o hospital tiver mais de uma unidade, escolha a correta
5. **Confirme o login**

### 3.2 Navegação Principal do Tasy Delphi

```
┌────────────────────────────────────────────────────┐
│  MENU PRINCIPAL DO TASY                            │
├────────────────────────────────────────────────────┤
│                                                    │
│  📁 Atendimento                                    │
│  📁 Internação                                     │
│  📁 Ambulatório                                    │
│  📁 Prescrição                                     │
│  📁 Enfermagem                                     │
│  📁 Centro Cirúrgico                               │
│  📁 Farmácia                                       │
│  📁 Laboratório                                    │
│  📁 Faturamento                                    │
│  📁 Suprimentos                                    │
│  📁 Financeiro                                     │
│  📁 Relatórios                                     │
│  📁 ADMINISTRAÇÃO DO SISTEMA  ← SEU FOCO          │
│      ├── Cadastro de Usuários                      │
│      ├── Perfil de Acesso                          │
│      ├── Parâmetros do Sistema                     │
│      ├── Log de Auditoria                          │
│      ├── Sessões Ativas                            │
│      ├── Cadastros Auxiliares                      │
│      └── Configurações                             │
│                                                    │
└────────────────────────────────────────────────────┘
```

### 3.3 O que Fazer nos Primeiros Dias

| Dia | Atividade |
|-----|-----------|
| **Dia 1** | Obter credenciais admin; fazer login; navegar pelo sistema; identificar versão |
| **Dia 2** | Mapear infraestrutura (servidores, rede, backup); conhecer a equipe |
| **Dia 3** | Revisar usuários ativos; verificar perfis de acesso existentes |
| **Dia 4** | Verificar rotinas de backup; revisar logs de auditoria |
| **Dia 5** | Documentar customizações; verificar integrações (lab, imagem) |
| **Semana 2** | Contato com Philips; avaliar contrato; status da migração HTML5 |

### 3.4 Verificando a Versão do Tasy

No Tasy Delphi:
```
Menu → Ajuda → Sobre (ou About)
```
Anote:
- Versão do Tasy (ex: 3.06.1803, 4.02, etc.)
- Release/Build number
- Data da última atualização

---


## 4. ADMINISTRAÇÃO DE USUÁRIOS

### 4.1 Acessando o Cadastro de Usuários

```
Menu → Administração do Sistema → Cadastro de Usuários
```

### 4.2 Criando um Novo Usuário (Passo a Passo)

1. Na tela de Cadastro de Usuários, clique em **"Incluir"** (ou ícone +)
2. Preencha os campos:

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Código/Login** | Identificador único | `MARIA.SILVA` |
| **Nome Completo** | Nome do colaborador | `Maria da Silva Santos` |
| **Senha** | Senha temporária | `Mudar@123` |
| **Confirmação de Senha** | Repita a senha | `Mudar@123` |
| **Trocar senha no próximo login** | Marcar SIM | ✓ |
| **E-mail** | E-mail institucional | `maria.silva@hospitalpequenoanjo.com.br` |
| **Estabelecimento** | Unidade hospitalar | Hospital Pequeno Anjo |
| **Setor** | Departamento do colaborador | Enfermagem |
| **Profissão** | Cargo/Profissão | Enfermeira |
| **Conselho** | Número do conselho (se aplicável) | COREN-SC 123456 |
| **Perfil de Acesso** | Grupo de permissões | ENFERMAGEM |
| **Situação** | Status do cadastro | ATIVO |
| **Data de Validade** | Expiração (se temporário) | 31/12/2026 |

3. Clique em **"Salvar"**
4. Verifique se o usuário foi criado consultando a lista

### 4.3 Desativando/Bloqueando um Usuário

```
Cadastro de Usuários → Localizar o usuário → Alterar campo "Situação" para INATIVO
```

**IMPORTANTE:** Nunca EXCLUA um usuário do Tasy — sempre DESATIVE. Os registros de auditoria dependem do histórico do usuário.

### 4.4 Resetando Senhas

```
Cadastro de Usuários → Localizar usuário → Botão "Redefinir Senha"
```

Defina uma senha temporária e marque "Forçar troca no próximo acesso".

### 4.5 Política de Senhas Recomendada

| Parâmetro | Valor Recomendado |
|-----------|-------------------|
| Comprimento mínimo | 8 caracteres |
| Complexidade | Letras + números + caractere especial |
| Expiração | 90 dias |
| Histórico | Não repetir as últimas 5 senhas |
| Bloqueio por tentativas | Após 5 tentativas falhas |
| Tempo de bloqueio | 30 minutos ou desbloqueio manual |

---


## 5. PERFIS DE ACESSO E PERMISSÕES

### 5.1 Conceito de Perfis no Tasy

O Tasy utiliza um modelo hierárquico de permissões baseado em **perfis de acesso** (também chamados de "níveis de acesso"). Cada perfil define quais **funções** (telas/módulos) o usuário pode acessar e quais **ações** pode realizar em cada função.

```
PERFIL DE ACESSO
    │
    ├── Função 1 (Ex: Cadastro de Pacientes)
    │       ├── Consultar: ✓
    │       ├── Incluir: ✓
    │       ├── Alterar: ✓
    │       └── Excluir: ✗
    │
    ├── Função 2 (Ex: Prescrição Médica)
    │       ├── Consultar: ✓
    │       ├── Incluir: ✗
    │       ├── Alterar: ✗
    │       └── Excluir: ✗
    │
    └── Função N...
```

### 5.2 Acessando a Configuração de Perfis

```
Menu → Administração do Sistema → Perfil de Acesso (ou Nível de Acesso)
```

### 5.3 Criando um Novo Perfil

1. Clique em **"Incluir"**
2. Defina o **Nome do Perfil** (ex: `ENFERMAGEM_UTI`, `MEDICO_CIRURGIAO`, `RECEPÇÃO`)
3. Defina a **Descrição**
4. Na aba de **Funções/Permissões:**
   - Marque cada função que o perfil deve acessar
   - Para cada função, defina: Consultar, Incluir, Alterar, Excluir
5. Salve

### 5.4 Perfis Recomendados para Hospital

| Perfil | Módulos Principais | Observação |
|--------|-------------------|------------|
| **ADMINISTRADOR_TI** | Todos | Acesso total ao sistema |
| **MEDICO** | Prescrição, Prontuário, Evolução, Laudos | Acesso clínico |
| **ENFERMAGEM** | SAE, Aprazamento, Evolução, Sinais Vitais | Execução de cuidados |
| **RECEPÇÃO** | Atendimento, Agendamento, Cadastro Pacientes | Front-office |
| **FATURAMENTO** | Contas, Glosas, Tabelas, Relatórios Financeiros | Administrativo |
| **FARMACIA** | Dispensação, Estoque, Compras | Controle de medicamentos |
| **LABORATORIO** | Resultados, Coleta, Integração Equipamentos | Diagnóstico |
| **DIREÇÃO** | Relatórios Gerenciais, Indicadores, Dashboard | Apenas consulta |
| **ESTAGIARIO** | Consulta limitada conforme área | Acesso restrito, sem inclusão |

### 5.5 Boas Práticas de Permissões

1. **Princípio do menor privilégio:** Conceda apenas o necessário para a função
2. **Nunca compartilhe o perfil ADMINISTRADOR** com usuários comuns
3. **Crie perfis específicos** ao invés de genéricos (ex: ENFERMAGEM_UTI vs ENFERMAGEM_GERAL)
4. **Revisão periódica:** A cada 6 meses, revise se os perfis ainda são adequados
5. **Documentação:** Mantenha uma planilha com perfis × funções × ações

> **Referência:** Conforme documentação da Philips Health Informatics Suite, o módulo "System Administration" permite criar perfis diferenciados com permissões configuráveis por função.
> Fonte: [Philips Health Informatics Suite Release 4.02 User Guide](https://device.report/manual/3575805)

---


## 6. GERENCIAMENTO DE LEITOS

### 6.1 Acessando o Módulo de Leitos

```
Menu → Internação → Cadastro de Leitos
(ou)
Menu → Administração do Sistema → Cadastros Auxiliares → Leitos
```

### 6.2 Criando um Novo Leito

1. Na tela de Cadastro de Leitos, clique em **"Incluir"**
2. Preencha:

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Código do Leito** | Identificador único | `UTI-P-001` |
| **Descrição** | Nome descritivo | `UTI Pediátrica - Leito 01` |
| **Unidade de Internação** | Setor/Ala | UTI Pediátrica |
| **Tipo de Acomodação** | Classificação | Isolamento |
| **Tipo de Leito** | Categoria | UTI Tipo II |
| **Convênio** | Se leito privativo | SUS / Particular |
| **Classificação CNES** | Código para alimentação CNES | Conforme DATASUS |
| **Situação** | Status inicial | LIVRE |
| **Ativo** | Se está disponível | SIM |
| **Gênero** | Restrição (se houver) | Ambos / Masculino / Feminino |
| **Faixa Etária** | Restrição (se houver) | Pediátrico (0-12 anos) |
| **Observação** | Notas adicionais | Leito com monitorização multiparamétrica |

3. Salve o registro

### 6.3 Status de Leitos e Transições

```
┌──────────┐     Internação     ┌──────────┐     Alta/Óbito    ┌──────────────┐
│  LIVRE   │ ─────────────────► │ OCUPADO  │ ─────────────────►│ HIGIENIZAÇÃO │
└──────────┘                    └──────────┘                    └──────┬───────┘
     ▲                                                                 │
     │                         Conclusão da limpeza                     │
     └─────────────────────────────────────────────────────────────────┘
     
     ┌──────────┐
     │BLOQUEADO │  ← Manutenção, reforma, interdição sanitária
     └──────────┘
     
     ┌──────────┐
     │RESERVADO │  ← Reservado para cirurgia/transferência
     └──────────┘
```

### 6.4 Mapa de Leitos (Painel de Visualização)

```
Menu → Internação → Mapa de Leitos (ou Painel de Leitos)
```

O mapa de leitos mostra uma visão geral de todos os leitos organizados por unidade/ala com indicação visual (cores) do status de cada leito.

### 6.5 Bloqueando um Leito

Para bloquear um leito (manutenção, limpeza terminal, etc.):
1. Acesse o Cadastro de Leitos
2. Localize o leito desejado
3. Altere a **Situação** para **BLOQUEADO**
4. Preencha o **Motivo do Bloqueio** (obrigatório)
5. Preencha a **Previsão de Liberação** (data estimada)
6. Salve

### 6.6 Relatórios de Ocupação

```
Menu → Internação → Relatórios → Taxa de Ocupação
Menu → Internação → Relatórios → Censo Hospitalar
```

Indicadores importantes:
- **Taxa de Ocupação** = (Pacientes-dia / Leitos-dia) × 100
- **Média de Permanência** = Pacientes-dia / Saídas
- **Taxa de Rotatividade** = Saídas / Nº de Leitos

---


## 7. TRAVAMENTOS E BLOQUEIOS

### 7.1 Tipos de Travamentos no Tasy

| Tipo | Onde Configurar | Finalidade |
|------|----------------|------------|
| **Trava de Competência** | Parâmetros do Sistema | Impede alterações em meses já fechados (faturamento) |
| **Trava de Prontuário** | Parâmetros de Evolução | Após X horas, não permite edição de evoluções |
| **Trava de Prescrição** | Parâmetros de Prescrição | Bloqueia alteração após checagem/aprazamento |
| **Trava de Conta** | Parâmetros de Faturamento | Impede alteração em contas já faturadas |
| **Trava de Módulo** | Perfil de Acesso | Remove acesso a módulos inteiros |
| **Trava por Horário** | Parâmetros do Sistema | Restringe acesso fora do expediente |
| **Bloqueio de Usuário** | Cadastro de Usuários | Bloqueia login por tentativas falhas |
| **Trava de Sessão** | Oracle Database | Lock em registro por sessão concorrente |

### 7.2 Configurando Trava de Competência (Fechamento Mensal)

```
Menu → Administração do Sistema → Parâmetros → Faturamento
```

Parâmetros relevantes:
- **Data de Fechamento:** Define até quando permite alteração (ex: dia 10 do mês seguinte)
- **Competência Atual:** Mês/ano corrente para faturamento
- **Bloquear retroativos:** SIM/NÃO

### 7.3 Configurando Trava de Prontuário

```
Menu → Administração do Sistema → Parâmetros → Prontuário Eletrônico
```

| Parâmetro | Descrição | Valor Sugerido |
|-----------|-----------|----------------|
| Horas para edição de evolução | Tempo máximo para alterar após gravar | 24 horas |
| Horas para edição de prescrição | Tempo após inclusão | 12 horas |
| Permitir exclusão de evolução | Se pode apagar registro clínico | NÃO |
| Exigir justificativa para alteração | Obriga motivo | SIM |

### 7.4 Desbloqueando um Usuário Travado

**Via Tasy:**
```
Menu → Administração do Sistema → Cadastro de Usuários → Localizar → Desbloquear
```

**Via Oracle (se necessário):**
```sql
-- Verificar se a conta Oracle está travada
SELECT username, account_status, lock_date
FROM dba_users
WHERE username = 'USUARIO_TASY';

-- Desbloquear conta Oracle (se aplicável)
ALTER USER USUARIO_TASY ACCOUNT UNLOCK;
```

### 7.5 Liberando Registros Travados (Lock de Sessão)

Quando um usuário reporta que um registro está "travado" por outro usuário:

```sql
-- Identificar sessões com locks
SELECT 
    s.sid,
    s.serial#,
    s.username,
    s.osuser,
    s.machine,
    s.program,
    l.type,
    o.object_name
FROM v$session s
JOIN v$locked_object l ON s.sid = l.session_id
JOIN dba_objects o ON l.object_id = o.object_id
WHERE s.username = 'TASY';

-- Encerrar a sessão que está segurando o lock
ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE;
```

---


## 8. PARÂMETROS DO SISTEMA

### 8.1 O que são Parâmetros do Sistema?

Parâmetros são configurações globais que controlam o comportamento do Tasy em todos os módulos. Alterar um parâmetro pode impactar todo o hospital.

### 8.2 Acessando os Parâmetros

```
Menu → Administração do Sistema → Parâmetros do Sistema
```

### 8.3 Categorias de Parâmetros

| Categoria | Exemplos de Parâmetros |
|-----------|----------------------|
| **Geral** | Nome do hospital, CNPJ, endereço, logo |
| **Atendimento** | Obrigatoriedade de campos no cadastro de pacientes |
| **Internação** | Regras de admissão, alta, transferência |
| **Prescrição** | Alertas de interação medicamentosa, dose máxima |
| **Prontuário** | Tempo para edição, obrigatoriedade de campos |
| **Faturamento** | Competência, tabelas SUS/TUSS, regras de cobrança |
| **Segurança** | Política de senhas, timeout de sessão, auditoria |
| **Impressão** | Impressoras padrão, formato de relatórios |
| **Integração** | URLs de serviços externos, HL7, SOAP |

### 8.4 Parâmetros Críticos de Segurança

| Parâmetro | Descrição | Valor Recomendado |
|-----------|-----------|-------------------|
| Timeout de sessão | Tempo de inatividade antes de desconectar | 30 minutos |
| Tentativas de login | Nº máximo antes de bloquear | 5 |
| Tempo de bloqueio | Minutos de bloqueio após tentativas | 30 minutos |
| Registrar log de acesso | Gravar toda operação no log | SIM |
| Exigir senha forte | Complexidade de senha | SIM |
| Validade da senha | Dias até expirar | 90 dias |

### 8.5 ALERTA IMPORTANTE

> ⚠️ **NUNCA altere parâmetros do sistema em produção sem:**
> 1. Documentar o valor atual (antes)
> 2. Entender o impacto da mudança
> 3. Testar em homologação primeiro (se disponível)
> 4. Comunicar os setores afetados
> 5. Ter um plano de rollback

---


## 9. SCRIPTS PL/SQL PARA ADMINISTRAÇÃO

### 9.1 Conectando ao Banco Oracle

**Via SQL*Plus (linha de comando):**
```bash
sqlplus TASY/senha@TASY_PROD
```

**Via SQL Developer (interface gráfica — recomendado):**
- Baixe o Oracle SQL Developer
- Configure a conexão: Host, Porta (1521), Service Name, Usuário, Senha

### 9.2 Scripts de Consulta — Usuários do Tasy

```sql
-- ============================================================
-- CONSULTAR TODOS OS USUÁRIOS ATIVOS DO TASY
-- ============================================================
SELECT 
    cd_usuario,
    nm_usuario,
    ds_email,
    ie_situacao,
    dt_criacao,
    dt_ultimo_acesso,
    nm_perfil_acesso
FROM usuario_tasy
WHERE ie_situacao = 'A'  -- A = Ativo
ORDER BY nm_usuario;

-- ============================================================
-- CONSULTAR USUÁRIOS QUE NUNCA ACESSARAM O SISTEMA
-- ============================================================
SELECT 
    cd_usuario,
    nm_usuario,
    dt_criacao
FROM usuario_tasy
WHERE dt_ultimo_acesso IS NULL
  AND ie_situacao = 'A'
ORDER BY dt_criacao;

-- ============================================================
-- CONSULTAR USUÁRIOS BLOQUEADOS
-- ============================================================
SELECT 
    cd_usuario,
    nm_usuario,
    dt_bloqueio,
    nr_tentativas_falhas,
    ds_motivo_bloqueio
FROM usuario_tasy
WHERE ie_situacao = 'B'  -- B = Bloqueado
ORDER BY dt_bloqueio DESC;

-- ============================================================
-- CONSULTAR ÚLTIMO ACESSO DE CADA USUÁRIO
-- ============================================================
SELECT 
    u.cd_usuario,
    u.nm_usuario,
    u.dt_ultimo_acesso,
    ROUND(SYSDATE - u.dt_ultimo_acesso) AS dias_sem_acesso
FROM usuario_tasy u
WHERE u.ie_situacao = 'A'
ORDER BY dias_sem_acesso DESC;
```

### 9.3 Scripts de Consulta — Perfis e Permissões

```sql
-- ============================================================
-- LISTAR TODOS OS PERFIS DE ACESSO
-- ============================================================
SELECT 
    cd_perfil,
    nm_perfil,
    ds_perfil,
    ie_situacao,
    qt_usuarios_vinculados
FROM perfil_acesso
ORDER BY nm_perfil;

-- ============================================================
-- CONSULTAR PERMISSÕES DE UM PERFIL ESPECÍFICO
-- ============================================================
SELECT 
    p.nm_perfil,
    f.nm_funcao,
    pf.ie_consultar,
    pf.ie_incluir,
    pf.ie_alterar,
    pf.ie_excluir
FROM perfil_funcao pf
JOIN perfil_acesso p ON p.cd_perfil = pf.cd_perfil
JOIN funcao_sistema f ON f.cd_funcao = pf.cd_funcao
WHERE p.nm_perfil = 'ENFERMAGEM'
ORDER BY f.nm_funcao;

-- ============================================================
-- CONSULTAR QUAIS USUÁRIOS POSSUEM UM DETERMINADO PERFIL
-- ============================================================
SELECT 
    u.cd_usuario,
    u.nm_usuario,
    p.nm_perfil,
    u.ie_situacao
FROM usuario_tasy u
JOIN perfil_acesso p ON p.cd_perfil = u.cd_perfil
WHERE p.nm_perfil = 'ADMINISTRADOR_TI'
ORDER BY u.nm_usuario;
```

### 9.4 Scripts de Consulta — Leitos

```sql
-- ============================================================
-- CONSULTAR TODOS OS LEITOS E SEUS STATUS
-- ============================================================
SELECT 
    l.cd_leito,
    l.ds_leito,
    u.nm_unidade_internacao,
    l.ie_situacao,
    CASE l.ie_situacao
        WHEN 'L' THEN 'LIVRE'
        WHEN 'O' THEN 'OCUPADO'
        WHEN 'B' THEN 'BLOQUEADO'
        WHEN 'R' THEN 'RESERVADO'
        WHEN 'H' THEN 'HIGIENIZAÇÃO'
        WHEN 'M' THEN 'MANUTENÇÃO'
        ELSE 'OUTRO'
    END AS status_descricao,
    l.ie_ativo
FROM leito l
JOIN unidade_internacao u ON u.cd_unidade_internacao = l.cd_unidade_internacao
ORDER BY u.nm_unidade_internacao, l.cd_leito;

-- ============================================================
-- TAXA DE OCUPAÇÃO POR UNIDADE
-- ============================================================
SELECT 
    u.nm_unidade_internacao,
    COUNT(*) AS total_leitos,
    SUM(CASE WHEN l.ie_situacao = 'O' THEN 1 ELSE 0 END) AS ocupados,
    SUM(CASE WHEN l.ie_situacao = 'L' THEN 1 ELSE 0 END) AS livres,
    SUM(CASE WHEN l.ie_situacao = 'B' THEN 1 ELSE 0 END) AS bloqueados,
    ROUND(SUM(CASE WHEN l.ie_situacao = 'O' THEN 1 ELSE 0 END) * 100.0 / 
          NULLIF(COUNT(*), 0), 2) AS taxa_ocupacao_pct
FROM leito l
JOIN unidade_internacao u ON u.cd_unidade_internacao = l.cd_unidade_internacao
WHERE l.ie_ativo = 'S'
GROUP BY u.nm_unidade_internacao
ORDER BY taxa_ocupacao_pct DESC;

-- ============================================================
-- LEITOS BLOQUEADOS HÁ MAIS DE 7 DIAS
-- ============================================================
SELECT 
    l.cd_leito,
    l.ds_leito,
    u.nm_unidade_internacao,
    l.dt_bloqueio,
    ROUND(SYSDATE - l.dt_bloqueio) AS dias_bloqueado,
    l.ds_motivo_bloqueio
FROM leito l
JOIN unidade_internacao u ON u.cd_unidade_internacao = l.cd_unidade_internacao
WHERE l.ie_situacao = 'B'
  AND (SYSDATE - l.dt_bloqueio) > 7
ORDER BY dias_bloqueado DESC;
```

### 9.5 Scripts de Consulta — Sessões Ativas e Performance

```sql
-- ============================================================
-- SESSÕES ATIVAS DO TASY NO BANCO ORACLE
-- ============================================================
SELECT 
    s.sid,
    s.serial#,
    s.username,
    s.osuser,
    s.machine,
    s.program,
    s.status,
    s.logon_time,
    s.last_call_et AS segundos_inativo,
    s.sql_id
FROM v$session s
WHERE s.username = 'TASY'
  AND s.status = 'ACTIVE'
ORDER BY s.logon_time;

-- ============================================================
-- TOTAL DE SESSÕES POR MÁQUINA (ESTAÇÃO)
-- ============================================================
SELECT 
    s.machine,
    COUNT(*) AS total_sessoes,
    SUM(CASE WHEN s.status = 'ACTIVE' THEN 1 ELSE 0 END) AS ativas,
    SUM(CASE WHEN s.status = 'INACTIVE' THEN 1 ELSE 0 END) AS inativas
FROM v$session s
WHERE s.username = 'TASY'
GROUP BY s.machine
ORDER BY total_sessoes DESC;

-- ============================================================
-- SESSÕES INATIVAS HÁ MAIS DE 4 HORAS (CANDIDATAS A KILL)
-- ============================================================
SELECT 
    s.sid,
    s.serial#,
    s.username,
    s.machine,
    s.osuser,
    ROUND(s.last_call_et / 3600, 2) AS horas_inativo,
    s.logon_time
FROM v$session s
WHERE s.username = 'TASY'
  AND s.status = 'INACTIVE'
  AND s.last_call_et > 14400  -- 4 horas em segundos
ORDER BY s.last_call_et DESC;

-- ============================================================
-- ENCERRAR SESSÃO ESPECÍFICA (USE COM CUIDADO!)
-- ============================================================
-- ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE;
-- Exemplo:
-- ALTER SYSTEM KILL SESSION '125,48721' IMMEDIATE;
```

### 9.6 Scripts de Consulta — Auditoria e Log

```sql
-- ============================================================
-- CONSULTAR LOG DE ACESSO (ÚLTIMAS 24 HORAS)
-- ============================================================
SELECT 
    l.cd_usuario,
    u.nm_usuario,
    l.dt_acesso,
    l.ds_acao,
    l.nm_funcao,
    l.ds_ip_origem,
    l.nm_maquina
FROM log_acesso_tasy l
JOIN usuario_tasy u ON u.cd_usuario = l.cd_usuario
WHERE l.dt_acesso >= SYSDATE - 1
ORDER BY l.dt_acesso DESC;

-- ============================================================
-- CONSULTAR TENTATIVAS DE LOGIN FALHAS
-- ============================================================
SELECT 
    l.cd_usuario,
    l.dt_tentativa,
    l.ds_ip_origem,
    l.nm_maquina,
    l.ds_motivo_falha
FROM log_login_falha l
WHERE l.dt_tentativa >= SYSDATE - 7
ORDER BY l.dt_tentativa DESC;

-- ============================================================
-- CONSULTAR ALTERAÇÕES EM REGISTROS CRÍTICOS
-- ============================================================
SELECT 
    a.cd_usuario,
    u.nm_usuario,
    a.nm_tabela,
    a.ds_operacao,  -- INSERT, UPDATE, DELETE
    a.dt_operacao,
    a.ds_campo_alterado,
    a.ds_valor_anterior,
    a.ds_valor_novo
FROM auditoria_tasy a
JOIN usuario_tasy u ON u.cd_usuario = a.cd_usuario
WHERE a.dt_operacao >= SYSDATE - 30
  AND a.nm_tabela IN ('PACIENTE', 'PRESCRICAO', 'EVOLUCAO')
ORDER BY a.dt_operacao DESC;
```

### 9.7 Scripts de Manutenção — Limpeza e Otimização

```sql
-- ============================================================
-- VERIFICAR TAMANHO DAS TABLESPACES DO TASY
-- ============================================================
SELECT 
    df.tablespace_name,
    ROUND(df.bytes / 1024 / 1024 / 1024, 2) AS tamanho_gb,
    ROUND((df.bytes - NVL(fs.bytes, 0)) / 1024 / 1024 / 1024, 2) AS usado_gb,
    ROUND(NVL(fs.bytes, 0) / 1024 / 1024 / 1024, 2) AS livre_gb,
    ROUND((df.bytes - NVL(fs.bytes, 0)) * 100 / df.bytes, 2) AS pct_usado
FROM (
    SELECT tablespace_name, SUM(bytes) AS bytes
    FROM dba_data_files
    GROUP BY tablespace_name
) df
LEFT JOIN (
    SELECT tablespace_name, SUM(bytes) AS bytes
    FROM dba_free_space
    GROUP BY tablespace_name
) fs ON df.tablespace_name = fs.tablespace_name
WHERE df.tablespace_name LIKE '%TASY%'
ORDER BY pct_usado DESC;

-- ============================================================
-- VERIFICAR OBJETOS INVÁLIDOS NO SCHEMA TASY
-- ============================================================
SELECT 
    object_type,
    object_name,
    status
FROM dba_objects
WHERE owner = 'TASY'
  AND status = 'INVALID'
ORDER BY object_type, object_name;

-- ============================================================
-- RECOMPILAR OBJETOS INVÁLIDOS
-- ============================================================
-- Para cada objeto inválido, execute:
-- ALTER PROCEDURE TASY.nome_procedure COMPILE;
-- ALTER FUNCTION TASY.nome_function COMPILE;
-- ALTER PACKAGE TASY.nome_package COMPILE;
-- ALTER PACKAGE BODY TASY.nome_package COMPILE BODY;

-- Ou use o script utilitário da Oracle:
-- @?/rdbms/admin/utlrp.sql

-- ============================================================
-- COLETAR ESTATÍSTICAS PARA OTIMIZAR PERFORMANCE
-- ============================================================
BEGIN
    DBMS_STATS.GATHER_SCHEMA_STATS(
        ownname => 'TASY',
        estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
        method_opt => 'FOR ALL COLUMNS SIZE AUTO',
        cascade => TRUE,
        degree => 4
    );
END;
/
```

### 9.8 Script para Gerar Relatório de Usuários (Exportar)

```sql
-- ============================================================
-- RELATÓRIO COMPLETO DE USUÁRIOS PARA AUDITORIA
-- ============================================================
SET LINESIZE 200
SET PAGESIZE 5000
SPOOL /tmp/relatorio_usuarios_tasy.csv

SELECT 
    u.cd_usuario || ';' ||
    u.nm_usuario || ';' ||
    p.nm_perfil || ';' ||
    u.ds_email || ';' ||
    CASE u.ie_situacao
        WHEN 'A' THEN 'ATIVO'
        WHEN 'I' THEN 'INATIVO'
        WHEN 'B' THEN 'BLOQUEADO'
    END || ';' ||
    TO_CHAR(u.dt_criacao, 'DD/MM/YYYY') || ';' ||
    TO_CHAR(u.dt_ultimo_acesso, 'DD/MM/YYYY HH24:MI') AS linha
FROM usuario_tasy u
LEFT JOIN perfil_acesso p ON p.cd_perfil = u.cd_perfil
ORDER BY u.nm_usuario;

SPOOL OFF
```

---


## 10. MONITORAMENTO E PERFORMANCE DO BANCO ORACLE

### 10.1 Ferramentas de Monitoramento

| Ferramenta | Descrição | Acesso |
|-----------|-----------|--------|
| **Oracle Enterprise Manager (OEM)** | Interface web de gerenciamento | https://servidor:1158/em |
| **SQL Developer** | IDE para consultas e administração | Instalação local |
| **AWR (Automatic Workload Repository)** | Relatórios de performance | Via SQL ou OEM |
| **ADDM (Automatic Database Diagnostic Monitor)** | Diagnóstico automático | Via OEM |
| **V$SESSION** | Visão dinâmica de sessões | SQL*Plus / SQL Developer |

### 10.2 Queries de Monitoramento Diário

```sql
-- ============================================================
-- VERIFICAR STATUS GERAL DO BANCO
-- ============================================================
SELECT 
    instance_name,
    host_name,
    version,
    status,
    database_status,
    startup_time
FROM v$instance;

-- ============================================================
-- VERIFICAR ESPAÇO EM DISCO (TABLESPACES)
-- ============================================================
SELECT 
    tablespace_name,
    ROUND(SUM(bytes) / 1024 / 1024 / 1024, 2) AS total_gb,
    ROUND(SUM(bytes - NVL(free_bytes, 0)) / 1024 / 1024 / 1024, 2) AS usado_gb,
    ROUND(SUM(NVL(free_bytes, 0)) / 1024 / 1024 / 1024, 2) AS livre_gb,
    ROUND((SUM(bytes) - SUM(NVL(free_bytes, 0))) * 100 / SUM(bytes), 1) AS pct_usado
FROM (
    SELECT 
        d.tablespace_name,
        d.bytes,
        f.free_bytes
    FROM dba_data_files d
    LEFT JOIN (
        SELECT tablespace_name, file_id, SUM(bytes) AS free_bytes
        FROM dba_free_space
        GROUP BY tablespace_name, file_id
    ) f ON d.tablespace_name = f.tablespace_name AND d.file_id = f.file_id
)
GROUP BY tablespace_name
HAVING ROUND((SUM(bytes) - SUM(NVL(free_bytes, 0))) * 100 / SUM(bytes), 1) > 80
ORDER BY pct_usado DESC;

-- ============================================================
-- VERIFICAR SESSÕES QUE CONSOMEM MAIS CPU
-- ============================================================
SELECT 
    s.sid,
    s.serial#,
    s.username,
    s.machine,
    sq.sql_text,
    st.value AS cpu_centiseconds
FROM v$session s
JOIN v$sesstat st ON s.sid = st.sid
JOIN v$statname sn ON st.statistic# = sn.statistic#
LEFT JOIN v$sql sq ON s.sql_id = sq.sql_id AND s.sql_child_number = sq.child_number
WHERE sn.name = 'CPU used by this session'
  AND s.username = 'TASY'
  AND s.status = 'ACTIVE'
ORDER BY st.value DESC
FETCH FIRST 10 ROWS ONLY;

-- ============================================================
-- VERIFICAR WAIT EVENTS (GARGALOS)
-- ============================================================
SELECT 
    event,
    total_waits,
    ROUND(time_waited / 100, 2) AS time_waited_sec,
    ROUND(average_wait / 100, 4) AS avg_wait_sec
FROM v$system_event
WHERE wait_class != 'Idle'
ORDER BY time_waited DESC
FETCH FIRST 15 ROWS ONLY;

-- ============================================================
-- QUERIES MAIS LENTAS (TOP SQL)
-- ============================================================
SELECT 
    sql_id,
    executions,
    ROUND(elapsed_time / 1000000, 2) AS elapsed_sec,
    ROUND(elapsed_time / NULLIF(executions, 0) / 1000000, 4) AS avg_elapsed_sec,
    ROUND(buffer_gets / NULLIF(executions, 0)) AS avg_buffer_gets,
    SUBSTR(sql_text, 1, 100) AS sql_resumo
FROM v$sql
WHERE parsing_schema_name = 'TASY'
  AND executions > 0
ORDER BY elapsed_time DESC
FETCH FIRST 20 ROWS ONLY;
```

### 10.3 Alertas que Você Deve Monitorar

| Alerta | Threshold | Ação |
|--------|-----------|------|
| Tablespace > 85% | CRÍTICO | Expandir datafile ou adicionar novo |
| Sessões > 80% do máximo | AVISO | Verificar sessions órfãs |
| CPU do servidor > 90% | AVISO | Identificar queries pesadas |
| Archive logs acumulando | CRÍTICO | Verificar backup/purge |
| Objetos inválidos | AVISO | Recompilar |
| Locks por mais de 30 min | AVISO | Investigar e liberar |

### 10.4 Script de Health Check Diário

```sql
-- ============================================================
-- HEALTH CHECK DIÁRIO DO BANCO TASY
-- Execute este script toda manhã para verificar a saúde do banco
-- ============================================================

SET SERVEROUTPUT ON
SET LINESIZE 120

DECLARE
    v_status VARCHAR2(50);
    v_sessions NUMBER;
    v_max_sessions NUMBER;
    v_invalid_objects NUMBER;
    v_failed_logins NUMBER;
BEGIN
    -- Status do banco
    SELECT status INTO v_status FROM v$instance;
    DBMS_OUTPUT.PUT_LINE('=== HEALTH CHECK TASY - ' || TO_CHAR(SYSDATE, 'DD/MM/YYYY HH24:MI') || ' ===');
    DBMS_OUTPUT.PUT_LINE('Status do Banco: ' || v_status);
    
    -- Sessões ativas
    SELECT COUNT(*) INTO v_sessions FROM v$session WHERE username = 'TASY';
    DBMS_OUTPUT.PUT_LINE('Sessões Tasy Ativas: ' || v_sessions);
    
    -- Objetos inválidos
    SELECT COUNT(*) INTO v_invalid_objects 
    FROM dba_objects WHERE owner = 'TASY' AND status = 'INVALID';
    DBMS_OUTPUT.PUT_LINE('Objetos Inválidos: ' || v_invalid_objects);
    
    -- Logins falhos nas últimas 24h
    SELECT COUNT(*) INTO v_failed_logins
    FROM log_login_falha WHERE dt_tentativa >= SYSDATE - 1;
    DBMS_OUTPUT.PUT_LINE('Logins Falhos (24h): ' || v_failed_logins);
    
    -- Alertas
    IF v_invalid_objects > 0 THEN
        DBMS_OUTPUT.PUT_LINE('⚠️ ALERTA: Existem objetos inválidos! Verifique e recompile.');
    END IF;
    IF v_failed_logins > 20 THEN
        DBMS_OUTPUT.PUT_LINE('⚠️ ALERTA: Muitos logins falhos! Possível tentativa de acesso indevido.');
    END IF;
    
    DBMS_OUTPUT.PUT_LINE('=== FIM DO HEALTH CHECK ===');
END;
/
```

---


## 11. BACKUP E RECUPERAÇÃO (RMAN)

### 11.1 Importância do Backup no Contexto Hospitalar

O banco de dados do Tasy contém **prontuários eletrônicos**, dados protegidos pela LGPD e pelo CFM. A perda desses dados pode ter consequências legais e clínicas gravíssimas.

### 11.2 Estratégia de Backup Recomendada

| Tipo | Frequência | Retenção | Método |
|------|-----------|----------|--------|
| **Full Backup (Level 0)** | Semanal (domingo) | 30 dias | RMAN Incremental Level 0 |
| **Incremental (Level 1)** | Diário | 7 dias | RMAN Incremental Level 1 |
| **Archive Logs** | Contínuo | 7 dias | RMAN + cópia para storage |
| **Export lógico (Data Pump)** | Semanal | 60 dias | expdp schema TASY |
| **Backup off-site** | Semanal | 90 dias | Cópia para site remoto/cloud |

### 11.3 Script RMAN — Backup Incremental Diário

```bash
#!/bin/bash
# ============================================================
# SCRIPT DE BACKUP DIÁRIO DO TASY (RMAN)
# Executar via crontab todos os dias às 01:00
# ============================================================

export ORACLE_HOME=/u01/app/oracle/product/19c/dbhome_1
export ORACLE_SID=TASY
export PATH=$ORACLE_HOME/bin:$PATH

BACKUP_DIR=/backup/tasy/daily
LOG_DIR=/backup/tasy/logs
DATE=$(date +%Y%m%d_%H%M)

# Criar diretório se não existir
mkdir -p $BACKUP_DIR
mkdir -p $LOG_DIR

# Executar RMAN
rman target / log=$LOG_DIR/backup_daily_$DATE.log << EOF
RUN {
    CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
    CONFIGURE CONTROLFILE AUTOBACKUP ON;
    CONFIGURE DEVICE TYPE DISK PARALLELISM 4;
    
    -- Backup incremental level 1 (diferencial)
    BACKUP INCREMENTAL LEVEL 1
        DATABASE
        FORMAT '$BACKUP_DIR/inc1_%d_%T_%s_%p.bkp'
        TAG 'DAILY_INC1';
    
    -- Backup dos archive logs
    BACKUP ARCHIVELOG ALL
        FORMAT '$BACKUP_DIR/arch_%d_%T_%s_%p.bkp'
        TAG 'DAILY_ARCH'
        DELETE INPUT;
    
    -- Backup do controlfile e spfile
    BACKUP CURRENT CONTROLFILE
        FORMAT '$BACKUP_DIR/ctrl_%d_%T_%s_%p.bkp';
    BACKUP SPFILE
        FORMAT '$BACKUP_DIR/spfile_%d_%T_%s_%p.bkp';
    
    -- Limpar backups obsoletos
    DELETE NOPROMPT OBSOLETE;
    
    -- Verificar integridade
    CROSSCHECK BACKUP;
    CROSSCHECK ARCHIVELOG ALL;
}
EXIT;
EOF

# Verificar se backup foi bem sucedido
if [ $? -eq 0 ]; then
    echo "$DATE - Backup diário concluído com sucesso" >> $LOG_DIR/backup_status.log
else
    echo "$DATE - ERRO no backup diário!" >> $LOG_DIR/backup_status.log
    # Enviar alerta por email
    echo "ALERTA: Falha no backup diário do Tasy" | mail -s "ALERTA BACKUP TASY" ti@hospitalpequenoanjo.com.br
fi
```

### 11.4 Script RMAN — Backup Full Semanal

```bash
#!/bin/bash
# ============================================================
# SCRIPT DE BACKUP FULL SEMANAL DO TASY (RMAN)
# Executar via crontab todo domingo às 00:00
# ============================================================

export ORACLE_HOME=/u01/app/oracle/product/19c/dbhome_1
export ORACLE_SID=TASY
export PATH=$ORACLE_HOME/bin:$PATH

BACKUP_DIR=/backup/tasy/weekly
LOG_DIR=/backup/tasy/logs
DATE=$(date +%Y%m%d_%H%M)

mkdir -p $BACKUP_DIR
mkdir -p $LOG_DIR

rman target / log=$LOG_DIR/backup_weekly_$DATE.log << EOF
RUN {
    CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 30 DAYS;
    CONFIGURE CONTROLFILE AUTOBACKUP ON;
    CONFIGURE DEVICE TYPE DISK PARALLELISM 4;
    CONFIGURE BACKUP OPTIMIZATION ON;
    
    -- Backup full (level 0)
    BACKUP INCREMENTAL LEVEL 0
        DATABASE
        FORMAT '$BACKUP_DIR/full_%d_%T_%s_%p.bkp'
        TAG 'WEEKLY_FULL';
    
    -- Backup de todos os archive logs
    BACKUP ARCHIVELOG ALL
        FORMAT '$BACKUP_DIR/arch_%d_%T_%s_%p.bkp'
        TAG 'WEEKLY_ARCH'
        DELETE INPUT;
    
    -- Controlfile e spfile
    BACKUP CURRENT CONTROLFILE
        FORMAT '$BACKUP_DIR/ctrl_%d_%T_%s_%p.bkp';
    BACKUP SPFILE
        FORMAT '$BACKUP_DIR/spfile_%d_%T_%s_%p.bkp';
    
    -- Validar o backup
    RESTORE DATABASE VALIDATE;
    
    -- Limpar obsoletos
    DELETE NOPROMPT OBSOLETE;
}
EXIT;
EOF

echo "$DATE - Backup semanal concluído" >> $LOG_DIR/backup_status.log
```

### 11.5 Crontab para Agendar Backups

```bash
# Editar crontab: crontab -e (como usuário oracle)
# Backup diário incremental - todos os dias às 01:00 (exceto domingo)
0 1 * * 1-6 /backup/scripts/backup_tasy_daily.sh

# Backup full semanal - domingos às 00:00
0 0 * * 0 /backup/scripts/backup_tasy_weekly.sh

# Verificação de espaço em disco - diariamente às 06:00
0 6 * * * /backup/scripts/check_disk_space.sh
```

### 11.6 Data Pump Export (Backup Lógico Complementar)

```bash
#!/bin/bash
# Export lógico do schema TASY via Data Pump
export ORACLE_HOME=/u01/app/oracle/product/19c/dbhome_1
export ORACLE_SID=TASY
DATE=$(date +%Y%m%d)

expdp SYSTEM/senha@TASY_PROD \
    SCHEMAS=TASY \
    DIRECTORY=BACKUP_DIR \
    DUMPFILE=tasy_export_$DATE.dmp \
    LOGFILE=tasy_export_$DATE.log \
    COMPRESSION=ALL \
    PARALLEL=4
```

### 11.7 Verificação de Backup (Executar Semanalmente)

```sql
-- Verificar backups disponíveis
LIST BACKUP SUMMARY;

-- Verificar se é possível restaurar para um ponto específico
RESTORE DATABASE VALIDATE;

-- Verificar integridade física dos backups
VALIDATE BACKUPSET <backup_set_number>;
```

---


## 12. SEGURANÇA E LGPD

### 12.1 LGPD e Dados de Saúde

A **Lei Geral de Proteção de Dados (LGPD - Lei 13.709/2018)** classifica dados de saúde como **dados sensíveis**, exigindo proteção redobrada. Como coordenador de TI de um hospital, você é corresponsável pelo cumprimento da LGPD.

### 12.2 Dados Sensíveis no Tasy

| Tipo de Dado | Exemplos | Classificação LGPD |
|-------------|----------|-------------------|
| **Prontuário médico** | Diagnósticos, prescrições, evoluções | Dado sensível de saúde |
| **Dados pessoais** | CPF, RG, endereço, telefone | Dado pessoal |
| **Dados genéticos** | Exames genéticos | Dado sensível |
| **Biometria** | Impressão digital (se usado) | Dado sensível |
| **Dados financeiros** | Cartão, convênio | Dado pessoal |

### 12.3 Medidas de Segurança Obrigatórias

| Medida | Implementação no Tasy |
|--------|----------------------|
| **Controle de acesso** | Perfis de acesso com menor privilégio |
| **Rastreabilidade** | Log de auditoria ativo para todas as operações |
| **Criptografia** | SSL/TLS na comunicação; criptografia de banco |
| **Política de senhas** | Senhas fortes, expiração, bloqueio |
| **Backup seguro** | Backup criptografado, acesso restrito |
| **Anonimização** | Para dados usados em pesquisa/estatística |
| **Consentimento** | Termo no atendimento do paciente |

### 12.4 Vulnerabilidades Conhecidas do Tasy (CVEs)

> **ATENÇÃO CRÍTICA:** Em 2021, foram descobertas vulnerabilidades graves no Tasy EMR:

| CVE | Severidade | Descrição | Versões Afetadas |
|-----|-----------|-----------|-----------------|
| **CVE-2021-39375** | 8.8 (Alta) | SQL Injection via WAdvancedFilter | Tasy EMR HTML5 ≤ 3.06.1803 |
| **CVE-2021-39376** | 8.8 (Alta) | SQL Injection via CorCad_F2 | Tasy EMR HTML5 ≤ 3.06.1803 |

**Ações obrigatórias:**
1. ✅ Verificar se sua versão está atualizada (acima de 3.06.1804)
2. ✅ Aplicar todos os patches de segurança da Philips
3. ✅ Restringir acesso de rede ao servidor Tasy (firewall)
4. ✅ Monitorar tentativas de SQL injection nos logs

> **Referências:**
> - [CISA Advisory ICSMA-21-308-01](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-21-308-01)
> - [NVD CVE-2021-39375](https://nvd.nist.gov/vuln/detail/cve-2021-39375)
> - [NVD CVE-2021-39376](https://nvd.nist.gov/vuln/detail/cve-2021-39376)

### 12.5 Hardening do Banco Oracle para o Tasy

```sql
-- ============================================================
-- VERIFICAÇÕES DE SEGURANÇA NO ORACLE
-- ============================================================

-- 1. Verificar se TDE (Transparent Data Encryption) está ativo
SELECT * FROM v$encryption_wallet;

-- 2. Verificar contas com senha padrão
SELECT username, account_status
FROM dba_users
WHERE password_versions = '10G 11G'
  AND username IN ('SYS', 'SYSTEM', 'DBSNMP', 'TASY');

-- 3. Verificar audit trail ativo
SHOW PARAMETER audit_trail;
-- Deve ser: DB ou DB,EXTENDED

-- 4. Verificar se SSL está configurado
SELECT * FROM dba_network_acls;

-- 5. Criar profile seguro para usuários Tasy
CREATE PROFILE TASY_SECURE_PROFILE LIMIT
    FAILED_LOGIN_ATTEMPTS 5
    PASSWORD_LIFE_TIME 90
    PASSWORD_REUSE_TIME 365
    PASSWORD_REUSE_MAX 5
    PASSWORD_LOCK_TIME 1/24  -- 1 hora
    PASSWORD_GRACE_TIME 7
    SESSIONS_PER_USER 3
    IDLE_TIME 30;

-- 6. Aplicar profile aos usuários
ALTER USER TASY PROFILE TASY_SECURE_PROFILE;

-- 7. Habilitar auditoria fina (Fine-Grained Auditing) para tabelas sensíveis
BEGIN
    DBMS_FGA.ADD_POLICY(
        object_schema => 'TASY',
        object_name   => 'PACIENTE',
        policy_name   => 'AUDIT_ACESSO_PACIENTE',
        audit_condition => NULL,
        statement_types => 'SELECT,INSERT,UPDATE,DELETE'
    );
END;
/
```

### 12.6 Checklist LGPD para o Tasy

- [ ] Auditoria ativa em todos os módulos clínicos
- [ ] Política de senha implementada e verificada
- [ ] Backup criptografado e testado
- [ ] Acesso ao banco restrito (apenas DBAs)
- [ ] Firewall configurado (apenas portas necessárias)
- [ ] Patches de segurança atualizados
- [ ] Termo de consentimento configurado no atendimento
- [ ] Procedimento de descarte/anonimização documentado
- [ ] Inventário de dados pessoais mapeado
- [ ] DPO (Encarregado) definido e registrado na ANPD

---


## 13. PROBLEMAS COMUNS E SOLUÇÕES

### 13.1 Tabela de Troubleshooting

| # | Problema | Causa Provável | Solução |
|---|---------|---------------|---------|
| 1 | "Usuário bloqueado" | Tentativas de senha errada | Desbloquear via Cadastro de Usuários ou `ALTER USER ... ACCOUNT UNLOCK` |
| 2 | "Sistema lento" | Queries pesadas, falta de estatísticas | Verificar TOP SQL; executar `GATHER_SCHEMA_STATS` |
| 3 | "Registro travado por outro usuário" | Lock de sessão Oracle | Identificar e matar sessão: `ALTER SYSTEM KILL SESSION` |
| 4 | "Função não aparece" | Perfil sem permissão | Verificar Perfil de Acesso e adicionar a função |
| 5 | "Não consigo acessar" (Delphi) | Oracle Client desconfigurado | Verificar `tnsnames.ora` e testar com `tnsping TASY_PROD` |
| 6 | "Relatório não imprime" | Impressora não configurada | Verificar impressora no Tasy e no Windows |
| 7 | "Erro ORA-01555" | Undo tablespace insuficiente | Aumentar UNDO_RETENTION ou tablespace |
| 8 | "Erro ORA-04031" | Shared Pool esgotada | Aumentar `shared_pool_size` ou investigar SQL não compartilhado |
| 9 | "Tasy não conecta" | Listener Oracle parado | `lsnrctl start` no servidor |
| 10 | "ORA-00028: your session has been killed" | Sessão encerrada pelo DBA | Reconectar; investigar motivo do kill |
| 11 | "Leito não aparece no mapa" | Leito inativo ou sem unidade | Verificar cadastro: `ie_ativo = 'S'` e unidade vinculada |
| 12 | "Senha expirada" | Password lifetime atingido | Reset via admin ou `ALTER USER ... IDENTIFIED BY` |
| 13 | "Tablespace cheia" | Crescimento de dados | Adicionar datafile: `ALTER TABLESPACE ... ADD DATAFILE` |
| 14 | "Backup falhou" | Disco cheio ou permissão | Verificar espaço e permissões no diretório de backup |
| 15 | "Aplicação fecha inesperadamente" | Bug no client Delphi | Atualizar executável; verificar versão Oracle Client |

### 13.2 Comandos de Emergência

```sql
-- EMERGÊNCIA 1: Tablespace cheia (banco parado)
ALTER TABLESPACE TASY_DATA 
ADD DATAFILE '/u01/oradata/TASY/tasy_data_new.dbf' SIZE 10G AUTOEXTEND ON;

-- EMERGÊNCIA 2: Listener parado (ninguém conecta)
-- No terminal do servidor Oracle:
-- $ lsnrctl start
-- $ lsnrctl status

-- EMERGÊNCIA 3: Muitas sessões travando o sistema
-- Matar todas as sessões inativas há mais de 8 horas
BEGIN
    FOR r IN (
        SELECT sid, serial#
        FROM v$session
        WHERE username = 'TASY'
          AND status = 'INACTIVE'
          AND last_call_et > 28800
    ) LOOP
        EXECUTE IMMEDIATE 'ALTER SYSTEM KILL SESSION ''' || r.sid || ',' || r.serial# || ''' IMMEDIATE';
    END LOOP;
END;
/

-- EMERGÊNCIA 4: Archive logs enchendo o disco
-- Verificar destino dos archives
SHOW PARAMETER log_archive_dest;
-- Fazer backup dos archives e deletar
-- No RMAN:
-- BACKUP ARCHIVELOG ALL DELETE INPUT;

-- EMERGÊNCIA 5: Verificar se banco está em modo ARCHIVELOG (DEVE estar!)
SELECT log_mode FROM v$database;
-- Se retornar NOARCHIVELOG, URGENTE: ativar archivelog mode!
```

### 13.3 Contatos de Suporte em Emergência

| Quem | Quando Acionar | Canal |
|------|---------------|-------|
| **Philips Suporte** | Falha no sistema Tasy, bugs, patches | Portal de chamados Philips |
| **DBA Oracle** | Problemas de banco, performance, recovery | Equipe interna ou terceirizada |
| **Infraestrutura/Rede** | Problemas de conectividade, servidores | Equipe interna |
| **Diretora Ivana** | Incidentes que afetam atendimento | Contato direto |

---


## 14. MIGRAÇÃO PARA TASY HTML5 (EMR)

### 14.1 Arquitetura do Tasy HTML5

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CAMADA CLIENT                                    │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│   │  Chrome  │  │  Chrome  │  │  Chrome  │  │  Chrome  │              │
│   │  Browser │  │  Browser │  │  Browser │  │  Tablet  │              │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘              │
└────────┼──────────────┼──────────────┼──────────────┼───────────────────┘
         │              │              │              │
         └──────────────┴──────┬───────┴──────────────┘
                               │  HTTPS/REST
                    ┌──────────▼──────────┐
                    │   LOAD BALANCER     │
                    │   (Nginx/HAProxy)   │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
┌────────▼────────┐  ┌────────▼────────┐  ┌────────▼────────┐
│  APP SERVER 1   │  │  APP SERVER 2   │  │  APP SERVER N   │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │  Docker   │  │  │  │  Docker   │  │  │  │  Docker   │  │
│  │  Philips  │  │  │  │  Philips  │  │  │  │  Philips  │  │
│  │App-Manager│  │  │  │App-Manager│  │  │  │App-Manager│  │
│  ├───────────┤  │  │  ├───────────┤  │  │  ├───────────┤  │
│  │  Tomcat   │  │  │  │  Tomcat   │  │  │  │  Tomcat   │  │
│  │  (Tasy    │  │  │  │  (Tasy    │  │  │  │  (Tasy    │  │
│  │   WS)     │  │  │  │   WS)     │  │  │  │   WS)     │  │
│  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                     │
         └────────────────────┼─────────────────────┘
                              │  JDBC
                    ┌─────────▼─────────┐
                    │  ORACLE DATABASE  │
                    │   (Existente)     │
                    │  ┌─────────────┐  │
                    │  │ PL/SQL      │  │
                    │  │ Packages    │  │
                    │  │ (mantém)    │  │
                    │  └─────────────┘  │
                    └───────────────────┘
```

**Componentes-chave do Tasy HTML5:**
- **Tasy EMR HTML5:** Interface web AngularJS no Google Chrome
- **Tasy EMR Web Service:** Recebe e processa requests REST dos clientes
- **Tasy EMR Reports Web Service:** Gera relatórios do sistema
- **Philips App-Manager:** Orquestrador em Docker dos serviços
- **Apache Tomcat / WebLogic:** Application server
- **Oracle Database:** Mesmo banco (migração não altera dados)

> **Referência:** Arquitetura descrita pela Oracle em parceria com Philips.
> Fonte: [docs.oracle.com - Tasy Healthcare System](https://docs.oracle.com/en/solutions/implement-philips-tasy-healthcare-system/)

### 14.2 Requisitos de Infraestrutura para HTML5

#### Servidor de Aplicação (cada nó):

| Recurso | Mínimo | Recomendado |
|---------|--------|-------------|
| **SO** | Linux 64-bit (RHEL 7+, Ubuntu 18.04+) | Oracle Linux 8 |
| **CPU** | 8 vCPUs | 16 vCPUs |
| **RAM** | 16 GB | 32 GB |
| **Disco** | 100 GB SSD | 200 GB SSD NVMe |
| **Docker** | 20.10+ | Última estável |
| **Java** | OpenJDK 11 | OpenJDK 17 |
| **Rede** | 1 Gbps | 10 Gbps |
| **Certificado SSL** | Obrigatório | Certificado válido (CA reconhecida) |

#### Estações de Trabalho (clientes):

| Recurso | Requisito |
|---------|-----------|
| **Browser** | Google Chrome (ÚNICO suportado) — versão atualizada |
| **Resolução** | Mínimo 1366×768 (recomendado 1920×1080) |
| **RAM** | 4 GB mínimo |
| **Rede** | 100 Mbps mínimo |
| **Instalação local** | NENHUMA (apenas Chrome) |

### 14.3 Roadmap Completo de Migração

#### FASE 1: DIAGNÓSTICO E PLANEJAMENTO (Semanas 1-4)

```
┌─────────────────────────────────────────────────────────────────┐
│  ATIVIDADE                              │ RESPONSÁVEL  │ PRAZO  │
├─────────────────────────────────────────┼──────────────┼────────┤
│  1. Contatar gerente de contas Philips  │ Gustavo      │ Sem 1  │
│  2. Verificar contrato/licença HTML5    │ Gustavo      │ Sem 1  │
│  3. Levantar versão atual do Tasy       │ TI           │ Sem 1  │
│  4. Inventário de customizações PL/SQL  │ TI + Philips │ Sem 2  │
│  5. Inventário de integrações           │ TI           │ Sem 2  │
│  6. Levantamento de relatórios custom   │ TI + Setores │ Sem 3  │
│  7. Definir escopo e módulos iniciais   │ Gustavo      │ Sem 3  │
│  8. Montar equipe do projeto            │ Gustavo      │ Sem 3  │
│  9. Cronograma detalhado com marcos     │ Gustavo      │ Sem 4  │
│  10. Apresentar plano à diretora Ivana  │ Gustavo      │ Sem 4  │
└─────────────────────────────────────────┴──────────────┴────────┘
```

#### FASE 2: PREPARAÇÃO DE INFRAESTRUTURA (Semanas 5-10)

```
┌─────────────────────────────────────────────────────────────────┐
│  ATIVIDADE                              │ RESPONSÁVEL  │ PRAZO  │
├─────────────────────────────────────────┼──────────────┼────────┤
│  1. Provisionar servidor(es) Linux      │ Infra        │ Sem 5  │
│  2. Configurar rede, DNS, firewall      │ Infra        │ Sem 5  │
│  3. Instalar Docker + dependências      │ TI           │ Sem 6  │
│  4. Instalar Philips App-Manager        │ Philips + TI │ Sem 6  │
│  5. Configurar SSL (certificado)        │ TI           │ Sem 7  │
│  6. Configurar Data Source (Oracle)     │ DBA + TI     │ Sem 7  │
│  7. Montar ambiente HOMOLOGAÇÃO         │ TI + Philips │ Sem 8  │
│  8. Testar conectividade e acesso       │ TI           │ Sem 8  │
│  9. Configurar impressão web            │ TI           │ Sem 9  │
│  10. Health check do ambiente           │ TI + Philips │ Sem 10 │
└─────────────────────────────────────────┴──────────────┴────────┘
```

#### FASE 3: MIGRAÇÃO TÉCNICA (Semanas 11-22)

```
┌─────────────────────────────────────────────────────────────────┐
│  ATIVIDADE                              │ RESPONSÁVEL  │ PRAZO  │
├─────────────────────────────────────────┼──────────────┼────────┤
│  1. Aplicar scripts de banco (update)   │ DBA + Philips│ Sem 11 │
│  2. Migrar parâmetros do sistema        │ TI + Philips │ Sem 12 │
│  3. Reconfigurar perfis para web        │ TI           │ Sem 13 │
│  4. Adaptar customizações PL/SQL        │ Philips + TI │ Sem 14 │
│  5. Configurar integrações (HL7, REST)  │ TI + Fornec. │ Sem 15 │
│  6. Migrar relatórios customizados      │ Philips + TI │ Sem 16 │
│  7. Testes unitários por módulo         │ TI + Users   │ Sem 17 │
│  8. Testes integrados (fluxos)          │ Key-users    │ Sem 18 │
│  9. Teste de carga/performance          │ TI + DBA     │ Sem 19 │
│  10. Correção de bugs encontrados       │ Philips + TI │ Sem 20 │
│  11. Validação final em homologação     │ Todos        │ Sem 21 │
│  12. Aprovação para go-live             │ Gustavo+Dir  │ Sem 22 │
└─────────────────────────────────────────┴──────────────┴────────┘
```

#### FASE 4: TREINAMENTO (Semanas 15-24 — Paralelo à Fase 3)

```
┌─────────────────────────────────────────────────────────────────┐
│  ATIVIDADE                              │ RESPONSÁVEL  │ PRAZO  │
├─────────────────────────────────────────┼──────────────┼────────┤
│  1. Treinamento equipe TI (admin)       │ Philips      │ Sem 15 │
│  2. Treinar key-users (multiplicadores) │ TI + Philips │ Sem 17 │
│  3. Produzir manuais internos           │ TI           │ Sem 19 │
│  4. Treinar usuários finais (setores)   │ Key-users    │ Sem 21 │
│  5. Simulado geral (dry-run)            │ Todos        │ Sem 23 │
│  6. Suporte presencial na transição     │ TI           │ Sem 24 │
└─────────────────────────────────────────┴──────────────┴────────┘
```

#### FASE 5: GO-LIVE (Semanas 23-28)

```
┌─────────────────────────────────────────────────────────────────┐
│  ATIVIDADE                              │ RESPONSÁVEL  │ PRAZO  │
├─────────────────────────────────────────┼──────────────┼────────┤
│  1. Go-live piloto (1-2 setores)        │ TI + Philips │ Sem 23 │
│  2. Monitoramento intensivo             │ TI           │ Sem 24 │
│  3. Correções pós-piloto                │ Philips + TI │ Sem 24 │
│  4. Expansão gradual (mais setores)     │ TI           │ Sem 25 │
│  5. Go-live total                       │ TI + Philips │ Sem 26 │
│  6. Período de convivência (duplo)      │ TI           │ Sem 27 │
│  7. Descomissionar Tasy Delphi          │ TI           │ Sem 28 │
└─────────────────────────────────────────┴──────────────┴────────┘
```

#### FASE 6: ESTABILIZAÇÃO (Semanas 28-36)

```
┌─────────────────────────────────────────────────────────────────┐
│  ATIVIDADE                              │ RESPONSÁVEL  │ PRAZO  │
├─────────────────────────────────────────┼──────────────┼────────┤
│  1. Suporte intensificado (plantão)     │ TI           │ Contínuo│
│  2. Ajustes finos de performance        │ TI + DBA     │ Sem 30 │
│  3. Coleta de feedback dos usuários     │ TI           │ Sem 30 │
│  4. Otimização de workflows             │ TI + Users   │ Sem 32 │
│  5. Documentação final                  │ TI           │ Sem 34 │
│  6. Encerramento formal do projeto      │ Gustavo      │ Sem 36 │
└─────────────────────────────────────────┴──────────────┴────────┘
```

### 14.4 Instalação do Application Server (Resumo Técnico)

Baseado no guia oficial Philips (Tasy EMR Application Server Installation and Configuration Guide):

```bash
# ============================================================
# PASSOS DE INSTALAÇÃO DO TASY EMR APPLICATION SERVER
# (Resumo — seguir guia completo da Philips)
# ============================================================

# 1. CONFIGURAR DATA/HORA (NTP)
sudo timedatectl set-timezone America/Sao_Paulo
sudo yum install chrony -y
sudo systemctl enable chronyd && sudo systemctl start chronyd

# 2. INSTALAR DOCKER
sudo yum install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable docker && sudo systemctl start docker
sudo usermod -aG docker $USER

# 3. INSTALAR PHILIPS APP-MANAGER
# (Pacote fornecido pela Philips — seguir instruções específicas)
# Exemplo genérico:
docker load -i philips-app-manager-<version>.tar
docker run -d --name philips-app-manager \
    -p 8080:8080 \
    -p 8443:8443 \
    -v /opt/tasy/config:/config \
    -v /opt/tasy/logs:/logs \
    philips-app-manager:<version>

# 4. CONFIGURAR SSL
# Gerar CSR (Certificate Signing Request)
openssl req -new -newkey rsa:2048 -nodes \
    -keyout tasy-emr.key \
    -out tasy-emr.csr \
    -subj "/C=BR/ST=SC/L=Itajai/O=Hospital Pequeno Anjo/CN=tasy.hospitalpequenoanjo.com.br"

# Após obter o certificado da CA, configurar no Application Server

# 5. CONFIGURAR DATA SOURCE (JDBC)
# No arquivo de configuração do Application Server:
# jdbc:oracle:thin:@srv-oracle-prod:1521:TASY
# Username: TASY
# Password: (senha do schema)

# 6. HEALTH CHECK
curl -k https://localhost:8443/tasy/health
# Deve retornar: {"status":"UP"}
```

### 14.5 O que Muda na Administração (Delphi vs HTML5)

| Tarefa Administrativa | Tasy Delphi | Tasy HTML5 |
|----------------------|-------------|------------|
| Criar usuário | Desktop (tela Delphi) | Interface web (mesmo conceito, visual diferente) |
| Configurar perfil | Desktop | Web |
| Gerenciar leitos | Desktop | Web (com mapa visual melhorado) |
| Monitorar sessões | Oracle V$SESSION | Application Server + Oracle |
| Atualizar sistema | Instalar .exe em CADA PC | Atualizar APENAS o servidor |
| Impressão | Impressora local Windows | PDF no browser ou servidor de impressão |
| Acesso remoto | Precisa VPN + RDP | Apenas HTTPS (qualquer lugar) |
| Mobilidade | Não suportado | Tablets e dispositivos móveis |
| Performance | Client pesa na estação | Performance depende do servidor |
| Manutenção estações | Instalar Oracle Client + Tasy.exe | Apenas manter Chrome atualizado |

### 14.6 Riscos da Migração e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|-------------|---------|-----------|
| Customizações incompatíveis | Alta | Alto | Inventariar TUDO antes; adaptar com antecedência |
| Resistência dos usuários | Média | Médio | Treinamento intensivo; comunicação clara |
| Performance inadequada | Média | Alto | Teste de carga; dimensionar servidor adequadamente |
| Integrações quebram | Alta | Alto | Testar CADA integração individualmente |
| Falta de recurso Philips | Média | Alto | Contratar cedo; definir SLA |
| Impressão com problemas | Alta | Médio | Testar todos os relatórios; configurar print server |
| Downtime não planejado | Baixa | Crítico | Go-live em paralelo; rollback plan |

---


## 15. RECURSOS DE TREINAMENTO

### 15.1 Plataformas Oficiais Philips

| Recurso | URL | Descrição |
|---------|-----|-----------|
| **Philips Learning Center** | [learningconnection.philips.com](https://www.learningconnection.philips.com/learningcenter-training/) | Plataforma principal de treinamento oficial |
| **Philips Education Services** | [philips.com/education-training](https://www.usa.philips.com/healthcare/service/education-training) | Catálogo de cursos e certificações |
| **Cursos Gratuitos Philips** | Disponíveis na plataforma | 18 cursos online sobre gestão hospitalar e tecnologia |

### 15.2 Documentação Técnica

| Documento | Onde Encontrar |
|-----------|---------------|
| **System User Guide (Release 4.02)** | Portal Philips / device.report |
| **Application Server Installation Guide** | Portal Philips (fornecido com o projeto) |
| **Oracle Database Administration Guide** | [docs.oracle.com](https://docs.oracle.com/en/database/) |
| **Oracle Backup & Recovery Guide** | [docs.oracle.com](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) |
| **Tasy Healthcare System Architecture** | [docs.oracle.com](https://docs.oracle.com/en/solutions/implement-philips-tasy-healthcare-system/) |

### 15.3 Comunidades e Grupos

| Comunidade | Plataforma | Descrição |
|-----------|-----------|-----------|
| Grupos de Administradores Tasy | WhatsApp/Telegram | Troca de experiências entre hospitais |
| Fórum Oracle DBA Brasil | LinkedIn / Grupos | Suporte da comunidade Oracle |
| SBIS (Soc. Bras. Informática em Saúde) | [sbis.org.br](https://sbis.org.br) | Entidade de informática em saúde |
| Congresso CBIS | Anual | Congresso Brasileiro de Informática em Saúde |

### 15.4 Cursos Recomendados (Primeiros 90 Dias)

| Prioridade | Curso | Onde |
|-----------|-------|------|
| **1 (Urgente)** | Administração do Sistema Tasy | Philips Learning Center |
| **2 (Urgente)** | Oracle Database Administration | Oracle University / Udemy |
| **3 (Alta)** | PL/SQL Fundamentals | Oracle University |
| **4 (Alta)** | Oracle Backup & Recovery (RMAN) | Oracle University |
| **5 (Média)** | Linux Administration | Qualquer plataforma |
| **6 (Média)** | Docker Fundamentals | Docker.com / Udemy |
| **7 (Planejada)** | LGPD para Profissionais de TI | Diversas plataformas |
| **8 (Planejada)** | Gestão de Projetos (PM) | PMI / Coursera |

### 15.5 Livros de Referência

| Título | Autor | Foco |
|--------|-------|------|
| Oracle PL/SQL Programming | Steven Feuerstein | PL/SQL avançado |
| Oracle Database 19c Administration | Bob Bryla | DBA Oracle |
| Expert Oracle Database Architecture | Thomas Kyte | Internals Oracle |
| Gestão Hospitalar: Manual Prático | Diversos | Gestão em saúde |
| LGPD na Saúde | Diversos | Compliance de dados |

---


## 16. CHECKLIST DO PRIMEIRO MÊS

### Semana 1: Orientação e Acesso

- [ ] Obter credenciais de administrador do Tasy
- [ ] Fazer login e navegar pelo sistema
- [ ] Identificar versão do Tasy (Delphi e/ou HTML5)
- [ ] Conhecer a equipe de TI existente
- [ ] Identificar o DBA (interno ou terceirizado)
- [ ] Mapear servidores (IP, SO, função)
- [ ] Acessar o servidor Oracle (SQL Developer ou SQL*Plus)
- [ ] Obter documentação existente (se houver)

### Semana 2: Infraestrutura e Processos

- [ ] Verificar rotina de backup (RMAN, Data Pump)
- [ ] Testar restore de backup (validar que funciona!)
- [ ] Verificar espaço em disco dos servidores
- [ ] Mapear rede (IPs, VLANs, firewall rules)
- [ ] Identificar todas as integrações (laboratório, imagem, SUS)
- [ ] Verificar o status das licenças Philips
- [ ] Verificar patches de segurança pendentes
- [ ] Executar health check do banco (script seção 10.4)

### Semana 3: Usuários e Segurança

- [ ] Listar todos os usuários ativos (script seção 9.2)
- [ ] Identificar usuários inativos/antigos para desativar
- [ ] Revisar perfis de acesso existentes
- [ ] Verificar se há usuários com permissões excessivas
- [ ] Verificar política de senhas configurada
- [ ] Revisar logs de auditoria (últimos 30 dias)
- [ ] Verificar se audit trail está ativo no Oracle
- [ ] Documentar a matriz de perfis × funções

### Semana 4: Migração e Planejamento

- [ ] Contatar gerente de contas Philips
- [ ] Verificar contrato: licença para HTML5 inclusa?
- [ ] Levantar status atual do projeto de migração
- [ ] Inventariar customizações PL/SQL existentes
- [ ] Inventariar relatórios customizados
- [ ] Inventariar integrações com sistemas externos
- [ ] Elaborar cronograma de migração
- [ ] Apresentar plano à diretora Ivana
- [ ] Definir próximos passos e responsáveis

---

## APÊNDICE A: GLOSSÁRIO

| Termo | Significado |
|-------|-------------|
| **PEP** | Prontuário Eletrônico do Paciente |
| **EMR** | Electronic Medical Record (Prontuário Eletrônico) |
| **PL/SQL** | Procedural Language/SQL (linguagem Oracle) |
| **RMAN** | Recovery Manager (ferramenta de backup Oracle) |
| **Tablespace** | Estrutura lógica de armazenamento no Oracle |
| **TNS** | Transparent Network Substrate (protocolo Oracle) |
| **SID** | Session Identifier (identificador de sessão Oracle) |
| **OEM** | Oracle Enterprise Manager |
| **AWR** | Automatic Workload Repository |
| **HL7** | Health Level 7 (padrão de integração em saúde) |
| **TUSS** | Terminologia Unificada da Saúde Suplementar |
| **CNES** | Cadastro Nacional de Estabelecimentos de Saúde |
| **LGPD** | Lei Geral de Proteção de Dados |
| **DPO** | Data Protection Officer (Encarregado de Dados) |
| **ANPD** | Autoridade Nacional de Proteção de Dados |
| **CVE** | Common Vulnerabilities and Exposures |
| **SSL/TLS** | Secure Sockets Layer / Transport Layer Security |
| **REST** | Representational State Transfer |
| **SOAP** | Simple Object Access Protocol |
| **SAE** | Sistematização da Assistência de Enfermagem |
| **CFM** | Conselho Federal de Medicina |

---

## APÊNDICE B: TEMPLATE DE RELATÓRIO PARA DIRETORIA

```
═══════════════════════════════════════════════════════════════
RELATÓRIO DE STATUS — PROJETO MIGRAÇÃO TASY HTML5
Hospital Pequeno Anjo — Instituto Santa Clara
Data: [DD/MM/AAAA]
Elaborado por: Gustavo — Coordenador de T.I.
═══════════════════════════════════════════════════════════════

1. STATUS GERAL: [🟢 No Prazo / 🟡 Atenção / 🔴 Atrasado]

2. FASE ATUAL: [Nome da Fase]
   Progresso: [XX%]

3. ATIVIDADES CONCLUÍDAS ESTA SEMANA:
   • [Atividade 1]
   • [Atividade 2]

4. PRÓXIMAS ATIVIDADES:
   • [Atividade 1] — Prazo: [data]
   • [Atividade 2] — Prazo: [data]

5. RISCOS E IMPEDIMENTOS:
   • [Risco/Impedimento 1] — Mitigação: [ação]
   • [Risco/Impedimento 2] — Mitigação: [ação]

6. RECURSOS NECESSÁRIOS:
   • [Recurso 1 — ex: Servidor adicional]
   • [Recurso 2 — ex: Horas de consultoria Philips]

7. MÉTRICAS:
   • Uptime do sistema: [XX%]
   • Chamados abertos: [N]
   • Chamados resolvidos: [N]
   • Sessões diárias: [N]

═══════════════════════════════════════════════════════════════
```

---

## APÊNDICE C: CONTATOS ESSENCIAIS

| Função | Nome | Contato | Observação |
|--------|------|---------|------------|
| Diretora do Hospital | Ivana | [preencher] | Reportar status da migração |
| Gerente de Contas Philips | [preencher] | [preencher] | Licenças e projeto |
| Consultor Philips (Técnico) | [preencher] | [preencher] | Suporte à migração |
| DBA Oracle | [preencher] | [preencher] | Banco de dados |
| Infra/Rede | [preencher] | [preencher] | Servidores e rede |
| Suporte Philips | — | Portal de chamados | Bugs e patches |
| Key-user Enfermagem | [preencher] | [preencher] | Validação clínica |
| Key-user Faturamento | [preencher] | [preencher] | Validação financeira |
| Key-user Recepção | [preencher] | [preencher] | Validação atendimento |

---

## REFERÊNCIAS E FONTES

1. Oracle Solutions — Implement Philips Tasy Healthcare System: https://docs.oracle.com/en/solutions/implement-philips-tasy-healthcare-system/
2. Philips Health Informatics Suite Release 4.02 System User Guide: https://device.report/manual/3575805
3. Tasy EMR Application Server Installation and Configuration Guide (Scribd): https://www.scribd.com/document/754370408/
4. Philips Learning Center: https://www.learningconnection.philips.com/learningcenter-training/
5. Philips Education Services: https://www.usa.philips.com/healthcare/service/education-training
6. CISA Advisory — Philips Tasy EMR (CVE-2021-39375/39376): https://www.cisa.gov/news-events/ics-medical-advisories/icsma-21-308-01
7. NVD — CVE-2021-39375: https://nvd.nist.gov/vuln/detail/cve-2021-39375
8. Oracle Database 19c Documentation: https://docs.oracle.com/en/database/oracle/oracle-database/19/
9. Oracle RMAN Backup & Recovery: https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/
10. V$SESSION Dynamic Performance View: https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html
11. Oracle Kill Sessions: https://oracle-base.com/articles/misc/killing-oracle-sessions
12. Hospital São Paulo — Implementação Tasy: https://tasy.huhsp.org.br/
13. Philips Cursos Gratuitos: https://en.clickpetroleoegas.com.br/philips-oferece-18-cursos-gratuitos-online-sobre-gestao-hospitalar-e-tecnologia-medica-e-muito-mais-ama01

---

*Documento elaborado em Junho/2026 para orientação do Coordenador de T.I. do Hospital Pequeno Anjo.*
*Conteúdo compilado e parafraseado a partir de documentação pública oficial da Philips, Oracle e fontes técnicas de segurança.*
*Content was rephrased for compliance with licensing restrictions.*
