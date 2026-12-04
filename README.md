<p align="center">
  <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="NetTopology — Visual Moderno Escuro" width="100%">
</p>

<h1 align="center">NetTopology</h1>

<p align="center">
  <a href="https://github.com/Dorflex-DD/NetTopology-releases/releases/latest"><img src="https://img.shields.io/badge/vers%C3%A3o-v2.0.1-0B5CAD" alt="Versão v2.0.1"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D4" alt="Windows 10 e 11 x64">
  <img src="https://img.shields.io/badge/WinUI%203-.NET%2011%20Native%20AOT-512BD4" alt="WinUI 3 Native AOT">
  <img src="https://img.shields.io/badge/Motor-Rust%20Nativo-B7410E" alt="Motor em Rust">
  <img src="https://img.shields.io/badge/Visuais-Moderno%20%7C%20W7%20Normal%20%7C%20Cl%C3%A1ssico-2EA44F" alt="3 Visuais Integrados">
  <img src="https://img.shields.io/badge/Idiomas-Portugu%C3%AAs%20%7C%20English-1F6FEB" alt="Bilíngue PT/EN">
  <img src="https://img.shields.io/badge/Atualiza%C3%A7%C3%A3o-ECDSA%20P--256-F28C28" alt="Assinatura ECDSA P-256">
</p>

<p align="center">
  <b>Da coleta CDP/LLDP ao mapa completo da rede em segundos: topologia interativa, análise de resiliência e menor caminho, inventário físico porta a porta e exportação em 9 formatos (PDF vetorial, PNG 1x/2x/3x, SVG, Visio .vsdx, draw.io, Excel .xlsx, CSV, JSON e .topologia) 100% offline.</b><br>
  <sub><i>From raw CDP/LLDP captures to an interactive network topology map in seconds: resilience &amp; shortest-path analysis, interactive physical port inventory, and 9-format export (PDF, PNG, SVG, Visio, draw.io, Excel, CSV, JSON, .topologia) — 100% offline.</i></sub>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/NetTopology-releases/releases/latest"><b>⬇️ Baixar versão / Download</b></a> ·
  <a href="#os-3-visuais-integrados-na-mesma-versão">3 Visuais</a> ·
  <a href="#principais-funcionalidades">Funcionalidades</a> ·
  <a href="#galeria-de-telas">Galeria</a> ·
  <a href="#instalação-requisitos-e-segurança">Instalação</a> ·
  <a href="#english">English</a>
</p>

> ⚠️ **Aviso:** aos finais de semana (sábado e domingo) o acesso público aos canais de atualização pode ficar fechado. / *Public access may be restricted on weekends.*

---

## Os 3 Visuais Integrados na Mesma Versão

Um **único executável portátil autossuficiente** (ou instalador .msi) trazendo os **3 visuais oficiais integrados**, com troca imediata e sem reiniciar em **Configurações › Aparência**:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="NetTopology Moderno Escuro" width="100%"><br>
      <b>Moderno (Fluent 2 / Carbon Pro — Escuro)</b><br>
      <sub>Mica/Acrylic GPU · Modos Escuro, Claro e Sistema + 5 paletas · Paleta <code>Ctrl+K</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/02-moderno-claro.png" alt="NetTopology Moderno Claro" width="100%"><br>
      <b>Moderno (Fluent 2 / Carbon Pro — Claro)</b><br>
      <sub>Alto contraste · Ícones vetoriais finos · Listas virtualizadas fluidas</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/03-w7-normal.png" alt="NetTopology Windows 7 Normal" width="100%"><br>
      <b>Windows 7 Normal (Basic Oficial)</b><br>
      <sub>Moldura azul-clara opaca com 10 cores selecionáveis · Grupos e ícones 16 px fiéis</sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/04-w7-classico.png" alt="NetTopology Windows 7 Clássico" width="100%"><br>
      <b>Windows 7 Clássico</b><br>
      <sub>Relevo 3D tradicional · Barra azul-marinho · Zero bordas arredondadas</sub>
    </td>
  </tr>
</table>

---

## Principais Funcionalidades

| Recurso / Feature | O que oferece / What it provides |
|---|---|
| **Descoberta automática CDP / LLDP** | Lê saídas brutas de `show cdp/lldp neighbors` de switches, roteadores e firewalls e monta o grafo completo porta a porta em segundos no motor nativo **Rust**.<br><sub>*Parses raw CDP/LLDP captures into a port-by-port topology graph in seconds via a native Rust engine.*</sub> |
| **Resiliência e menor caminho** | Analisa pontos críticos sem redundância e calcula o menor caminho entre quaisquer dois equipamentos destacando rotas no mapa e na aba **Diagnóstico**.<br><sub>*Identifies single points of failure and calculates shortest paths between any two devices right on the map.*</sub> |
| **Inventário físico porta a porta** | Painel frontal interativo por equipamento com separação **RJ45 × SFP+**, prefixação limpa (G1 vs X1) e legenda de estado (Up / Livre / Down).<br><sub>*Interactive device faceplate separating RJ45 &amp; SFP+ ports with Up / Free / Down status.*</sub> |
| **Central de exportação (9 formatos)** | Exporte diretamente para **PDF vetorial nativo**, **PNG** em alta resolução (1x/2x/3x), **SVG vetorial**, **Microsoft Visio (.vsdx)**, **diagrams.net (.drawio)**, **Excel multi-aba (.xlsx)**, **CSV**, **JSON** e projeto **.topologia**.<br><sub>*Integrated 9-format export center: vector PDF, 1x/2x/3x PNG, SVG, Visio, draw.io, Excel, CSV, JSON and .topologia.*</sub> |
| **Organização por camadas e Ctrl+K** | Agrupe automaticamente por perímetro, core, distribuição, acesso, localidade ou fabricante e acione comandos ou localize qualquer switch por nome/IP instantaneamente via **Ctrl+K**.<br><sub>*Organize by core/distribution/access layers, site or vendor with instant Ctrl+K command palette search.*</sub> |
| **Interface 100% bilíngue (PT / EN)** | Alternância imediata entre **Português** e **English** em todas as 6 telas principais, tabelas, gavetas, bandeja e todos os 11 modais.<br><sub>*Full live Portuguese &amp; English UI across every screen, table, drawer, tray menu and modal.*</sub> |
| **3 visuais integrados sem reiniciar** | Alterne ao vivo em **Configurações › Aparência** entre **Moderno (Escuro/Claro/Sistema)**, **Windows 7 Normal** (10 cores) e **Windows 7 Clássico**.<br><sub>*Live theme switching across Modern Fluent 2, Windows 7 Basic (10 colors) and Windows 7 Classic.*</sub> |
| **Automação Windows & Segurança** | Monitoramento automático de pasta para abrir novas coletas, ícone e menu na bandeja do sistema, início minimizado com o Windows, prevenção de suspensão, atualização assinada em **ECDSA P-256** e **Voltar à versão anterior** preservando dados.<br><sub>*Auto-watch folder mode, tray integration, minimized startup, signed ECDSA P-256 updates and safe rollback.*</sub> |

---

## Galeria de Telas

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/05-funcionalidade-1.png" alt="Painel inicial com visão geral e indicadores / Dashboard overview" width="100%"><br>
      <sub><b>Início — Visão geral da coleta e indicadores / Overview dashboard</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/06-funcionalidade-2.png" alt="Tabela virtualizada de equipamentos e ocupação / Device inventory table" width="100%"><br>
      <sub><b>Equipamentos — Lista virtualizada e indicadores de uso / Virtualized device table</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/07-funcionalidade-3.png" alt="Diagnóstico automático, resiliência e inconsistências / Diagnostics & resilience" width="100%"><br>
      <sub><b>Diagnóstico — Pontos críticos e inconsistências / Diagnostics &amp; SPOF analysis</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/08-funcionalidade-4.png" alt="Central de exportação em 9 formatos / 9-format export center" width="100%"><br>
      <sub><b>Central de Exportação — 9 formatos profissionais integrados / 9 export formats</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/09-inventario-fisico.png" alt="Inventário físico interativo RJ45 e SFP+ / Interactive physical port inventory" width="100%"><br>
      <sub><b>Inventário Físico — Painel frontal RJ45 × SFP+ interativo / Interactive switch ports</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/10-aparencia-3-visuais.png" alt="Configurações de Aparência com 3 visuais integrados / Appearance settings" width="100%"><br>
      <sub><b>Configurações › Aparência — Troca ao vivo dos 3 visuais / Live 3-theme switcher</b></sub>
    </td>
  </tr>
</table>

---

## Instalação, Requisitos e Segurança

- **Sistema:** Windows 10 ou Windows 11 (64 bits, x64).
- **Execução autossuficiente (.NET 11 Native AOT + Windows App SDK embutido):** não exige instalar runtime .NET separado no computador. Basta baixar o pacote portátil .zip (ou executar o instalador .msi) e abrir.
- **Atualizações verificadas criptograficamente:** cada lançamento publicado acompanha manifesto ersao.json e SHA256.txt assinado por **ECDSA P-256** (SHA256.txt.sig) — o aplicativo valida a assinatura antes de aplicar qualquer atualização ou retornar à versão anterior.
- **Canais oficiais:** Canal no GitLab: [**fabioffg/NetTopology**](https://gitlab.com/fabioffg/NetTopology) · [Visão geral no GitHub](https://github.com/Dorflex-DD) · [Perfil no GitLab](https://gitlab.com/fabioffg)

---

## English

**NetTopology (v2.0.1)** runs on **Windows 10 / 11 (x64)** using **WinUI 3 + .NET 11 Native AOT + a native Rust engine**, shipping all **three official visual styles in one self-contained executable** (**Modern Fluent 2 Dark/Light/System**, **Windows 7 Basic** with 10 frame colors, and **Windows 7 Classic**) with **100% bilingual Portuguese / English UI**, resilience & shortest-path topology analysis, interactive RJ45/SFP+ port inventory, 9 export formats (including native vector PDF, 1x/2x/3x PNG, SVG, Visio .vsdx, draw.io, Excel .xlsx, CSV, JSON, and .topologia), no separate .NET runtime required, and **ECDSA P-256** signed updates & rollback.

---

### Uso e Licença / License & Access

Aplicativo proprietário. Uso permitido somente mediante autorização por escrito do autor.
Para solicitar acesso ou autorização, envie um e-mail para **fabio.s91@icloud.com** informando **NetTopology** no assunto.

© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.