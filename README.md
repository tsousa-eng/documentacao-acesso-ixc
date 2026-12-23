[# Documentação de Integração e Automação — Instalação IXC (ST1 Telecom)

![API](https://img.shields.io/badge/API-IXC_Webservice_v1-blue?style=flat-square)
![Base URL](https://img.shields.io/badge/Host-satelite.st1.net.br-2ea44f?style=flat-square)
![DB](https://img.shields.io/badge/SQL-MariaDB_(Read--Only)-orange?style=flat-square)
![Fase](https://img.shields.io/badge/Status-Fase_1_(Leitura)-success?style=flat-square)

Levantamento completo de **endpoints da API Webservice v1** e **consultas SQL de leitura** para automação do fluxo de instalação no ERP **IXC Soft (ST1 Telecom)**, cobrindo desde o aceite do cliente e abertura da O.S. até a triagem, execução técnica, conferência de evidências (Qualidade / LLM) e finalização.

---

## Sumário

1. [Configuração Global, Autenticação e Regras de Ouro](#1-configuração-global-autenticação-e-regras-de-ouro)
2. [Referência da API (Estilo FastAPI / Swagger)](#2-referência-da-api-estilo-fastapi--swagger)
   - [Ordens de Serviço (`su_oss_chamado`)](#21-ordens-de-serviço-su_oss_chamado)
   - [Atendimento / Suporte (`su_ticket` e `su_mensagens`)](#22-atendimento--suporte-su_ticket-e-su_mensagens)
   - [Arquivos, Imagens e Histórico (`su_oss_chamado_arquivos`)](#23-arquivos-imagens-e-histórico-su_oss_chamado_arquivos)
   - [Técnicos, Setores e Assuntos](#24-técnicos-setores-e-assuntos)
   - [Clientes e Contratos](#25-clientes-e-contratos)
   - [Rede, Fibra e CTO](#26-rede-fibra-e-cto)
   - [Workflow / Ações de O.S. (Fase 2 — Escrita)](#27-workflow--ações-de-os-fase-2--escrita)
3. [Consultas SQL Essenciais (Somente Leitura)](#3-consultas-sql-essenciais-somente-leitura)
4. [Checklist de Validação e Pendências](#4-checklist-de-validação-e-pendências)

---

## 1. Configuração Global, Autenticação e Regras de Ouro

* **Base URL:** `https://satelite.st1.net.br/webservice/v1/`
* **Autenticação:** HTTP Basic Auth com o token integral (`ID_USUARIO:HASH_TOKEN`) codificado em Base64:
  ```http
  Authorization: Basic base64(ID_USUARIO:HASH_TOKEN)
  Content-Type: application/json
  ```
* **Header de Listagem (Consultas):** Toda requisição que busca registros **deve** incluir o header:
  ```http
  ixcsoft: listar
  ```
* **Detecção de Erro Silencioso (HTTP 200):** O IXC retorna `HTTP 200 OK` mesmo em erros de validação. Sempre verifique:
  ```json
  { "type": "error", "message": "Descrição do erro" }
  ```
* **Padrão de Datas:**
  * No **retorno (`GET / listar`)**: `YYYY-MM-DD` (ISO).
  * No **envio (`POST / PUT`)**: `DD/MM/YYYY` ou `DD/MM/YYYY HH:MM:SS` (BR). **Nunca** envie ISO em `POST/PUT`.
* **Padrão de Tipos no Envio:** Booleans como `'S'` ou `'N'`, decimais com ponto (`89.90`), CPF/CNPJ apenas números, CEP com traço (`65000-000`), MAC maiúsculo com dois-pontos.
* **Regra de Banco de Dados:** **É proibido** executar `INSERT`, `UPDATE` ou `DELETE` direto no MariaDB. SQL é estritamente para leitura (`SELECT`).

---

## 2. Referência da API (Estilo FastAPI / Swagger)

> **Nota de nomenclatura:** No Webservice v1 do IXC, operações de **Listagem/Consulta** são feitas via `POST` com o header `ixcsoft: listar` (no SDK PHP oficial isso é abstraído como `->get()`).

### 2.1. Ordens de Serviço (`su_oss_chamado`)

<details open>
<summary><b><code>LISTAR / POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_oss_chamado</code> — <i>Listar Ordens de Serviço (Fila / Paradas)</i></summary>

* **Tipo de Consulta:** Leitura / Listagem (`ixcsoft: listar`)
* **Fase:** Fase 1 (Identificação de O.S. paradas e exportação para CSV)
* **Request Body (JSON):**
```json
{
  "qtype": "su_oss_chamado.id",
  "query": "0",
  "oper": ">",
  "page": "1",
  "rp": "500",
  "sortname": "su_oss_chamado.data_abertura",
  "sortorder": "asc",
  "grid_param": "[{\"TB\":\"su_oss_chamado.status\",\"OP\":\"!=\",\"P\":\"F\"}]"
}
```
* **Operadores úteis em `grid_param`:** `=`, `!=`, `>`, `<`, `L` (LIKE)
* **Status possíveis (`su_oss_chamado.status`):** `A` (Aberto), `AN` (Análise), `EN` (Encaminhada), `AS` (Assumida), `AG` (Agendada), `EX` (Em execução), `F` (Finalizada).
* **Response `200 OK`:**
```json
{
  "page": "1",
  "total": "142",
  "registros": [
    {
      "id": "10452",
      "id_ticket": "8821",
      "id_assunto": "12",
      "id_setor": "3",
      "id_tecnico": "45",
      "id_cliente": "1112",
      "id_contrato_kit": "3368",
      "id_filial": "1",
      "status": "A",
      "prioridade": "B",
      "data_abertura": "2026-12-01 09:15:00",
      "data_agenda": "2026-12-05 14:00:00"
    }
  ]
}
```
</details>

---

### 2.2. Atendimento / Suporte (`su_ticket` e `su_mensagens`)

<details>
<summary><b><code>LISTAR / POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_ticket</code> — <i>Listar Atendimentos (Agrupador de O.S.)</i></summary>

* **Tipo de Consulta:** Leitura / Listagem (`ixcsoft: listar`)
* **Fase:** Fase 1
* **Request Body (JSON):**
```json
{
  "qtype": "su_ticket.id",
  "query": "8821",
  "oper": "=",
  "page": "1",
  "rp": "20",
  "sortname": "su_ticket.id",
  "sortorder": "desc"
}
```
</details>

<details>
<summary><b><code>POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_ticket</code> — <i>Abrir Novo Atendimento</i></summary>

* **Tipo de Consulta:** Escrita / Criação (Sem header `ixcsoft: listar`)
* **Fase:** Fase 2
* **Request Body (JSON):**
```json
{
  "protocolo": "202612230001",
  "id_cliente": "1112",
  "id_contrato": "3368",
  "id_login": "502",
  "id_assunto": "12",
  "titulo": "Instalação Fibra",
  "origem_endereco": "CC",
  "id_wfl_processo": "1",
  "id_ticket_setor": "1",
  "prioridade": "M",
  "id_ticket_origem": "I",
  "menssagem": "Abertura via automação de instalação",
  "interacao_pendente": "N",
  "su_status": "N",
  "status": "T",
  "atualizar_cliente": "S",
  "atualizar_login": "S"
}
```
</details>

<details>
<summary><b><code>GET</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/gerar_protocolo_atendimento</code> — <i>Gerar Protocolo de Atendimento</i></summary>

* **Tipo de Consulta:** Ação / Leitura
* **Fase:** Fase 2
* **Request Body:** *Nenhum*
</details>

<details>
<summary><b><code>POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_mensagens</code> — <i>Inserir Interação no Atendimento</i></summary>

* **Tipo de Consulta:** Escrita / Criação
* **Fase:** Fase 2
* **Request Body (JSON):**
```json
{
  "id_ticket": "8821",
  "status": "F",
  "id_cliente": "1112",
  "mensagem": "Instalação concluída e validada",
  "operador": "8",
  "su_status": "EP",
  "existe_pendencia_externa": "N"
}
```
</details>

<details>
<summary><b><code>POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_transf_atendimento_26466</code> — <i>Transferir Atendimento</i></summary>

* **Tipo de Consulta:** Escrita / Ação
* **Fase:** Fase 2
* **Request Body (JSON):**
```json
{
  "id_atendimento": "8821",
  "data_transferencia": "23/12/2026 14:00:00",
  "id_departamento_origem": "1",
  "id_departamento_destino": "5",
  "id_responsavel_tecnico": "45"
}
```
</details>

---

### 2.3. Arquivos, Imagens e Histórico (`su_oss_chamado_arquivos`)

<details>
<summary><b><code>LISTAR / POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_oss_chamado_arquivos</code> — <i>Listar Fotos/Arquivos da O.S.</i></summary>

* **Tipo de Consulta:** Leitura / Listagem (`ixcsoft: listar`)
* **Fase:** Fase 3 (Conferência de fachada, lacre e sinal pela LLM)
* **Request Body (JSON):**
```json
{
  "qtype": "su_oss_chamado_arquivos.id_oss_chamado",
  "query": "10452",
  "oper": "=",
  "page": "1",
  "rp": "50",
  "sortname": "su_oss_chamado_arquivos.id",
  "sortorder": "desc"
}
```
</details>

<details>
<summary><b><code>LISTAR / POST</code></b> &nbsp; <code>https://satelite.st1.net.br/webservice/v1/su_oss_chamado_mensagem</code> — <i>Listar Histórico de Mensagens da O.S.</i></summary>

* **Tipo de Consulta:** Leitura / Listagem (`ixcsoft: listar`)
* **Fase:** Fase 1 (Checar última movimentação da O.S.)
* **Request Body (JSON):**
```json
{
  "qtype": "su_oss_chamado_mensagem.id_chamado",
  "query": "10452",
  "oper": "=",
  "page": "1",
  "rp": "50",
  "sortname": "su_oss_chamado_mensagem.data",
  "sortorder": "desc"
}
```
</details>

---

### 2.4. Técnicos, Setores e Assuntos

| Método | Caminho Completo | Tipo | Descrição |
| :---: | :--- | :--- | :--- |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/su_oss_assunto` | Leitura (`listar`) | Lista tipos de assunto (Ativação, Instalação, etc.) |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/empresa_setor` | Leitura (`listar`) | Lista setores/áreas por ID (Ativação, externos) |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/su_ticket_setor` | Leitura (`listar`) | Lista departamentos de atendimento |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/funcionarios` | Leitura (`listar`) | Lista técnicos e colaboradores |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/su_diagnostico` | Leitura (`listar`) | Lista diagnósticos de suporte para fechamento |

---

### 2.5. Clientes e Contratos

| Método | Caminho Completo | Tipo | Descrição |
| :---: | :--- | :--- | :--- |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/cliente` | Leitura (`listar`) | Consulta cliente (CPF/CNPJ, telefone, endereço) |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/cliente_contrato` | Leitura (`listar`) | Consulta contratos do cliente e status de acesso |
| `POST` | `https://satelite.st1.net.br/webservice/v1/cliente_contrato_ativar_cliente` | Ação (`GET` SDK) | Ativa o contrato do cliente (`id_contrato`) |
| `LISTAR` | `https://satelite.st1.net.br/webservice/v1/cliente_contrato_comodato` | Leitura (`listar`) | Lista comodatos vinculados |

---

###
](https://github.com/tsousa-eng/documentacao-acesso-ixc/blob/main/README.md)
