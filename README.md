<div align="center">
<img src="assets/logo.svg" width="96" alt="Logo oficial ADM">

# Alge Download Manager

**Velocidade, organização e controle. Em uma experiência desktop.**

![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square) ![PT-BR](https://img.shields.io/badge/Idioma-PT--BR-176B54?style=flat-square) ![Proprietário](https://img.shields.io/badge/Licen%C3%A7a-Propriet%C3%A1ria-334155?style=flat-square)

[Visão geral](#visão-geral) · [Download](#download) · [Atualizações](#atualizações) · [Licença](#licença)

</div>

## Identidade visual

<img src="assets/logo.svg" width="64" alt="Ícone oficial do ADM"> <img src="assets/setup-logo.svg" width="64" alt="Ícone exclusivo do instalador ADM">

Ícones oficiais: aplicativo e instalador. As imagens abaixo registram etapas anteriores do projeto.

## Conheça a interface

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/design-dark.jpg">
<img src="assets/design-light.jpg" alt="Conceito visual aprovado">
</picture>

<sub>Conceito visual aprovado; dados ilustrativos.</sub>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/interface-dark.jpg">
<img src="assets/interface-light.jpg" alt="Interface implementada com dados de demonstração">
</picture>

<sub>Renderização do código 0.4.0 em ambiente de teste. Ainda não representa uma compilação Windows homologada.</sub>

## Visão geral

O **Alge Download Manager (ADM)** é um gerenciador de downloads desktop desenvolvido em Rust e Tauri 2, com identidade visual própria, em português.

A primeira edição, 0.4.0, está em preparação para homologação. O projeto prevê transferências HTTP/HTTPS, filas, pausa e retomada quando o servidor oferece suporte, limitação de velocidade, organização por categorias, verificação SHA-256, tema único claro/escuro e janelas de progresso. Os recursos dependem da validação da compilação e do aplicativo.

## Download

**Windows 10/11 x64 · ADM Setup (EXE com MSI incorporado)**

> [!NOTE]
> Ainda não há instalador oficial publicado neste repositório. As builds privadas Alpha estão em homologação. 

[Consultar versões oficiais](https://github.com/rodrigoalgeri/AlgeDownloadManager-Releases/releases)

## Atualizações

A distribuição será feita por este repositório. O aplicativo foi projetado para consultar atualizações assinadas e instalar o novo MSI mediante confirmação. O canal será ativado após configuração e validação das chaves.

## Licença

**Software proprietário. Todos os direitos reservados.** É proibida a redistribuição, revenda e criação de forks ou derivados não autorizados, ressalvados os direitos legais. Este repositório não contém o código-fonte do aplicativo. Consulte os [termos de uso](LICENSE.txt).

Copyright © 2026 Rodrigo Lampert Algeri / AlgeriTec.
