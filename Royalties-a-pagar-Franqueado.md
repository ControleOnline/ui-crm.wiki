# Royalties a pagar (visão Franqueado)

Página canônica do fluxo **Royalties a pagar** no módulo `ui-crm` (`APP_TYPE=CRM` / visão Franqueado).

Issue: [ui-crm#24](https://github.com/ControleOnline/ui-crm/issues/24) (filha de [ui-crm#21](https://github.com/ControleOnline/ui-crm/issues/21)).  
Espelho no Git: [`docs/technical/Royalties-a-pagar-Franqueado.md`](https://github.com/ControleOnline/ui-crm/blob/master/docs/technical/Royalties-a-pagar-Franqueado.md).

## O que o módulo faz neste fluxo

`ui-crm` lista as invoices de royalties **na perspectiva de quem paga**: a empresa logada (franqueada) é o `payer`.

| Papel | Sentido | Tipo de invoice | Tela |
| --- | --- | --- | --- |
| Franqueadora | Recebe dos franqueados | `royalties` (a receber) | tela irmã (Royalties a receber) |
| **Franqueado** | **Paga à franqueadora** | **`royalties` (a pagar)** | **esta tela** |
| Vendedor | Recebe da empresa | `comission` | [Visão Vendedor — Comissões](Visao-Vendedor-Comissoes) |

Alinhado à regra de franquia em `ui-customers` (#10 / #12): a franqueada **paga** royalties à franqueadora.

## O que este módulo não faz

- Não é backoffice (`MANAGER` / `ADMIN`) para cadastrar regra de franquia.
- Não opera caixa (`POS`) nem vitrine (`SHOP`).
- Não cria invoice de royalties nesta tela (origem: regra de franquia / pedidos).
- Não mistura comissão de vendedor (`comission`) nesta listagem.

## Rota e menu

| Campo | Valor |
| --- | --- |
| Route name | `RoyaltiesPayablePage` |
| Path | `royalties-a-pagar` |
| Título | Royalties a pagar |

O item de menu operacional deve apontar para `RoyaltiesPayablePage` (Menu Access Config / backend). Não usar `ComissionsPage` genérico.

## Contrato de dados

Parâmetros fixos da listagem (`store` `invoice` + `DefaultTable`):

- `invoiceType=royalties`
- `payer=<currentCompany.id>` (empresa logada = franqueada)
- `excludeOwnTransfers=1`

Filtros de UI:

- **Período** (`dueDate`) — default `this_month`
- **Status**
- **Receiver** (franqueadora) — contraparte a quem se paga, quando multi-franqueadora

```mermaid
flowchart LR
  Franqueado["Franqueado (currentCompany)"] -->|payer| Invoice["invoice type=royalties"]
  Invoice -->|receiver| Franqueadora["Franqueadora"]
  Tela["RoyaltiesPayablePage"] --> Invoice
```

## Implementação

- Página: `src/react/pages/royalties/RoyaltiesPayablePage.js`
- Helpers: `src/react/utils/royaltiesPayableParams.js`
- Lista: `DefaultTable` + store `invoice` (mesmo contrato de Contas a pagar)

## Testes

- Unit: `src/tests/react/utils/royaltiesPayableParams.test.js`
- Smoke browser: `src/tests/browser/crm/royalties-payable.spec.js`

## Módulos relacionados

| Módulo | Papel | Wiki |
| --- | --- | --- |
| `ui-crm` | Listagem CRM (esta página) | [Home ui-crm](Home) |
| `ui-customers` | Cadastro / regra de franquia e vendedores | https://github.com/ControleOnline/ui-customers/wiki |
| `app-community` | Home do app | https://github.com/ControleOnline/app-community/wiki |
| Visões | Fronteiras `APP_TYPE` | https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md |
