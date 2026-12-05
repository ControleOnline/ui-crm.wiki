# ui-crm

<p align="center">
  <img src="https://www.controleonline.com/wp-content/uploads/2018/09/logo_cc_sembranco.svg" alt="Controle Online" width="320" />
</p>

<p align="center">
  <a href="https://www.controleonline.com/">
    <img src="https://img.shields.io/badge/Site%20institucional-controleonline.com.br-0B6B3A?style=for-the-badge" alt="Site institucional" />
  </a>
  <a href="https://github.com/sponsors/controleonline">
    <img src="https://img.shields.io/badge/Doa%C3%A7%C3%A3o-GitHub%20Sponsors-FF5E3A?style=for-the-badge" alt="Doação" />
  </a>
  <a href="https://github.com/ControleOnline/app-community/wiki">
    <img src="https://img.shields.io/badge/App-Home-ui%20crm-5C4D7D?style=for-the-badge" alt="App-Home" />
  </a>
  <a href="https://github.com/ControleOnline/api-community/wiki">
    <img src="https://img.shields.io/badge/API-Home-ui%20crm-2F855A?style=for-the-badge" alt="API-Home" />
  </a>
  <a href="https://ajuda.controleonline.com/">
    <img src="https://img.shields.io/badge/Documenta%C3%A7%C3%A3o%20para%20clientes-ajuda.controleonline.com-2F855A?style=for-the-badge" alt="Documentação para clientes" />
  </a>
</p>

## 💬 Comunidade de developers

Entre no grupo **Controle Online - Developers** no WhatsApp (comunidade Controle Online) para tirar dúvidas, trocar ideias e contribuir: **[entrar no grupo](https://chat.whatsapp.com/EjMN2VQ8jnf2J02FYtzitq)**

## Objetivo

Home base da wiki tecnica do submodulo `ui-crm`.

## Acesso rapido

| Destino | Link |
| --- | --- |
| Repositorio | https://github.com/ControleOnline/ui-crm |
| Wiki principal | https://github.com/ControleOnline/app-community/wiki |
| Wiki complementar | https://github.com/ControleOnline/api-community/wiki |
| Documentação para clientes | https://ajuda.controleonline.com/ |
| read.me | https://read.me/ |
| Linkra | https://linkra.co/ |

## Padrão

1. logo institucional
2. botao de doacao e site
3. resumo do proposito do submodulo
4. links para a wiki principal e para a wiki complementar
5. contratos, integracoes e troubleshooting do proprio modulo

## Contexto

Esta pagina deve ser a porta de entrada do modulo. Quando o modulo precisar de detalhe funcional, a documentacao continua nesta wiki e nao no AGENTS.md.

## Documentação técnica

- [Cliente × Vendedor — vínculo e permissões](Cliente-Vendedor-Vinculo-e-Permissoes)
- [Oportunidades — estado vazio e filtros](Oportunidades-Estado-Vazio-e-Filtros)
- [Oportunidades — ordenação por data de retorno](Oportunidades-Ordenacao-por-Data-de-Retorno)
- [Royalties a pagar — visão Franqueado](Royalties-a-pagar-Franqueado)

## Documentação técnica (por categoria)

### Fluxos de negócio — CRM

- [Cliente × Vendedor — vínculo e permissões](Cliente-Vendedor-Vinculo-e-Permissoes)
- [Oportunidades — estado vazio e filtros](Oportunidades-Estado-Vazio-e-Filtros)
- [Oportunidades — ordenação por data de retorno](Oportunidades-Ordenacao-por-Data-de-Retorno)
- [Royalties a pagar — visão Franqueado](Royalties-a-pagar-Franqueado)

### Como o CRM se encaixa no app

| `APP_TYPE` | Papel |
| --- | --- |
| **CRM** | Visão comercial (este módulo) |
| **MANAGER** | Backoffice; gestão de comissões/vendedores no detalhe |
| **POS / SHOP / …** | Não donos deste fluxo comercial |

### Módulos do mesmo fluxo

| Módulo | Wiki |
| --- | --- |
| `ui-customers` | https://github.com/ControleOnline/ui-customers/wiki |
| `api-platform-people` | https://github.com/ControleOnline/api-platform-people/wiki |
| App home | https://github.com/ControleOnline/app-community/wiki |
| Visões (`MODOS_OPERACAO`) | https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md |
